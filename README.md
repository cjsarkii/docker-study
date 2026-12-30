# 🐳 Docker Study

Docker의 기본 개념과 컨테이너 실습 과정을 TIL(Today I Learned) 형식으로 기록하는 학습 저장소.

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-10B981?style=for-the-badge&logo=rockylinux&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

---

## 📋 기본 학습 목차

Docker의 원리, 이미지·볼륨·컴포즈 기본 사용법과 Git 기초 정리.

- [x] **[0-common](./0-common/common_study.md)** — Git · GitHub 차이, 저장소 초기 연결 및 브랜치 정리 (`2026-12-26 · 12-30`)
- [x] **[1-basics](./1-basics/basics_study.md)** — Docker 원리, 이미지·컨테이너 개념 및 기본 명령어 정리 (`2026-12-26`)
- [x] **[2-dockerfile](./2-dockerfile/dockerfile_study.md)** — Dockerfile 작성 및 나만의 Go 서버 이미지 빌드 (`2026-12-26`)
- [x] **[3-multistage-build](./3-multistage-build/multistage-build_study.md)** — 멀티스테이지 빌드로 Go 서버 이미지 초경량화 (`2026-12-27`)
- [x] **[4-volume-env](./4-volume-env/volume-env_study.md)** — MariaDB 데이터 보존(Volume)과 환경변수(.env) 주입 (`2026-12-27`)
- [x] **[5-docker-compose](./5-docker-compose/docker-compose_study.md)** — docker-compose.yml로 다중 컨테이너 한 번에 구성·통신하기 (`2026-12-30`)

---

## 🧭 내가 작업한 프로젝트로 실제 배포 환경 구성해 보기

직접 만든 서비스나 프로그램을 Docker로 묶고 배포하는 유형별 실전 정리.

- [x] **[web-nginx-backend-db](./guides/web-nginx-backend-db.md)** — 일반적인 구성의 웹사이트(Nginx · 백엔드 · DB) 묶어 보기 (`2026-12-30`)

---

## 💻 실습 환경

- **OS:** Rocky Linux 10.2 (VMware)
- **Docker:** Docker Engine 29.10.2 / Docker Compose v5.8.1