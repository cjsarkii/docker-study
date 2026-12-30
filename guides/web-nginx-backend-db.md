# 🧭 일반적인 구성의 웹사이트(Nginx · 백엔드 · DB) 묶어 보기

📅 **작성일:** 2026-12-30 &nbsp;|&nbsp; 🏷️ **키워드:** `.dockerignore` `버전 고정` `tzdata` `초기 SQL 자동 실행` `healthcheck` `Nginx 앞단 연결` `docker compose exec`

---

## 1. 먼저 도커 컴포즈로 한 번에 띄웠을 때 흐름을 다시 한 번 짚어 보자

![Docker Compose 3단 웹 서비스 구성 흐름](../images/compose_3tier_flow.png)

이 구조를 굴리기 위해 프로젝트에 준비해야 하는 설정 파일은 총 **5개**다.

| 파일 | 역할 |
| :--- | :--- |
| `.dockerignore` | 이미지를 만들 때 불필요한 폴더와 비밀 파일이 들어가지 않게 제외하는 목록 |
| `Dockerfile` | 백엔드 코드를 단독 실행 파일로 만들고, 화면·다운로드 폴더와 시간대를 묶는 설계도 |
| `nginx-docker.conf` | 외부 요청에 속도 제한을 걸고 내부망의 백엔드 컨테이너로 넘겨주는 앞문 규칙 |
| `.env` / `.env.example` | DB 계정·비밀번호·포트·쿠키 옵션 등 환경마다 바뀌는 설정값 분리 (`.env`는 Git 제외) |
| `docker-compose.yml` | `.env`와 SQL 폴더를 연결해 DB 준비 완료 확인 후 **DB → 백엔드 → Nginx** 순으로 띄우는 전체 장부 |

---

## 2. 설정 파일 작성 순서 (파일별 핵심 포인트)

### 1) `.dockerignore` — 이미지에서 뺄 파일 정리

Git에 올리지 않을 파일을 `.gitignore`에 적듯, `docker build`를 실행할 때 도커로 넘기지 않을 목록을 `.dockerignore`에 적어 둔다.

```text
# Git · 문서 · 테스트 파일 제외
.git
.gitignore
README.md
docs/
scripts/

# 다른 컨테이너가 따로 쓸 설정 · SQL 폴더 제외
deploy/
db/

# 도커 설정 및 비밀 환경변수 파일 제외
Dockerfile
docker-compose*.yml
.env
.env.*

# 로컬에서 테스트용으로 미리 빌드해 둔 실행 파일 제외
server
```

> 📌 **참고: ignore 파일에 정답은 없다**
> 위 예시는 프로젝트 진행 기록용 문서와 이미지가 함께 들어 있는 환경을 기준으로 작성한 것이다. `.gitignore`든 `.dockerignore`든 말 그대로 **제외할 목록을 적는 문서**이므로, 본인이 작업하는 프로젝트 환경에 맞춰 필요한 항목만 골라 적으면 된다.

---

### 2) `Dockerfile` — 백엔드 서버 이미지 설계도

기초 멀티스테이지 빌드 구조에 **코드 작성 당시 언어 버전 고정**, **컨테이너가 참조할 시간대 설정**, **정적·다운로드 폴더 포함** 3가지를 추가한다.

```dockerfile
# ==========================================
# 1단계: 빌드 스테이지 (🔵 로컬 개발 버전과 일치)
# ==========================================
FROM golang:1.27.5 AS builder

WORKDIR /app

# 패키지 목록 먼저 복사해 내려받기 (코드만 바뀔 때 빌드 캐시 재사용)
COPY go.mod go.sum ./
RUN go mod download

# 백엔드 소스 코드만 복사해 단독 실행 파일 빌드
COPY cmd/ ./cmd/
COPY internal/ ./internal/
RUN CGO_ENABLED=0 GOOS=linux go build -o server ./cmd/server

# ==========================================
# 2단계: 실행 스테이지 (초경량 알파인 리눅스 — 도커에서 보편적으로 쓰는 경량 리눅스 이미지)
# ==========================================
FROM alpine:latest

# 🟠 알파인에 한국 시간대 정보 설치 및 고정
RUN apk add --no-cache tzdata
ENV TZ=Asia/Seoul

WORKDIR /app

# 🟢 실행 파일과 서버가 실행 중에 직접 읽는 폴더 함께 복사
COPY --from=builder /app/server ./server
COPY web/ ./web/
COPY downloads/ ./downloads/

EXPOSE 8080
CMD ["./server"]
```

* 🔵 **`FROM golang:1.27.5`** — 연습 때는 `latest`를 썼지만, 실제 서비스는 나중에 새 버전이 나오면 코드 수정 없이도 빌드가 깨질 수 있다. 로컬에서 개발·검증한 버전에 맞춰 고정하는 것이 안전하다.
* 🟠 **`tzdata` · `TZ=Asia/Seoul`** — 알파인 리눅스는 용량을 줄이기 위해 전 세계 시간대 정보를 빼고 나온다. 이 두 줄을 빠뜨리면 컨테이너 시계가 기본 영국 시간(UTC)으로 돌아가 한국 시간과 9시간 어긋난다. (`--no-cache`는 설치 후 남은 임시 목록을 지워 용량을 아끼는 옵션이다.)
* 🟢 **`COPY web/` · `COPY downloads/`** — Go 소스 코드(`cmd/`, `internal/`)는 1단계에서 `server` 실행 파일 하나로 모두 합쳐지므로 2단계로 가져올 필요가 없다. 반면 화면 파일과 다운로드 파일은 실행 중에 서버가 폴더에서 직접 찾아 읽으므로 실행 파일 옆에 함께 복사해 둔다.

---

### 3) `nginx-docker.conf` — 앞단 Nginx 규칙

기존 리눅스 서버에서 쓰던 Nginx 설정과 거의 같지만, 백엔드로 요청을 넘겨주는 주소(`proxy_pass`)만 도커 내부 서비스 이름으로 바꾼다.

```nginx
# 요청 속도 제한 구역 정의 (클라이언트 IP 기준)
limit_req_zone $binary_remote_addr zone=api_general:10m rate=10r/s;
limit_req_zone $binary_remote_addr zone=api_sensitive:10m rate=2r/s;

server {
    listen 80;
    server_name _;

    autoindex off;
    client_max_body_size 1m;
    limit_req_status 429;

    # 민감 · 쓰기 API 속도 제한
    location ~ ^/api/(auth/login|auth/signup|orders) {
        limit_req zone=api_sensitive burst=5 nodelay;
        # 🔵 127.0.0.1이 아니라 Compose 내부 서비스 이름(backend)으로 전달
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 일반 조회 API
    location /api/ {
        limit_req zone=api_general burst=20 nodelay;
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 웹사이트 화면 정적 파일
    location / {
        proxy_pass http://backend:8080;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

* 🔵 **`proxy_pass http://backend:8080`** — **컨테이너 안**에서 **`127.0.0.1`은 Nginx 자기 자신**을 가리킨다. 같은 내부 네트워크에 있는 백엔드 컨테이너로 넘기려면 `docker-compose.yml`에 적어 둔 서비스 이름(`backend`)을 사용해야 한다.

---

### 4) `.env` 및 `docker-compose.yml` — 3대 컨테이너 연결 장부

```env
# MariaDB 초기 계정 · 데이터베이스 설정
MARIADB_ROOT_PASSWORD=root_local_pass
MARIADB_DATABASE=service_db
MARIADB_USER=service_user
MARIADB_PASSWORD=user_local_pass

# 백엔드 서버 설정 (로컬 HTTP 테스트는 false, HTTPS 운영은 true)
SERVER_ADDR=:8080
COOKIE_SECURE=false
DB_MAX_OPEN_CONNS=25
DB_MAX_IDLE_CONNS=25
```

```yaml
services:
  db:
    image: mariadb:10.11
    container_name: web-mariadb
    # 🔵 오류로 죽거나 서버가 재부팅돼도 내가 직접 끄지 않으면 자동 재시작
    restart: unless-stopped
    env_file:
      - .env
    environment:
      TZ: Asia/Seoul
    command:
      - --character-set-server=utf8mb4
      - --collation-server=utf8mb4_unicode_ci
    volumes:
      - web-db-data:/var/lib/mysql
      # 🟠 비어 있는 DB가 처음 켜질 때 SQL 파일 자동 실행 (읽기 전용)
      - ./db:/docker-entrypoint-initdb.d:ro
    # 🟢 초기 SQL까지 끝나고 실제 접속을 받을 수 있는지 주기 점검
    healthcheck:
      test: ["CMD-SHELL", "mariadb-admin ping -h 127.0.0.1 -u \"$$MARIADB_USER\" -p\"$$MARIADB_PASSWORD\" --silent"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s

  backend:
    build: .
    image: my-web-backend:local
    container_name: web-backend
    restart: unless-stopped
    # 🟣 DB 전원이 켜진 직후가 아니라, 준비 완료(healthy)가 확인된 뒤 실행
    depends_on:
      db:
        condition: service_healthy
    environment:
      SERVER_ADDR: ${SERVER_ADDR}
      COOKIE_SECURE: ${COOKIE_SECURE}
      DB_MAX_OPEN_CONNS: ${DB_MAX_OPEN_CONNS}
      DB_MAX_IDLE_CONNS: ${DB_MAX_IDLE_CONNS}
      DB_DSN: "${MARIADB_USER}:${MARIADB_PASSWORD}@tcp(db:3306)/${MARIADB_DATABASE}?charset=utf8mb4&parseTime=true&loc=Local"

  nginx:
    image: nginx:1.26-alpine
    container_name: web-nginx
    restart: unless-stopped
    depends_on:
      - backend
    # 🟡 기존 서버 포트(80)와 겹치지 않게 테스트용 바깥 포트만 개방
    ports:
      - "8888:80"
    volumes:
      - ./deploy/nginx-docker.conf:/etc/nginx/conf.d/default.conf:ro

volumes:
  web-db-data:
```

* 🔵 **`restart: unless-stopped`** — 컨테이너가 예상치 못하게 종료되거나 호스트 PC가 재부팅되어도, 사용자가 직접 중지하지 않은 이상 도커가 알아서 다시 켜 준다.
* 🟠 **`./db:/docker-entrypoint-initdb.d:ro`** — MariaDB 이미지가 미리 약속해 둔 초기화 폴더다. DB 볼륨이 완전히 비어 있는 **최초 1회**에만 폴더 안의 `.sql` 파일들을 이름 순서대로 자동 실행해 테이블과 기본 데이터를 만든다. 끝의 `:ro`는 컨테이너 안에서 원본 SQL 파일을 수정하지 못하게 막는 **읽기 전용** 표시다.
* 🟢 **`healthcheck`** · 🟣 **`condition: service_healthy`** — 단순 `depends_on`만 쓰면 DB가 초기 SQL을 돌리는 도중에 백엔드가 먼저 켜져 접속 실패로 꺼져 버린다. DB가 실제 접속을 받을 수 있는 상태(`healthy`)가 될 때까지 백엔드 실행을 기다리게 한다.
* 🟡 **`ports`는 Nginx에만 열기** — 백엔드(`backend`)와 DB(`db`)는 외부 포트를 닫아 내부망으로 숨기고, 앞단 Nginx 하나만 바깥과 연결한다.

---

## 3. Docker Compose 관련 점검 명령어

### 1) 실행 및 Nginx 통과 여부 확인

```bash
# 1. yml 문법 오류 및 .env 값 적용 여부 사전 확인
docker compose config

# 2. 3대 컨테이너 · 내부 네트워크 · 볼륨 · 초기 SQL 한 번에 생성 및 실행
docker compose up -d --build

# 3. 3대 상태 확인 (db가 healthy인지, 바깥 포트가 nginx에만 열렸는지 확인)
docker compose ps

# 4. Nginx를 거쳐 백엔드와 DB까지 정상 응답하는지 응답 헤더 포함 확인
curl -i http://localhost:8888/api/products
```

* `curl -i` 응답 상단에 `Server: nginx/...` 줄과 함께 DB 데이터가 정상 출력되면, 요청이 백엔드로 직행하지 않고 **Nginx → 백엔드 → DB** 순으로 정상 통과한 것이다.

### 2) 외부 포트 없이 DB 컨테이너 안으로 직접 들어가기

DB에 `ports`를 열지 않은 상태에서도 터미널에서 컨테이너 안으로 바로 들어가 테이블과 데이터를 조회할 수 있다. 명령어는 **어디에 들어갈지 + 안에서 무엇을 할지** 두 덩어리로 나누어 기억하면 쉽다.

```bash
# 실행 중인 DB 컨테이너 안으로 들어가 MariaDB 바로 실행
docker compose exec db mariadb -u service_user -p service_db
# ^^^^^^^^^^^^^^^^^ ^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
#         |          |                   '-- 🟢 안에서 실행할 원래 MariaDB 접속 명령어
#         |          '---------------------- 🟠 들어갈 대상 서비스 이름 (yml 기준)
#         '--------------------------------- 🔵 실행 중인 컨테이너 안에서 명령 실행 (-it 자동 포함)
```

* 🔵 **`docker compose exec`** — `docker exec`와 달리 키보드 입력 모드(`-it`)가 기본으로 켜져 있어 옵션을 생략할 수 있다.
* 🟠 **`db`** — 긴 컨테이너 이름 대신 `docker-compose.yml`에 적은 짧은 서비스 이름을 쓴다.
* 🟢 **`mariadb -u ...`** — 평소 리눅스에서 DB에 접속하던 명령어를 그대로 붙인다. (컨테이너 껍데기부터 먼저 들어가고 싶다면 `docker compose exec db bash`를 사용한다.)

### 3) 상황별 재실행 · 디스크 용량 정리

| 상황 | 실행할 명령어 | 동작 |
| :--- | :--- | :--- |
| `docker-compose.yml` 설정 일부만 수정했을 때 | `docker compose up -d` | 안 바뀐 DB는 끄지 않고 유지, 바뀐 컨테이너만 자동 교체 |
| 백엔드 코드나 `Dockerfile`을 수정했을 때 | `docker compose up -d --build` | 백엔드 이미지만 새로 빌드한 뒤 교체 실행 (캐시 덕분에 빠름) |
| 초기 SQL을 고쳐 DB를 백지부터 다시 만들 때 | `docker compose down -v` 후 `up -d` | 볼륨까지 삭제되어 기존 데이터가 사라지고 초기 SQL이 처음부터 재실행 |

```bash
# 이미지 · 컨테이너 · 볼륨 · 빌드 캐시별 도커 디스크 사용량 한눈에 보기
docker system df

# 더 이상 쓰지 않는 예전 이미지 골라 삭제하기
docker rmi mariadb:latest nginx:latest
```

---

## 4. 다시 한 번 짚고 넘어가자

> 📌 **잊지 말아야 할 체크포인트 5가지**
>
> 1. **컨테이너 안 백엔드 수신 주소는 `127.0.0.1:<포트번호>`가 아니라 `:<포트번호>`로 연다**
>    * 일반 리눅스 서버에서는 같은 PC 안의 Nginx만 받으려고 `127.0.0.1:<포트번호>`를 썼지만, 컨테이너 안에서 `127.0.0.1`은 자기 자신 외의 모든 접속을 막는다. 다른 컨테이너(Nginx)의 요청을 받으려면 `:<포트번호>`로 열어 두어야 한다.
> 2. **호스트 PC에 같은 포트가 이미 돌아가고 있어도 `EXPOSE`는 충돌하지 않는다**
>    * `EXPOSE`는 안내 표지판일 뿐이고, 컨테이너는 독립된 소형 PC라 내부 포트끼리 겹치지 않는다. 바깥쪽 호스트 포트 번호(`<호스트포트>:<컨테이너포트>`)만 안 쓰는 번호로 연결하면 기존 운영 서버를 끄지 않고도 안전하게 테스트할 수 있다.
> 3. **백엔드뿐 아니라 DB 컨테이너도 `TZ=Asia/Seoul`로 시간대를 함께 맞춘다**
>    * 백엔드만 한국 시간으로 맞추고 DB를 기본값으로 두면, DB가 자동 기록하는 생성 시각과 백엔드가 계산하는 세션 만료 시각이 9시간씩 어긋난다.
> 4. **외부 DB 관리 도구로 봐야 할 때는 `127.0.0.1:<호스트포트>:<컨테이너포트>`처럼 안쪽 문만 연다**
>    * 터미널(`docker compose exec`)은 포트가 없어도 접속되지만 DBeaver 같은 외부 도구는 호스트 포트가 필요하다. 꼭 열어야 할 때는 앞에 `127.0.0.1:`을 붙여 외부 네트워크에는 숨기고 SSH 터널로만 접근하게 제한한다.
> 5. **`COOKIE_SECURE=false`는 로컬 HTTP 테스트 전용이다**
>    * `Secure` 옵션이 꺼져 있으면 암호화되지 않은 `http://` 경로로 세션 쿠키가 그대로 날아가 도청에 취약해진다. 도메인과 HTTPS 인증서를 붙이는 실제 운영 배포에서는 반드시 `.env`에서 `true`로 바꿔야 한다.

---

## 5. 한 줄 정리

결국 많이 해 봐야 할 것 같다. `docker compose` 관련 명령어를 달달 외우기보다는, 컴포즈로 실행할 기본 설정 파일들이 어떤 식으로 구성되는지 이해하고 직접 고쳐 쓸 줄 아는 능력이 훨씬 중요하다. 눈으로만 보고 끝내지 말고 항상 직접 한 번씩 타이핑해서 작성해 보는 습관을 들이자.