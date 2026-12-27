# 📦 MariaDB 데이터 보존(Volume)과 환경변수(.env) 주입

📅 **작성일:** `2026-12-27` &nbsp;|&nbsp; 🏷️ **키워드:** `Volume` `Named Volume` `Anonymous Volume` `환경변수` `.env` `--env-file`

---

## 1. 컨테이너에 MariaDB 실행하기

컨테이너는 하나의 독립된 소형 PC이므로 웹 서버뿐만 아니라 **MariaDB** 같은 데이터베이스도 그대로 띄울 수 있다.

```bash
# 볼륨 없이 MariaDB 컨테이너 백그라운드 실행 (환경변수로 root 비밀번호 설정)
docker run -d --name test-mariadb -p 3307:3306 -e MARIADB_ROOT_PASSWORD=1234 mariadb:latest
#          ^^ ^^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^
#          |          |                |                     |                      '-- 🟡 공식 MariaDB 이미지
#          |          |                |                     '------------------------- 🟣 환경변수 주입 (-e)
#          |          |                '----------------------------------------------- 🟢 호스트:컨테이너 포트 연결
#          |          '---------------------------------------------------------------- 🟠 컨테이너 이름 지정
#          '--------------------------------------------------------------------------- 🔵 백그라운드 실행
```

* 🔵 `-d` — 컨테이너를 백그라운드에서 실행한다.
* 🟠 `--name test-mariadb` — 컨테이너 이름을 `test-mariadb`로 지정한다.
* 🟢 `-p 3307:3306` — 호스트의 `3307` 포트와 컨테이너 내부 MariaDB 기본 포트(`3306`)를 연결한다. (호스트 PC에서 이미 사용 중일 수 있는 `3306` 포트와 충돌을 피하기 위해 `3307`로 분리)
* 🟣 `-e MARIADB_ROOT_PASSWORD=1234` — 컨테이너 내부로 **환경변수**를 전달해 초기 `root` 계정 비밀번호를 설정한다. MariaDB 공식 이미지는 보안상 초기 비밀번호를 넘기지 않으면 실행을 거부한다.
* 🟡 `mariadb:latest` — Docker Hub의 공식 MariaDB 최신 이미지다.

> 📌 **참고: 내 PC에 MariaDB 이미지가 없는데 어떻게 실행될까?**
> 앞서 `nginx`를 실행할 때도 내 PC에 이미지가 없었지만 정상적으로 실행됐다. Docker는 먼저 로컬 PC의 이미지 목록(`docker images`)에서 해당 이미지를 찾고, 없으면 공식 저장소인 **Docker Hub**에서 자동으로 내려받은(`docker pull`) 뒤 컨테이너를 실행한다.

![도커 이미지 자동 다운로드 및 실행 흐름](../images/volume_docker_pull_flow.png)

---

## 2. 컨테이너 내부 MariaDB 접속 및 데이터 생성

이미 실행 중인 컨테이너 안으로 들어가 MariaDB에 접속할 때는 `docker exec` 명령어를 사용한다.

```bash
# 실행 중인 test-mariadb 컨테이너 내부의 MariaDB에 root 계정으로 접속
docker exec -it test-mariadb mariadb -u root -p
#      ^^^^ ^^^ ^^^^^^^^^^^^ ^^^^^^^^^^^^^^^^^^
#        |   |       |               '-- 🟣 컨테이너 내부에서 실행할 명령어
#        |   |       '------------------ 🟢 접속할 대상 컨테이너 이름
#        |   '-------------------------- 🟠 대화형 터미널 연결 (-i + -t)
#        '------------------------------ 🔵 실행 중인 컨테이너에 명령 전달
```

* 🔵 `exec` — 이미 실행 중인 컨테이너 내부에서 명령어를 실행한다.
* 🟠 `-it` — `-i`(키보드 입력 유지)와 `-t`(터미널 화면 할당)를 합친 옵션이다. 비밀번호 입력처럼 대화형 상호작용이 필요할 때 반드시 붙여야 한다.
* 🟢 `test-mariadb` — 명령을 실행할 대상 컨테이너 이름이다.
* 🟣 `mariadb -u root -p` — 컨테이너 내부의 MariaDB에 `root` 계정으로 비밀번호 입력 접속을 요청한다.

컨테이너의 `3306` 포트를 호스트의 `3307` 포트와 연결해 두었기 때문에, 터미널뿐만 아니라 **DBeaver** 같은 **DB GUI 클라이언트**(DB 관리 도구)로도 그래픽 환경에서 동일하게 접속하고 확인할 수 있다.

| 터미널 접속 확인 (`docker exec`) | DBeaver(DB GUI 클라이언트) 접속 확인 (`3307` 포트) |
| :---: | :---: |
| ![터미널 MariaDB 초기 접속](../images/volume_mariadb_terminal_init.png) | ![DBeaver 3307 포트 초기 접속](../images/volume_mariadb_dbeaver_init.png) |

접속 후에는 일반 DB와 동일하게 데이터베이스와 테이블을 생성하고 데이터를 저장할 수 있다.

```sql
-- 테스트용 데이터베이스 생성 및 선택
CREATE DATABASE test_db;
USE test_db;

-- 자동 증가 ID와 문자열 컬럼을 가진 memo 테이블 생성
CREATE TABLE memo (
    id INT AUTO_INCREMENT PRIMARY KEY,
    content VARCHAR(100)
);

-- 테스트 데이터 1건 삽입 및 조회
INSERT INTO memo (content) VALUES ('데이터 1');
SELECT * FROM memo;
```

| 터미널에서 데이터 조회 결과 | DBeaver에서 동일 데이터 조회 결과 |
| :---: | :---: |
| ![터미널 memo 테이블 조회](../images/volume_memo_terminal.png) | ![DBeaver memo 테이블 조회](../images/volume_memo_dbeaver.png) |

---

## 3. 왜 도커 볼륨(Volume)이 필요할까?

컨테이너를 삭제(`docker rm`)하고 같은 이미지로 새 컨테이너를 띄우는 것은 **기존 PC를 폐기하고 새 PC에 OS를 새로 설치하는 것**과 같다. 도커 환경에서는 아래와 같은 이유로 컨테이너를 수시로 폐기하고 새로 띄우는 게 일상이다.

1. **DB 버전 업그레이드 및 보안 패치** — 기존 컨테이너를 삭제하고 새 버전 이미지로 다시 띄워야 한다.
2. **포트·메모리·환경변수 설정 변경** — `docker run` 실행 옵션을 바꾸려면 기존 컨테이너를 지우고 새로 만들어야 한다.
3. **장애 발생 시 초기화** — 문제가 생긴 컨테이너를 버리고 깨끗한 새 컨테이너로 교체한다.

따라서 DB처럼 반드시 보존되어야 하는 데이터를 컨테이너 내부에만 두면, 컨테이너 교체 순간 데이터가 모두 유실된다. 이 문제를 해결하기 위해 컨테이너 바깥(호스트 PC)에 **외장 하드** 역할을 하는 **도커 볼륨**(Docker Volume)을 두고 컨테이너와 연결(마운트)해서 사용한다.

![도커 볼륨의 MariaDB 데이터 보존 구조](../images/volume_architecture.png)

컨테이너 내부의 MariaDB는 평소처럼 `/var/lib/mysql` 경로에 데이터를 저장하지만, `-v` 옵션으로 도커 볼륨과 연결되어 있으면 실제로는 **호스트 PC의 도커 볼륨 영역에 바로 기록**된다. 덕분에 기존 컨테이너(`test-mariadb`)를 삭제하고 새 컨테이너(`test-mariadb-2`)를 띄워 같은 볼륨만 다시 연결하면 기존 데이터를 그대로 이어서 사용할 수 있다.

---

## 4. 도커 볼륨 생성 및 연결 실습

### 1) 도커 볼륨(외장 하드) 생성 및 확인

```bash
# 도커가 관리하는 전용 볼륨(네임드 볼륨) 생성
docker volume create my-mariadb-data

# 생성된 도커 볼륨 목록 확인
docker volume ls
```

![docker volume ls로 확인한 네임드 볼륨과 익명 볼륨](../images/volume_ls_anonymous.png)

> 📌 **잠깐: 목록에 보이는 64자리 랜덤 문자열 볼륨 2개는 뭘까?**
> 앞에서 `-v` 볼륨 연결 없이 `test-mariadb` 컨테이너를 2번 띄웠을 때 Docker가 자동으로 생성한 **익명 볼륨**(Anonymous Volume)이다. `mariadb` 공식 이미지의 Dockerfile 안에 `VOLUME /var/lib/mysql`이 미리 선언되어 있어, 사용자가 볼륨 이름을 지정하지 않으면 Docker가 임의의 64자리 ID로 외장 하드를 만들어 연결해 둔다. 만약 볼륨을 지정하지 않고 DB 컨테이너를 삭제해 버렸다면, `docker volume ls`에서 해당 익명 볼륨 ID를 찾아 새 컨테이너에 연결해 데이터를 복구할 수 있다.

### 2) 새 컨테이너에 도커 볼륨 연결

```bash
# my-mariadb-data 볼륨을 컨테이너 내부(/var/lib/mysql)에 연결해 MariaDB 실행
docker run -d --name test-mariadb-2 -p 3307:3306 -e MARIADB_ROOT_PASSWORD=1234 -v my-mariadb-data:/var/lib/mysql mariadb:latest
#                                                                              ^^ ^^^^^^^^^^^^^^^ ^^^^^^^^^^^^^^
#                                                                               |        |              '-- 🟢 컨테이너 내부 DB 저장 경로
#                                                                               |        '----------------- 🟠 연결할 호스트 도커 볼륨 이름
#                                                                               '-------------------------- 🔵 볼륨 연결 옵션 (--volume)
```

* 🔵 `-v` — 외부 볼륨과 컨테이너 내부 경로를 연결(마운트)하는 옵션이다. 포트 연결(`-p`)과 마찬가지로 **호스트 : 컨테이너** 순서로 적는다.
* 🟠 `my-mariadb-data` — 호스트 PC에 생성된 도커 볼륨 이름이다. (`docker volume create`를 미리 하지 않아도 `-v` 실행 시 자동 생성된다.)
* 🟢 `/var/lib/mysql` — **컨테이너 내부**에서 MariaDB가 실제 DB 파일을 저장하는 기본 경로다.

> 📌 **잠깐: /var/lib/mysql은 호스트 경로일까, 컨테이너 경로일까?**
> `/var/lib/mysql`은 호스트 PC 경로가 아니라 **MariaDB 컨테이너 내부의 기본 데이터 저장 경로**다. 호스트 PC의 실제 저장 위치는 도커가 `/var/lib/docker/volumes/<볼륨이름>/_data` 아래에서 알아서 관리한다. 참고로 내부 저장 경로는 이미지마다 고정된 기본값이 다르다. (예: MariaDB·MySQL은 `/var/lib/mysql`, PostgreSQL은 `/var/lib/postgresql/data`)

### 3) 알아두면 좋은 도커 볼륨 관리 명령어

```bash
# 특정 볼륨의 상세 정보(호스트 PC 실제 저장 경로 Mountpoint 등) 확인
docker volume inspect my-mariadb-data

# 어떤 컨테이너에도 연결되지 않은 미사용 익명 볼륨 일괄 정리 (네임드 볼륨은 기본 유지)
docker volume prune

# 사용하지 않는 특정 볼륨 직접 삭제 (연결된 컨테이너를 먼저 삭제해야 함)
docker volume rm my-mariadb-data
```

---

## 5. 환경변수로 DB 초기 설정 분리하기 (.env)

### 환경변수가 정확히 뭘까?

**환경변수**(Environment Variable)는 프로그램 소스 코드나 도커 이미지를 직접 수정하지 않고, **컨테이너를 실행하는 시점에 바깥에서 주입하는 설정값**이다.

DB 계정·비밀번호·초기 데이터베이스 이름처럼 보안에 민감하거나 개발·운영 환경마다 달라지는 값을 이미지 안에 박아 두면 보안 사고 위험이 크고, 값이 바뀔 때마다 이미지를 다시 빌드해야 한다. 환경변수를 활용하면 컨테이너가 처음 켜질 때 지정한 비밀번호, 전용 DB, 일반 사용자 계정과 권한까지 자동으로 세팅할 수 있다.

> 📌 **참고: 이미지마다 약속된 환경변수 이름이 다르다**
> `MARIADB_ROOT_PASSWORD`는 Docker 자체가 정한 명령어가 아니라, `mariadb` 이미지 제작자가 초기 실행 스크립트(`docker-entrypoint.sh`)에서 읽어 가도록 미리 약속해 둔 이름이다.

| DB 이미지 | 관리자 비밀번호 | 자동 생성 DB 이름 | 일반 계정 / 비밀번호 |
| --- | --- | --- | --- |
| **MariaDB** (`mariadb`) | `MARIADB_ROOT_PASSWORD` | `MARIADB_DATABASE` | `MARIADB_USER` / `MARIADB_PASSWORD` |
| **MySQL** (`mysql`) | `MYSQL_ROOT_PASSWORD` | `MYSQL_DATABASE` | `MYSQL_USER` / `MYSQL_PASSWORD` |
| **PostgreSQL** (`postgres`) | `POSTGRES_PASSWORD` | `POSTGRES_DB` | `POSTGRES_USER` |

---

### .env 파일 분리 및 --env-file 주입 흐름

실제 운영 환경에서는 모든 권한을 가진 `root` 계정만 쓰면 보안에 매우 취약하다. 또한 여러 환경변수를 매번 `-e` 옵션으로 길게 나열하면 오타와 터미널 기록 노출 위험이 크다. 그래서 설정값을 `.env` 파일에 모아 두고 `--env-file`로 한 번에 주입한다.

```mermaid
flowchart LR
    A["1. .env 파일 생성<br/>(민감한 설정값 분리)"] --> B["2. 환경변수 작성<br/>(ROOT PW, DB, USER, PW)"]
    B --> C["3. --env-file 옵션 전달<br/>(docker run 실행 시 일괄 주입)"]
    C --> D["4. MariaDB 자동 초기화<br/>(전용 DB · 일반 계정 · 권한 생성)"]

    style A fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    style B fill:#FFF3E0,stroke:#FB8C00,stroke-width:2px,color:#E65100
    style C fill:#F3E5F5,stroke:#8E24AA,stroke-width:2px,color:#4A148C
    style D fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
```

### 1) 새 볼륨 준비 및 .env 파일 작성

MariaDB의 자동 초기화 환경변수는 **비어 있는 새 볼륨**에서만 동작하므로, 실습용 새 볼륨을 준비하고 `4-volume-env/.env` 파일을 작성한다.

```bash
# .env 실습용 새 도커 볼륨 생성
docker volume create my-mariadb-env-data
```

```env
# 관리자(root) 계정 비밀번호
MARIADB_ROOT_PASSWORD=rootpass1234

# 컨테이너 최초 실행 시 자동으로 생성할 데이터베이스 이름
MARIADB_DATABASE=dyb_test

# 서비스 전용 일반 사용자 계정 및 비밀번호 (위 DB 권한 자동 부여)
MARIADB_USER=dyb_user
MARIADB_PASSWORD=userpass1234
```

> 📌 **환경변수 파일 작성 시 주의사항**
> 1. `.env` 파일의 주석은 `//`가 아니라 `#`을 사용한다. 특히 Docker `--env-file`은 값 뒤에 같은 줄로 붙인 주석(`KEY=1234 # 주석`)을 값의 일부로 읽어 버리므로, 주석은 반드시 **윗줄에 따로** 작성한다.
> 2. 실제 비밀번호가 담긴 `.env` 파일은 절대 GitHub에 올리지 않는다. `.gitignore`에 `.env`를 등록해 추적을 차단하고, 비밀번호 값만 비운 `.env.example` 양식 파일만 저장소에 올린다.

### 2) --env-file 옵션으로 컨테이너 실행

```bash
# .env 파일의 환경변수를 일괄 주입하며 MariaDB 컨테이너 실행
docker run -d --name env-mariadb -p 3307:3306 --env-file .env -v my-mariadb-env-data:/var/lib/mysql mariadb:latest
#                                             ^^^^^^^^^^ ^^^^ ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
#                                                 |       |                     '-- 🟢 새 볼륨 연결
#                                                 |       '------------------------ 🟠 읽어 올 환경변수 파일
#                                                 '-------------------------------- 🔵 파일 기반 환경변수 주입 옵션
```

### 3) 자동 생성된 일반 계정(dyb_user)과 DB(dyb_test) 확인

```bash
# root가 아닌 .env로 자동 생성된 일반 계정(dyb_user)으로 접속
docker exec -it env-mariadb mariadb -u dyb_user -p
```

수동으로 `CREATE DATABASE`나 계정 생성을 실행하지 않았는데도 `dyb_user` 접속과 `dyb_test` 생성이 완료됐으며, `root`와 달리 허용된 `dyb_test`만 조회되는 권한 격리까지 확인할 수 있다.

| 터미널 일반 계정(`dyb_user`) 접속 결과 | DBeaver에서 자동 생성된 `dyb_test` 확인 |
| :---: | :---: |
| ![dyb_user 터미널 접속 및 DB 조회](../images/volume_env_terminal.png) | ![DBeaver dyb_test 자동 생성 확인](../images/volume_env_dbeaver.png) |

---

## 6. 주의사항 · 헷갈렸던 점

> 📌 **도커 볼륨과 환경변수 사용 시 꼭 기억할 3가지**
> 1. **모든 이미지가 익명 볼륨을 자동으로 만들어 주진 않는다**
>    * `mariadb`처럼 이미지 제작자가 Dockerfile에 `VOLUME`을 선언해 둔 경우에만 익명 볼륨이 자동 생성된다. 중요한 데이터를 다루는 컨테이너는 항상 사전에 **네임드 볼륨**을 명시해(`-v 이름:경로`) 연결하는 습관을 들인다.
> 2. **이미 실행 중인 컨테이너에는 볼륨을 뒤늦게 연결할 수 없다**
>    * 익명 볼륨이든 네임드 볼륨이든 컨테이너 실행 도중에 연결 설정을 바꿀 수 없다. 볼륨을 변경하거나 익명 볼륨 데이터를 복구하려면 반드시 기존 컨테이너를 중지·삭제(`stop` → `rm`)한 뒤, 새 컨테이너를 `docker run -v ...`로 띄워 연결해야 한다.
> 3. **초기화 환경변수는 비어 있는 볼륨에서 최초 1회만 적용된다**
>    * 이미 DB 파일이 저장된 볼륨에 새 `.env`나 다른 `MARIADB_ROOT_PASSWORD`를 넣어 컨테이너를 띄워도 기존 비밀번호가 덮어씌워지지 않고 볼륨에 저장된 기존 설정이 그대로 유지된다.

---

## 7. 한 줄 정리

도커 세계에서는 컨테이너를 수시로 폐기하고 새로 띄우는 일이 잦으므로, 보존이 필요한 데이터는 반드시 **도커 볼륨**으로 분리해 연결하고 계정·비밀번호 같은 설정은 **환경변수**(`.env`)로 안전하게 주입하자.