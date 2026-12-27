# watch-infra

전체 시스템의 배포 매니페스트 저장소. 코드는 없고 `docker-compose.yml`, `schema.sql`, 배포 스크립트만 가진다.
각 서비스는 별도 GitHub repo(`bnbnac-watch` org)에서 개발되고, 이 repo는 그것들을 한 서버에서 묶어서 띄우는 역할만 한다.

## 인프라 구성

```
N2+ (메인 앱 서버, ARM64)
├── watch-admin             # 크롤러 제어용 admin 페이지
├── watch-playwright        # 단일 브라우저 서버
├── watch-runner            # 스케줄러 + 중복감지 + 오케스트레이션
├── watch-sender            # 라우팅 + 알림 발송
├── watch-ai                # AI 요약 (Gemini)
├── crawler-kakao-channels  # 카카오 채널 크롤러
├── crawler-yt-channels     # YouTube 채널 크롤러
├── crawler-workhub         # 네이버 카페(SW개발자 취업카페) 크롤러
├── crawler-saramin         # 사람인
└── crawler-wanted          # 원티드

HC4 (DB 서버, 원격)
└── PostgreSQL
    ├── crawlers DB   ← 이 시스템
    └── photos DB     ← 별개 앱과 공유 (동일 인스턴스, 다른 DB)
```

전부 하나의 ARM64 서버(N2+)에 Docker Compose로 올라가고, DB만 별도 서버(HC4)를 쓴다. 서버가 하나뿐이므로 서비스 간 통신은 전부 Docker 내부 네트워크(서비스명 DNS)로 이뤄지고, 외부에 노출되는 포트는 `watch-runner`의 `8001`(수동 `/reload`, `/status` 호출용)과 `watch-admin`의 `8002`(크롤러 제어 UI) 두 개뿐이다. 둘 다 앱 레벨 인증은 없고, 라우터에서 포트포워딩을 하지 않는 이상 LAN/Tailscale 안에서만 닿는 걸 전제로 한다.

## 왜 이런 구조인가

**크롤러마다 별도 repo/컨테이너로 분리한 이유**
사이트마다 크롤링 방식이 근본적으로 다르다 — 사람인은 SSR이라 `httpx`로 바로 GET하면 되고, 원티드/워크허브/카카오채널은 JS 렌더링이 필요해 `watch-playwright`를 거쳐야 하고, YouTube는 REST API 직접 호출이다. 이 이질성을 하나의 크롤러 프레임워크로 억지로 통합하지 않고, 컨테이너 단위로 격리해서 각자 필요한 만큼만 구현하게 했다. 대신 `watch-contract` 패키지(`Item`, `BaseCrawler`/`RenderCrawler`)로 최소한의 공통 인터페이스만 강제한다.
부수 효과로 GitHub Actions self-hosted runner + `docker compose up -d --no-deps <service>` 조합으로 **서비스 단위 부분 배포**가 가능해진다 — 크롤러 하나 고쳐도 전체를 재기동할 필요가 없다.

**`crawlers` 테이블이 실행 단위, `container`는 엔진이라는 분리**
`crawlers.id`(논리적 인스턴스)와 `crawlers.container`(Docker 서비스명)를 분리해서, 같은 컨테이너를 `params`만 바꿔 여러 인스턴스로 재사용한다. 예: `crawler-yt-channels` 하나가 채널별로 여러 `crawlers` row를 가짐. 채널/키워드 추가가 배포 없이 DB INSERT만으로 끝난다.

**중복 감지를 크롤러가 아니라 runner가 담당하는 이유**
크롤러가 자체적으로 "마지막으로 본 글"을 관리하면, 사이트 구조가 바뀌어 파싱이 실패해 빈 리스트를 반환했을 때 그 상태가 그대로 진행되고, 나중에 크롤러를 고쳐 복구하면 그 사이에 놓친 글이 전부 "새 글"로 오인식되어 알림이 폭탄처럼 쏟아진다. runner가 `seen_items`를 갖고 비교하면 크롤러는 매번 "현재 보이는 것"만 반환하면 되고, 크롤러가 실패해도 `seen_items` 상태는 그대로 보존되어 복구 후 자연스럽게 이어진다.

**`batch_group`이 있는 이유**
채널마다 polling 주기·요약 여부·발송 방식이 달라서 전부 같은 잡으로 묶을 수 없다. `batch_group=null`인 크롤러는 각자 독립 스케줄로 즉시 발송하고, 값이 있는 크롤러는 그룹 전체가 하나의 배치 잡으로 실행되어 채널별 조회 → 요약 → destination 기준 그룹핑 → 일괄 발송 순으로 처리된다(예: `youtube-daily`). 배치 그룹 내 중복 감지는 그룹 전체(`seen_items WHERE crawler_id = ANY(그룹 crawler_ids)`)를 기준으로 읽되, 쓰기는 실제로 새 아이템을 발견한 `crawler_id` 하나에만 한다 — 그룹 크기만큼 `seen_items` row가 N배로 불어나는 걸 막기 위해서다.
**제약**: 같은 `batch_group` 내 모든 row는 `schedule` 값이 동일해야 한다. 배치 잡이 하나뿐이라 `scheduler.py`가 그룹의 첫 row(`group_crawlers[0]`) 값만 읽고, 나머지 row의 `schedule`은 조용히 무시된다. `db.get_enabled_crawlers()`에 `ORDER BY`가 없어 "첫 row"가 무엇인지도 보장되지 않으므로, 그룹 내 스케줄을 다르게 넣으면 원인 파악이 어려운 형태로 오동작한다. (미해결 — `todo.md` 참고)

**`watch-playwright`를 단일 상시 브라우저 서버로 둔 이유**
크롤러마다 각자 Chromium을 띄우면 리소스 통제가 안 된다. 대신 브라우저 서버를 하나 두고 크롤러들이 HTTP로 렌더 요청만 보내면, `watch-playwright` 내부 `Semaphore(MAX_CONCURRENCY)`로 동시 Chromium 인스턴스 수를 한곳에서 강제할 수 있다. `RenderCrawler`는 "무엇을 렌더할지"(`render_request`)와 "렌더 결과를 어떻게 파싱할지"(`parse`)만 구현하고, 브라우저 조종 자체는 하지 않는다.

**모든 서비스에 `init: true`를 넣은 이유**
각 서비스 Dockerfile은 `CMD ["python", "main.py"]`로 컨테이너 안에서 python이 PID 1로 직접 실행된다. 리눅스에서 PID 1은 자신이 직접 spawn하지 않은(재부모화된) 자식 프로세스를 reap하지 않는다는 특성이 있는데, `watch-playwright`가 렌더 요청마다 새로 띄우는 Chromium(+렌더러/GPU 자식 프로세스)이 메모리 압박으로 OOM killer에 죽으면 그 자식들이 python(PID 1)으로 재부모화된 채 좀비로 영구히 쌓인다. 실제로 이게 누적되어 프로세스 테이블/유저 프로세스 한도(`ulimit -u`, `pid_max`)에 도달했고, N2+ 서버가 `fork: retry: Resource temporarily unavailable` 에러로 완전히 응답 불능이 되어 재부팅한 사고가 있었다(2026-08-19). `init: true`는 Docker Compose가 내장 tini를 컨테이너 PID 1로 붙여서, 재부모화된 고아 프로세스를 tini가 대신 `wait()`하게 만드는 표준적인 해법이다.

**`watch-playwright`에 `mem_limit`을 건 이유**
`init: true`(2026-08-19 사고 대응)는 Chromium이 OOM killer에 죽은 뒤 남는 고아 프로세스를 청소할 뿐, Chromium이 애초에 죽는 것 자체는 막지 못한다. ARM64 보드(N2+)는 메모리가 넉넉하지 않아 무거운 페이지를 렌더링할 때 Chromium이 다시 OOM 대상이 될 수 있다. 호스트 전역 OOM killer는 어떤 프로세스가 죽을지 예측하기 어렵고, 최악의 경우 DB 커넥션을 쥔 다른 서비스가 대신 죽을 수도 있다. `mem_limit`으로 컨테이너별 cgroup 메모리 상한을 걸어두면, 예산을 넘겼을 때 컨테이너 자체가 아니라 그 안의 Chromium 프로세스만 죽는다 — `watch-playwright`는 렌더 요청마다 Chromium을 새로 띄우고 요청이 끝나면 닫으므로(상시 프로세스가 아님), 진행 중이던 그 `/render` 요청 하나만 실패하고 `init: true`(tini)가 죽은 Chromium의 잔여 고아 프로세스를 청소한다. 컨테이너는 재시작되지 않고, 다음 렌더 요청이 새 Chromium을 다시 띄운다. 근본적으로 "Chromium이 죽지 않게" 만드는 게 아니라 "죽을 때 블라스트 반경을 이 컨테이너 안으로 봉쇄"하는 접근이다. 실제 상한값(`PLAYWRIGHT_MEM_LIMIT`)은 서버 실측(`free -h`, `docker stats`) 기준으로 조정한다. N2+ 실측(2026-08-21, 전체 RAM 3.5GB/swap 없음): watch-playwright 외 8개 서비스 + 이 서버에 같이 도는 무관한 프로젝트들 합쳐 ~615MB, watch-playwright 자체는 baseline ~420MB, 원티드처럼 무거운 페이지 렌더 중 peak ~630MB — 이를 기준으로 `1280m`으로 설정했다. `memswap_limit`을 `mem_limit`과 동일하게 걸어 컨테이너의 스왑 여유를 0으로 만들어뒀지만, N2+ 자체에 스왑이 꺼져 있어(swap 0B) 지금은 사실상 아무 역할이 없다 — 스왑이 있는 서버로 옮길 경우를 대비한 방어선으로 남겨둔다.

**`watch-admin`을 별도 서비스로 분리한 이유**
크롤러 enabled 토글과 설정 편집을 DB 직접 UPDATE로 처리하다가, 실패 알림이 연속으로 쏟아지는 상황에서 대응이 늦어진 사고가 있었다(2026-08). `watch-runner`가 이미 `:8001`에 HTTP API와 DB 커넥션을 갖고 있었지만, 스케줄링·오케스트레이션이라는 책임에 admin UI를 얹으면 그 책임이 섞인다 — "서비스마다 별도 repo/컨테이너" 컨벤션을 그대로 따라 `watch-admin`을 분리했다. `watch-admin`은 `crawlers` 테이블을 직접 읽고 쓰되, 실제로 스케줄에 반영하는 건 여전히 `watch-runner`의 `POST /reload`에 위임한다 — "중복 감지를 runner가 담당하는 이유"와 같은 맥락으로, 스케줄러 상태를 두 서비스가 따로 들고 있지 않게 하기 위해서다.

**동시성 제어**: 크롤러 호출은 이제 동시에 나간다. 다만 `watch-playwright`에 의존하는 크롤러들(crawler-workhub, crawler-wanted, crawler-kakao-channels)은 watch-playwright 내부의 `Semaphore(MAX_CONCURRENCY)` 뒤에서 대기한다 — 한 번에 하나씩만 브라우저를 써서 고비용의 렌더링을 보호한다. 비브라우저 크롤러들(crawler-saramin, crawler-yt-channels)은 이 대기 없이 동시에 실행 가능하다. cron 스케줄은 크롤러마다 제각각이다 — 채널 성격에 맞는 폴링 주기를 각자 갖도록 설계된 것이지, 충돌을 피하려고 시각을 흩뿌린 것이 아니다. 실제 운영 DB 기준으로도 BobPlus·Wolf처럼 즉시성이 중요한 채널은 `*/5 * * * *`(5분마다)를, 나머지 대부분(WorkHub, Saramin/Wanted의 SLAM·VIO 배치 그룹, 유튜브 구독 채널들)은 `0 7,17 * * *`(하루 2회, 07:00/17:00 KST)를 공유해서 쓴다 — 즉 같은 스케줄을 쓰는 크롤러들이 정확히 같은 순간에 트리거돼도, watch-playwright 의존 크롤러는 차례대로 처리되고 비의존 크롤러는 병렬로 실행된다.

**`watch-ai`가 자체 `AI_CONCURRENCY`를 갖는 이유**
watch-runner는 이제 job submission 기반 async 처리로 전환되어 요약 동시성 제한이 클라이언트 쪽에서 필요 없어졌다. `watch-ai` 내부에서는 `AI_CONCURRENCY`로 Gemini API 호출의 동시성을 제어한다 — rate limit 여유를 보고 조정할 수 있도록 명시적으로 노출했다. `SUMMARIZE_TIMEOUT_S`로 요청당 처리 시간에 상한을 걸어 watch-runner의 job wait 타임아웃보다 먼저 포기하게 설계했다.

**`watch-gallery`를 별도 정적 파일 서버(`watch-gallery-nginx`)와 짝지은 이유**
크롤러가 추출한 이미지를 그리드로 합쳐 잠깐 퍼블릭 인터넷에 노출하고 Slack에 공유하기 위한 서비스다. 이미지를 서빙하는 역할과 그리드를 만들고 보관을 관리하는 역할을 한 컨테이너에 합치지 않고, `watch-gallery-nginx`(상시 켜진 정적 파일 서버)와 `watch-gallery`(그리드 생성 API)로 나눴다 — `watch-gallery`가 재시작되거나 잠깐 죽어도 이미 만들어둔 이미지의 서빙 자체는 끊기지 않는다. `PUBLIC_DOMAIN`(OCI 게이트웨이 + duckdns) 경로는 이 nginx로 한 번만 연결해두면 되고, `watch-gallery` 쪽 코드는 서버 기동/중지를 신경 쓸 필요가 없다.

**그리드 이미지 링크의 TLS와 `watch-gallery-nginx` 업데이트**
`PUBLIC_DOMAIN`(duckdns) 경로의 HTTPS는 OCI 게이트웨이의 nginx가 종단하고, 거기서 WireGuard 터널로 N2+의 `watch-gallery-nginx`(`8000`)에 평문 HTTP로 넘긴다. 그래서 이 컨테이너와 N2+에는 인증서가 없고, OCI의 인증서가 만료되면 이미지 파일이 멀쩡해도 링크가 브라우저와 Slack에서 인증서 오류로 열리지 않는다(2026-11-19 사고, 상세는 `homelab-infra` README의 인증서 절). `watch-gallery-nginx`도 `nginx:alpine`이라는 움직이는 태그를 쓰므로 직접 받아야 갱신된다. N2+에서:
```bash
cd ~/watch-infra && docker compose pull watch-gallery-nginx && docker compose up -d --no-deps watch-gallery-nginx
```
서비스 이름과 `--no-deps`를 붙여 이 컨테이너만 다시 만든다. 이미지 서빙이 몇 초 끊기고, 헬스체크가 NFS 마운트를 보므로 재생성 후 `healthy`가 되는지 확인한다. 2026-11-20에 1.31.4 → 1.31.9로 올렸다.

**`watch-gallery-nginx`에 `init: true`가 없는 이유**
다른 서비스들과 달리 이건 커스텀 `CMD ["python", "main.py"]`가 아니라 공식 `nginx:alpine` 이미지를 그대로 쓴다. nginx 마스터 프로세스는 PID 1로 동작하도록 설계돼 있어 자체적으로 시그널 처리(graceful shutdown)와 워커 프로세스 reap을 하므로, 다른 서비스들이 `init: true`(tini)를 필요로 하는 이유(재부모화된 좀비 자식 프로세스 방치)가 애초에 적용되지 않는다.

**보관 만료를 요청 단위 예약이 아니라 주기적 스윕으로 처리하는 이유**
`/build` 호출마다 "N초 후 삭제"를 `asyncio.sleep`으로 예약해두는 방식은 짧은 노출 시간(초 단위)에는 괜찮지만, `WATCH_GALLERY_RETENTION_SECONDS` 기본값이 3일이라 그 사이 컨테이너가 한 번이라도 재시작되면 예약이 통째로 사라져 파일이 영영 안 지워질 수 있다. 대신 `watch-gallery`는 1시간마다 `SERVE_DIR`을 훑어 mtime 기준으로 만료된 파일을 지우는 스윕 루프를 백그라운드로 돌린다 — 재시작돼도 다음 스윕에서 다시 잡힌다.

## Docker Compose 서비스

| 서비스 | 역할 | 포트 | depends_on |
|---|---|---|---|
| `watch-playwright` | 단일 브라우저 렌더 서버 | - | - |
| `watch-sender` | 라우팅 + 알림 발송 | - | - |
| `watch-runner` | 스케줄러 + 중복감지 + 오케스트레이션 | `8001:8080` | watch-playwright, watch-sender |
| `watch-admin` | 크롤러 제어 admin 페이지 | `8002:8080` | - |
| `watch-ai` | Gemini 기반 영상 요약 | - | - |
| `crawler-workhub` | 네이버 카페 크롤러 | - | watch-playwright |
| `crawler-saramin` | 사람인 크롤러 | - | - |
| `crawler-wanted` | 원티드 크롤러 | - | watch-playwright |
| `crawler-yt-channels` | YouTube 크롤러 | - | - |
| `crawler-kakao-channels` | 카카오 채널 크롤러 | - | watch-playwright |
| `watch-gallery-nginx` | 그리드 이미지 상시 정적 파일 서버 | `8000:80` | - |
| `watch-gallery` | 크롤러 이미지를 그리드로 병합, 보관 관리 | - | - |

`image:` 값은 레지스트리 접두어 없는 로컬 태그(예: `watch-runner`)다. 각 repo의 `deploy.yml`이 self-hosted runner에서 `docker build -t <image> .`로 직접 빌드하고 바로 `docker compose -f $HOME/watch-infra/docker-compose.yml up -d --no-deps <service>`로 재기동한다 — 외부 이미지 레지스트리(ghcr.io 등)는 실제로는 쓰지 않는다.

## 환경변수 (`.env`)

`.env.example` 기준. 실제 `.env`는 gitignore 대상.

| 변수 | 용도 |
|---|---|
| `DATABASE_URL` | PostgreSQL 연결 문자열 (HC4) — watch-runner/sender/ai/admin이 사용 |
| `YOUTUBE_API_KEY` | crawler-yt-channels가 사용 |
| `GEMINI_API_KEY` | watch-ai가 사용 |
| `MAX_CONCURRENCY` | watch-playwright의 동시 Chromium 인스턴스 수 (기본 1) |
| `PLAYWRIGHT_MEM_LIMIT` | watch-playwright 컨테이너 메모리 상한 (기본 1280m, N2+ 실측 기준) — 다른 서버로 옮기면 재실측 후 조정 |
| `MAX_FAIL_COUNT` | watch-runner가 크롤러를 자동 비활성화하는 연속 실패 횟수 (기본 5). watch-admin도 크롤러 목록 UI에서 실패 중인 크롤러(fail_count ≥ 이 값)를 강조 표시하는 데 사용 |
| `ALERT_FAIL_THRESHOLD` | watch-runner가 크롤러 오류 알림을 보내는 연속 실패 횟수 (기본 3, 해당 횟수째에 한 번만). 자동 비활성화(`MAX_FAIL_COUNT`) 시점은 별도로 항상 알림 |
| `ALERT_DESTINATION_ID` | watch-sender가 크롤러 오류·복구·자동 비활성화 알림을 보내는 운영자 전용 destination의 `destinations.id`. 미설정이면 발송하지 않고 로그만 남긴다 (크롤러 destination으로 폴백하지 않음) |
| `MAX_SUMMARY_ATTEMPTS` | 요약이 연속 실패했을 때 포기하고 링크만 발송하기까지의 횟수 (기본 3). 재시도는 크롤 사이클 단위라 실제 최대 지연은 이 값 × 크롤 주기다. watch-runner가 판정하고, watch-admin은 "요약 보류 중" 표에서 남은 재시도를 보여주는 데 같은 값을 쓴다 — 두 서비스에 같은 값을 줘야 한다 |
| `RPD_LIMIT` | watch-ai의 일일 요약 요청 한도 (기본 1500) |
| `SUMMARIZER` | watch-ai가 사용할 요약 구현체 (기본 `transcript`) |
| `AI_CONCURRENCY` | watch-ai 내부 요약 동시성 (기본 2) |
| `SUMMARIZE_TIMEOUT_S` | watch-ai 요약 1건당 처리 시간 상한(초, 기본 240). Gemini 503 재시도 백오프 최악 75초(`providers/gemini.py`)를 흡수할 수 있어야 하고, 동시에 watch-runner의 job 대기 상한(300s, `jobs.wait_for_job`)보다 반드시 작아야 한다 |
| `WATCH_GALLERY_DOMAIN` | watch-gallery가 응답하는 `public_url`의 도메인 (기본 `bnbnac2.duckdns.org`) |
| `WATCH_GALLERY_RETENTION_SECONDS` | watch-gallery가 그리드 이미지를 보관하는 기간(초, 기본 259200=3일). 지난 파일은 1시간 주기 스윕에서 삭제 |

검색 키워드(사람인/원티드)는 env가 아니라 `crawlers.params`의 `keyword` 값으로 POST body에 실려 온다 — DB만 바꾸면 배포 없이 검색어를 바꿀 수 있게 하기 위한 설계다.

## DB 스키마

`schema.sql`에 정의된 테이블:

```sql
crawlers            -- 실행 단위. schedule, container, params, filter, post_process, batch_group, last_error(마지막 실패 시 에러 메시지, watch-admin에서 조회)
seen_items          -- 중복 감지. PK(crawler_id, item_id), ON DELETE CASCADE 없음
destinations        -- 발송 대상. type(discord|slack|telegram), config JSONB
crawler_destinations -- crawler ↔ destination 매핑
pending_summaries   -- cross-crawl-cycle 재시도 카운터. 요약 실패 시 다음 사이클에서 재시도할 항목 추적
async_jobs          -- generic async job tracking 테이블. 요약 job/callback 흐름에서 사용
```

**테이블 존재 여부는 `schema.sql`과 실제 DB(HC4)가 일치**(`crawlers`, `seen_items`, `destinations`, `crawler_destinations` 4개, 2026-07-11 `\dt` 기준 확인). `pending_notifications`(DND용)는 어느 서비스 코드에서도 참조되지 않는다 — `todo.md`에 계획으로만 존재하며 미구현이다.

**`ai_usage` 테이블**: `watch-ai/db.py`의 `_process_job()` 메서드가 이 테이블을 호출하는데(RPD 카운터), 마이그레이션 `20260711000002_add_ai_usage.sql`이 존재하고 2026-07-11에 수동으로 프로덕션에 적용된 기록이 있다. watch-ai의 새로운 job 처리 코드가 매번 `increment_usage()`를 호출하므로 실제 프로덕션 DB에 존재해야 정상 동작한다. (이상적으로는 `\dt ai_usage`로 실제 HC4 인스턴스에 존재 여부를 재확인 권장)

## 배포

```bash
./apply.sh   # cd watch-infra && docker compose up -d
```

평소에는 각 서비스 repo의 CI가 알아서 부분 배포하므로 수동 실행은 초기 세팅이나 compose 파일 자체를 바꿨을 때만 필요하다.

```bash
# 특정 서비스만 재기동
docker compose up -d --no-deps <service>
```

## N2+ 호스트 DNS

N2+는 Tailscale DNS를 쓰지 않는다(`sudo tailscale set --accept-dns=false`). 호스트를 새로 설정했으면 다시 실행하고 `docker compose restart`로 컨테이너에 반영한다. 켜 두면 Tailscale 로그인이 풀릴 때 외부 DNS가 끊겨 크롤러가 전부 실패한다(2026-12-25~27, 키 만료).

## Autoheal (unhealthy 컨테이너 자동 재시작)

`watch-gallery`, `watch-gallery-nginx`는 `/mnt/nfs/temp/watch-gallery`(HC4가 export하는 NFS)에
의존한다. HC4가 재부팅되면 NFS 서버가 내려갔다 올라오는데, **이미 떠 있던 컨테이너는 그 시점의
파일 핸들을 그대로 캐시하고 있어서 호스트의 마운트가 복구돼도 컨테이너 안에서는 영영
`Stale file handle`(Errno 116) 상태로 남는다** — 프로세스가 죽지 않으므로
`restart: unless-stopped`도 발동하지 않는다 (2026-09-28 밥플러스 그리드 이미지 알림 누락 인시던트
원인).

이를 잡기 위해 두 서비스에 `stat()` 기반 healthcheck를 추가했고, `systemd/docker-autoheal.timer`가
5분마다 `scripts/autoheal.sh`를 돌려 `docker ps --filter health=unhealthy`로 잡히는 컨테이너를
자동 재시작한다. `com.docker.compose.project=watch-infra` 라벨로 걸러서 이 compose 프로젝트
소속 컨테이너만 건드리고, 같은 N2+ 호스트의 다른 프로젝트(예: 별도로 이미 unhealthy인
`honeymoon-note-app`)는 건드리지 않는다.

**최초 설치 (1회, 수동)**: 이 유닛 파일은 거의 바뀔 일이 없어서 배포 파이프라인(`apply.sh`)에
넣지 않고 수동으로 설치한다 — CI가 매 배포마다 무인으로 `sudo`를 실행하게 만들 이유가 없다고
판단했다. 호스트를 새로 프로비저닝했거나 유닛 파일 내용을 바꿨을 때만 다시 실행하면 된다:

```bash
sudo install -m 644 systemd/docker-autoheal.service /etc/systemd/system/docker-autoheal.service
sudo install -m 644 systemd/docker-autoheal.timer /etc/systemd/system/docker-autoheal.timer
sudo systemctl daemon-reload
sudo systemctl enable --now docker-autoheal.timer
```

**HC4 재부팅 후 확인할 것**: `docker inspect --format='{{.State.Health.Status}}' watch-infra-watch-gallery-1 watch-infra-watch-gallery-nginx-1` — `unhealthy`가 5분 넘게 지속되면, 타이머가 `active (waiting)`인 것만으로는 서비스 실행 성공을 보장하지 않으므로 먼저 `sudo systemctl start docker-autoheal.service && systemctl status docker-autoheal.service --no-pager`로 서비스 자체가 `status=0/SUCCESS`로 끝나는지 확인한다. 실패했다면 `journalctl -u docker-autoheal.service -n 20`으로 원인을 본다.

## 알려진 미해결 항목

`todo.md` 참고 — batch_group 내 schedule 불일치 무경고 처리, DND(방해금지 시간), destination별 알림 coalescing, watch-ai Gemini fileData API 직접 호출.
