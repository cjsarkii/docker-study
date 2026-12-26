# 🗂️ Git · GitHub 기초 정리

> 📅 **작성일:** 2026-12-26 &nbsp;|&nbsp; 🏷️ **키워드:** `Git` `GitHub` `원격 저장소` `git push`

---

## 1. 왜 필요한가 (배경)

개발 코드와 학습 기록을 내 컴퓨터 한 곳에만 두면 변경 이력을 추적하기 어렵고, 집 PC · 리눅스 VM · AWS EC2처럼 여러 환경으로 옮겨 작업할 때마다 파일을 수동으로 복사해야 한다. 버전 관리 도구인 **Git**과 온라인 저장소 서비스인 **GitHub**를 함께 연결해 두면 수정 기록을 안전하게 보관하고 어느 환경에서나 동일한 상태로 이어서 작업할 수 있다.

---

## 2. 핵심 개념 및 원리

### Git과 GitHub의 차이

| 구분 | 역할 (비유) | 위치 | 특징 |
| --- | --- | --- | --- |
| **Git** | 코드 변경 이력을 기록하는 사진기 · 타임머신 (버전 관리 도구) | 내 PC · VM (로컬) | 인터넷 없이도 동작. 수정 시점마다 스냅샷(커밋)을 남기고 과거로 되돌리거나 작업 갈래(브랜치)를 분리 가능 |
| **GitHub** | Git 기록을 보관 · 공유하는 온라인 창고 (원격 저장소 서비스) | 인터넷 클라우드 | 여러 환경(집 PC, VM, AWS EC2)에서 코드를 주고받고 작업물을 공개하는 공간 |

### 로컬 폴더와 GitHub 저장소 연결 순서

```mermaid
flowchart LR
    A["1. 로컬 폴더 생성"] --> B["2. GitHub 빈 저장소 생성<br/>(README 체크 해제)"]
    B --> C["3. Git 초기화<br/>(기본 브랜치 지정)"]
    C --> D["4. 첫 파일 작성 후<br/>add → commit"]
    D --> E["5. 원격 주소 등록<br/>및 오타 확인"]
    E --> F["6. 첫 push +<br/>기본 경로 기억 (-u)"]

    style A fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    style B fill:#FEF3C7,stroke:#D97706,color:#78350F
    style C fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    style D fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E
    style E fill:#EDE9FE,stroke:#7C3AED,color:#4C1D95
    style F fill:#DCFCE7,stroke:#16A34A,color:#14532D
```

---

## 3. 실습 및 주요 명령어

**① 기본 형태** (`-u` 옵션으로 로컬·원격 브랜치를 짝지어 기억시키기)
```bash
$ git push -u origin <브랜치명>
```

**② 브랜치명이 `main` 또는 `abc`인 경우** (최초 1회 연결 후에는 `git push`만 입력)
```bash
# 초기 브랜치가 main인 경우
$ git push -u origin main

# 초기 브랜치를 abc로 만든 경우
$ git push -u origin abc

# 한 번 -u로 연결한 뒤 다음 업로드부터
$ git push
```

**③ 이미 GitHub에 올라가 있는 저장소를 다른 PC · AWS EC2로 내려받을 때**
```bash
# 1~6단계를 거치지 않고 폴더 생성과 원격 연결을 한 번에 완료
$ git clone <GitHub 저장소 주소>
```

---

## 4. 주의사항 · 헷갈렸던 점

> 📌 **꼭 기억할 핵심**
>
> - `git commit`까지는 **로컬 환경에만** 기록이 남고, `git push`를 실행해야 **GitHub 원격 저장소**에 업로드된다.
> - **별도 저장소 vs 브랜치:** 완전히 다른 공부나 프로젝트는 상위 폴더에 나란히 새 폴더를 만들어 `git init`한다. 이미 `.git`이 있는 프로젝트 폴더 안쪽에 또 `git init`을 중첩하지 않는다.
> - GitHub에서 새 저장소를 만들 때 `README`나 `.gitignore`를 미리 체크해 생성하면 로컬 첫 커밋과 이력이 엇갈려 충돌이 나므로 **빈 저장소 상태**로 만든다.

---

## 5. 한 줄 정리

Git은 내 컴퓨터의 버전 기록기, GitHub는 그 기록을 보관하는 온라인 창고이며, 새 로컬 폴더는 `init → commit → remote add → push -u` 순서로 연결한다.