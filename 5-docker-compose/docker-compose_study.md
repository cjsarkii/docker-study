# 🐳 docker-compose.yml로 다중 컨테이너 한 번에 구성 · 통신하기

📅 **작성일:** 2026-12-30 &nbsp;|&nbsp; 🏷️ **키워드:** `Docker Compose` `docker-compose.yml` `컨테이너 네트워크` `depends_on` `docker compose down`

---

## 1. 도커 컴포즈가 뭘까? (배경)

앞선 1~4파트에서는 컨테이너를 한 번에 하나씩만 띄우는 방식으로 도커를 학습했다. 하지만 실제 서비스는 컨테이너 하나에서 프로그램 하나만 실행하는 구조로 돌아가지 않는다. 이전에 진행했던 개인 프로젝트([personal-office-license](https://github.com/cjsarkii/personal-office-license))를 떠올려 봐도, 웹사이트 하나가 정상 가동되려면 정적 화면(HTML), 이벤트 처리(app.js), 외부 요청을 앞단에서 받아 주는 웹 서버(Nginx), 비즈니스 로직을 처리하는 백엔드(Go), 데이터를 저장하는 데이터베이스(MariaDB) 등 여러 프로그램이 동시에 연결되어야 한다.

이를 도커 환경으로 옮기려면 역할마다 컨테이너를 나누어 여러 대를 함께 띄워야 하는데, 기존처럼 `docker run`만 사용하면 아래 3가지 문제가 발생한다.

1. **긴 실행 명령어 반복** — 매번 MariaDB를 `-p`, `-v`, `--env-file` 옵션까지 붙여서 먼저 띄우고, 이어서 백엔드 서버 컨테이너도 따로 빌드·실행해야 해서 번거롭고 오타가 나기 쉽다.
2. **컨테이너 간 통신 문제** — 컨테이너는 각각 독립된 소형 PC이므로, 백엔드 컨테이너 안에서 `localhost:3306`으로 접속을 시도하면 DB가 아니라 자기 자신을 찾다가 연결이 실패한다.
3. **일괄 관리의 어려움** — 프로젝트 하나를 켜고 끄거나 재배포할 때 엮여 있는 컨테이너, 볼륨, 네트워크를 한 번에 제어하기 어렵다.

이 문제를 해결하기 위해 등장한 도구가 바로 **도커 컴포즈**(Docker Compose)다. 여러 컨테이너와 볼륨, 환경변수, 전용 네트워크를 설정 파일 하나(`docker-compose.yml`)에 묶어 두고 명령어 한 줄로 한꺼번에 띄우고 내릴 수 있게 해 준다.

---

## 2. 도커 컴포즈의 구조와 원리

**컨테이너**를 하나의 독립된 소형 PC로 이해한다면, **도커 컴포즈**는 여러 대의 PC를 **하나의 독립된 사설 네트워크망**으로 묶어 주고 지휘하는 관리자에 가깝다.

![도커 컴포즈 네트워크 및 볼륨 구조](../images/docker_compose_network.png)

* 도커 컴포즈로 컨테이너들을 함께 띄우면 해당 프로젝트 전용 **가상 브리지 네트워크**가 자동 생성된다.
* 같은 네트워크에 묶인 컨테이너들은 내부 DNS 기능을 통해 IP 주소 대신 `docker-compose.yml`에 지어 둔 **서비스 이름**으로 서로를 찾아 통신할 수 있다. (예: Go 서버 `app`에서 `db:3306`으로 MariaDB에 바로 접속)

---

## 3. 다중 컨테이너 구성 및 통신 실습

도커 컴포즈로 Go 서버(`app`)와 MariaDB(`db`)가 통신하는 환경을 구성하는 전체 흐름은 아래와 같다.

```mermaid
flowchart LR
    A["1. Go 코드 · Dockerfile<br/>(DB 드라이버 · 멀티스테이지)"] --> B["2. .env 파일 작성<br/>(DB 계정 · 비밀번호 분리)"]
    B --> C["3. docker-compose.yml<br/>(전체 배치도 작성)"]
    C --> D["4. docker compose up<br/>(네트워크 · 볼륨 · 컨테이너 일괄 기동)"]

    style A fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    style B fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
    style C fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px,color:#4A148C
    style D fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
```

### 1) 멀티스테이지 Dockerfile 작성

```dockerfile
# ==========================================
# 1단계: 빌드 스테이지
# ==========================================
FROM golang:latest AS builder

WORKDIR /app

# 🔵 외부 패키지 목록과 체크섬을 먼저 복사해 빌드 캐시 활용
COPY go.mod go.sum ./
RUN go mod download

# 🟠 실제 소스 코드 복사 및 정적 컴파일
COPY main.go ./
RUN CGO_ENABLED=0 GOOS=linux go build -o server main.go

# ==========================================
# 2단계: 실행 스테이지
# ==========================================
FROM alpine:latest

WORKDIR /app
COPY --from=builder /app/server ./

EXPOSE 8888
CMD ["./server"]
```

* 🔵 `COPY go.mod go.sum ./` · `RUN go mod download` — 외부 DB 드라이버 목록과 위변조 지문 파일을 먼저 복사해 패키지를 내려받는다. 변동이 적은 의존성 단계를 위쪽에 두면, 나중에 `main.go`만 수정해 다시 빌드할 때 캐시를 재사용해 속도가 빨라진다.
* 🟠 `COPY main.go ./` · `RUN ... go build` — 준비된 외부 부품과 함께 Go 서버를 정적 컴파일한다.

> 📌 **잠깐: Dockerfile에서 go.mod · go.sum과 go mod download는 왜 필요할까?**
> 2·3파트에서 만든 서버는 DB 통신이 없는 초소형 서버였다. 하지만 실제 사이트를 운영하려면 `main.go`가 MariaDB와 데이터를 주고받아야 하므로 **DB 전용 드라이버가 필요**하다. `go.mod`와 `go.sum`은 `main.go`가 사용하는 외부 패키지의 **영수증**이자 목록표이며, Go 컴파일러가 실행 파일로 빌드하기 전에 필요한 부품들을 미리 내려받아 조립할 수 있게 준비하는 과정이다.

---

### 2) 환경변수(.env) 파일 세팅

```env
# 관리자(root) 계정 비밀번호
MARIADB_ROOT_PASSWORD=your_root_password

# 서비스 전용 DB 및 일반 사용자 계정 정보 (MariaDB 초기화 + Go 서버 접속 공용)
MARIADB_DATABASE=your_database_name
MARIADB_USER=your_username
MARIADB_PASSWORD=your_user_password
```

컨테이너는 하나의 독립된 PC처럼 동작하지만, **직접 화면을 켜고 GUI 환경으로 초기 설정을 만질 수 없다.**
그래서 4파트에서 배운 것처럼 관리자(`root`) 비밀번호, 최초 실행 시 자동으로 생성할 **데이터베이스** 이름, 일반 사용자 계정과 비밀번호처럼 실행 전 정해 줘야 하는 설정을 이미지가 약속해 둔 **환경변수**로 주입한다. *(실제 비밀번호가 담긴 `.env`는 `.gitignore`로 차단하고, 값만 비운 `.env.example` 양식만 저장소에 올린다.)*

---

### 3) 전체 시스템 배치도 작성 (`docker-compose.yml`)

```yaml
# 🔵 함께 띄울 컨테이너(서비스) 목록 구역
services:
  # 🟠 MariaDB 컨테이너 서비스 정의
  db:
    image: mariadb:latest
    container_name: compose-mariadb
    ports:
      - "3307:3306"
    env_file:
      - .env
    volumes:
      - compose-db-data:/var/lib/mysql

  # 🟢 Go 웹 서버 컨테이너 서비스 정의
  app:
    build: .
    container_name: compose-go-app
    ports:
      - "8888:8888"
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - DB_USER=${MARIADB_USER}
      - DB_PASSWORD=${MARIADB_PASSWORD}
      - DB_NAME=${MARIADB_DATABASE}
    depends_on:
      - db

# 🟣 프로젝트 전용 네임드 볼륨 선언
volumes:
  compose-db-data:
```
<!-- 이 아래쪽 설명도 services빼고는 도대체 무슨 말인지 눈에 잘 안들어오고 안읽혀.. 쉬운언어로 다듬어보자. -->
* 🔵 `services:` — 컨테이너나 네트워크 이름이 아니라, "**지금부터 함께 띄울 컨테이너 목록을 적겠다**"는 최상위 구역 제목이다. 그 아래의 `db`와 `app`이 **각각 독립된 컨테이너 1대씩을 의미**한다.
* 🟠 `db` — 공식 `mariadb:latest` 이미지를 사용하며, `.env` 전체를 주입(`env_file`)하고 네임드 볼륨(`compose-db-data`)을 `/var/lib/mysql`에 연결해 데이터를 보존한다.
* 🟢 `app` — 현재 폴더(`.`)의 `Dockerfile`로 이미지를 직접 빌드(`build: .`)한다. `environment`에서 `${MARIADB_USER}` 문법으로 `.env` 값을 끌어다 치환해 주입하며, `depends_on`으로 `db` 컨테이너가 먼저 켜진 뒤 `app`이 실행되도록 순서를 맞춘다.
* 🟣 `volumes:` — `db`에서 연결한 `compose-db-data` 볼륨을 최상단에 선언해 Docker Compose가 전용 볼륨을 자동 생성·관리하도록 한다.

> 📌 **잠깐: docker-compose.yml은 정확히 어떤 일을 하는 파일일까?**
> 기존에는 `Dockerfile`로 이미지를 굽고, DB 볼륨을 만들고, DB 컨테이너를 띄우고, 네트워크를 연결하고, 서버 컨테이너를 띄우는 일련의 명령어를 사람이 손으로 하나하나 타이핑해야 했다. `docker-compose.yml`은 우리가 직접 치던 **이 일련의 행위와 설정 순서를 기록해 둔 장부**다. 따라서 `docker compose up -d --build` 명령어는 "**yml 장부를 보고 적혀 있는 순서대로 네트워크·볼륨·컨테이너를 한 번에 실행시켜!**"라고 지시하는 중간 지시자로 이해하면 된다.

---

### 4) 일괄 실행 및 상태 · 통신 확인

```bash
# docker-compose.yml 문법 오류 및 .env 치환 결과 사전 검증
docker compose config
```


```bash
# 이미지 빌드 + 네트워크 · 볼륨 생성 + 컨테이너 백그라운드 일괄 기동
docker compose up -d --build
#              ^^ ^^ ^^^^^^^
#              |  |     '-- 🟢 실행 전 build: . 대상 이미지 새로 빌드
#              |  '-------- 🟠 백그라운드 실행 (detached)
#              '----------- 🔵 네트워크 · 볼륨 · 컨테이너 일괄 생성 및 시작
```

* 🔵 `up` — `docker-compose.yml`에 정의된 리소스를 순서대로 생성하고 실행한다.
* 🟠 `-d` — 터미널을 점유하지 않고 백그라운드에서 실행한다.
* 🟢 `--build` — 코드를 수정했을 때 기존 이미지를 재사용하지 않고 `Dockerfile`로 새 이미지를 구워 반영한다.

![docker compose up -d --build 실행 결과](../images/docker_compose_up.png)<br>
<!-- 여기에 `[+] up 5/5`에서 **이미지 빌드 → 전용 네트워크 생성 → 전용 볼륨 생성 → compose-mariadb 시작 → compose-go-app 시작**까지 5단계가 한 줄의 명령어로 자동 완료된 것을 확인할 수 있다. 이 내용이 이미지 설명으로 들어가면 좋을거같아. -->

```bash
# 현재 Compose 프로젝트 소속 컨테이너 상태 확인
docker compose ps

# 생성된 로컬 빌드 이미지 및 자동 생성 볼륨 확인
docker images
docker volume ls
```

![docker compose ps, docker images, docker volume ls 확인 결과](../images/docker_compose_ps.png)

<!-- 여기 아래는 표로 만들어주고 설명 간단하게 넣어줘. 내가 작성한 설명이 맞나? -->
* **`docker compose ps`:** 도커 컴포즈로 구성된 컨테이너 목록 확인
* **`docker images`:** Dockerfile로 작성한 이미지파일 확인

---

### 5) 도커 컴포즈 중지 및 안전한 정리 (`docker compose down`)

띄우는 것만큼 중요한 것이 **이미 실행 중인 컴포즈를 안전하게 내리고 정리하는 방법**이다. `docker compose down`은 뒤에 붙는 옵션에 따라 삭제 범위가 크게 달라지므로 차이를 정확히 구분해서 사용해야 한다.

| 명령어 | 컨테이너 · 네트워크 | DB 볼륨 | 로컬 빌드 이미지 (`5-docker-compose-app`) | 공용 이미지 (`mariadb:latest`) | 주 용도 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `docker compose down` | 삭제 | 유지 | 유지 | 유지 | 평소 서버 중지 · 코드 수정 후 재배포 |
| `docker compose down -v` | 삭제 | **삭제** | 유지 | 유지 | DB 데이터까지 완전히 초기화할 때 |
| `docker compose down -v --rmi local` | 삭제 | **삭제** | **삭제** | 유지 | 실습 종료 후 공용 이미지만 남기고 깔끔 정리 |
| `docker compose down -v --rmi all` | 삭제 | **삭제** | **삭제** | **삭제** | 사용한 모든 이미지까지 완전 제거 |

> 📌 **실무 주의: 운영 서버에서 down -v 절대 주의**
> `-v` 옵션을 붙이면 컨테이너뿐 아니라 **DB 데이터가 저장된 볼륨까지 통째로 삭제**된다. 평소 재시작이나 배포를 위해 내릴 때는 반드시 옵션 없는 `docker compose down`만 사용해야 한다.

이번 실습에서 만든 컨테이너·네트워크·볼륨과 로컬 빌드 이미지는 더 이상 사용하지 않으므로, 공용 이미지(`mariadb`, `nginx`, `hello-world`)만 남기고 아래 명령어로 깔끔하게 정리했다.

```bash
# 컨테이너 · 네트워크 · 볼륨 · 로컬 빌드 이미지 일괄 정리
docker compose down -v --rmi local
#              ^^^^ ^^ ^^^^^^^^^^^
#                |   |       '-- 🟢 build: .로 직접 구운 로컬 이미지만 함께 삭제
#                |   '---------- 🟠 선언된 볼륨까지 함께 삭제
#                '-------------- 🔵 컨테이너와 자동 생성된 네트워크 중지 · 삭제
```

![docker compose down -v --rmi local 정리 결과](../images/docker_compose_down.png)

<!-- 실행 결과 5개 항목(컨테이너 2대, 볼륨 1개, 네트워크 1개, 로컬 이미지 1개)이 한 번에 `Removed` 되었고, `docker images`에서 기존 공용 이미지만 안전하게 남아 있으며 `docker compose ps`가 비워진 것을 확인했다. 이런 멘트도 쓸데없이 작성할 필요없어 -->

---

## 4. 주의사항 · 헷갈렸던 점

> 📌 **도커 컴포즈 실습 중 직접 부딪히고 정리한 핵심 포인트 4가지**
>
> 1. **같은 네트워크에 묶여도 각 컨테이너의 포트는 독립적이다**
>    * `services:`는 컨테이너 목록 구역 이름일 뿐이며, 그 안의 `app`과 `db`는 같은 가상 네트워크(공유기)에 연결된 별개의 PC다. 따라서 `8888`은 오직 `app`의 포트, `3306`은 오직 `db`의 포트다.
> 2. **db에 3307:3306 포트를 열어 둔 진짜 이유** (볼륨과는 무관!)
>    * `app`과 `db`는 도커 내부 네트워크에서 `db:3306`으로 직접 통신하므로, 두 컨테이너 간 통신이나 도커 볼륨 저장을 위해 `3307:3306`을 열 필요는 **전혀 없다.**
>    * `3307:3306`은 **오직 호스트 PC나 DBeaver 같은 외부 도구에서 개발자가 DB 내부를 확인하려고 열어 둔 개발·디버깅용 문**이다. **실제 운영 환경에서는 보안을 위해 db 서비스의 ports 항목 자체를 아예 생략**해 외부 직접 접속을 차단하는 것이 정석이다.
> 3. **MARIADB_DATABASE는 테이블이 아니라 DB 생성**
>    * 환경변수만으로 자동 생성되는 것은 **데이터베이스**(스키마)와 사용자 계정·권한까지다. 테이블 자동 생성이 필요하다면 환경변수가 아니라 초기화 `.sql` 스크립트 파일을 마운트해서 처리한다.
> 4. **도커 컴포즈는 복합 이미지를 굽지 않는다**
>    * `docker compose up --build`를 실행해도 포트·볼륨·비밀번호가 합쳐진 단일 이미지가 생기는 것이 아니다. `app`은 멀티스테이지 Go 이미지만 따로 굽고, `db`는 기존 `mariadb:latest`를 그대로 쓴 뒤, 실행 시점에 설정들을 각각 주입해 독립 컨테이너 2대로 띄운다.

---

## 5. 한 줄 정리

규모가 작은 웹사이트라도 실제 서비스는 단독 컨테이너 하나로 굴러가지 않으므로 **도커 컴포즈**로 여러 컨테이너와 네트워크를 묶어 관리하는 흐름에 익숙해져야 하며, 컨테이너를 수시로 만들고 지우는 도커 세계에서는 띄우는 것만큼 **docker compose down 옵션별 차이를 정확히 알고 안전하게 내리는 습관**이 더 중요하다.