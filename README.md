<div align="center">

# 한재용 · Jaeyong Han

### `Backend / AI Developer` · Java · Spring Boot · Python · Docker

SW개발과 Linux라면 사족을 못 쓰는 Backend/AI 엔지니어입니다.<br/>
교육·이커머스·통신 분야에서 **백엔드 서비스**와 **AI Agent**를 만들어 왔습니다.

[![Tech Blog](https://img.shields.io/badge/Tech_Blog-2C3E50?style=flat-square&logo=tistory&logoColor=white)](https://codespeed.tistory.com)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=Gmail&logoColor=white)](mailto:rigizer@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://kr.linkedin.com/in/rigizer)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://instagram.com/jy_han65)

</div>

---

## 🌱 About

모르는 것은 모른다고 솔직하게 말하고, **문제를 해결하는 것**에 집중합니다.
한 번 겪은 이슈는 **원인 분석 · 해결 과정 기록 · 복기**로 남기고, 기존 구성에 의문을 제기하며 개선 방향을 고민합니다.

```yaml
focus:
  - Backend API (Java, Spring Boot, JPA, MyBatis)
  - AI Agent (Python, Node.js, LLM, OCR)
  - Infra (Docker, Jenkins, Nginx, Linux)
based_in: Suwon, KR
career: 2021 ~ (이팝콘 → SSAFY 코치 → 페르세우스그룹 → 글라우드 → SK텔레콤)
```

---

## 🏢 Now — SK텔레콤 · AI Agent Engineer (`2026.08 ~ 2027.12`)

AX기술지원팀에서 서류 검토와 등록 업무를 돕는 AI Agent를 만들고 있습니다.

[SKT, AI 전환 고속도로 뚫는다… 'AX 혁신 2.0' 본격화](https://news.sktelecom.com/232606) (SKT 뉴스룸, 2026.11.01)

**Z.E.Z.(Zero Exposure Zone)** 는 AI에 데이터 원문을 직접 노출하지 않고 업무를 처리하는 프로젝트입니다. 민감한 원본은 별도 영역에서 관리하고, AI에는 메타데이터·비교 토큰·계산값처럼 업무에 필요한 처리 결과만 전달합니다.

### 🔒 Z.E.Z. 프로젝트의 하위 Agent

| Project | Domain | Highlights |
|---------|--------|------------|
| **세무전표 Agent** — 전표 검토 | 세무 · 전자결재 (`2026.10 ~ 2026.12`) | 접수된 전표·증빙자료를 **LLM으로 판정** → 전자결재에 표시할 **검토결과 생성** · Python · Node.js |
| **가족등록 Agent** — 가족관계 등록 | 가족관계/혼인증명 서류 (`2026.08 ~ 2026.10`) | 서류를 **OCR로 읽어** 등록 가능한 가족 선별 → 기존 등록 여부·관계 확인 → **등록까지 연결** · Python · Node.js |

### 🧰 Open Source & Side Projects

> 직접 만들어 공개한 저장소들

- **[galaxybook3go-ubuntu](https://github.com/rigizer/galaxybook3go-ubuntu)** · [Releases](https://github.com/rigizer/galaxybook3go-ubuntu/releases) <sup>OSS</sup>
  갤럭시북3 Go 5G(ARM64)에서 **Ubuntu 26.04**를 쓰기 위한 이식 프로젝트. **단독 개발**.
  **커널 패치 · 디바이스 트리 · 드라이버 4종 · 이미지 빌드 스크립트**로 구성하고, GitHub Actions로 펌웨어를 뺀 부팅 이미지를 배포. 최신 커널(7.3.8)은 실기기 부팅 확인 전.

- **[notepad](https://github.com/rigizer/notepad)** · 실시간 공유 메모장
  10개 채널을 여러 명이 동시에 편집하는 웹 메모장. **Socket.IO**로 변경 사항을 즉시 전파하고, DB 없이 파일로 저장해 **재시작 후에도 내용 복원**.

- **[아이 북 유](https://github.com/project-ibooku)** · 동네 도서 리뷰 앱의 API 서버 (2024.09 — 2025.01)
  도서 리뷰를 위치와 함께 나누고 주변 도서관의 대출 가능 여부를 알려 주는 앱. **2인 팀**에서 **백엔드 API · DB 설계 · 배포 자동화** 담당.
  Java · Spring Boot · JPA · MariaDB 기반.

---

## 💼 Work Experience

### 팀스파르타 · 멀티캠퍼스 · AI 교육 보조강사 (`2026.05 — 2026.08`)

- **팀스파르타** — 생성형 AI 교육 기술튜터 (2026.07 — 2026.08)
- **멀티캠퍼스** — AI Agent 실습코치 (2026.05 — 2026.08)

### 글라우드 · Product Engineering · AI/Data 엔지니어 (`2025.07 — 2025.09`)

- 구강 스캔 데이터 기반 AI 모델 개발 — Python · **TensorFlow** 데이터 처리 및 분석
- GCP VM · Cloud Run · Firebase 환경 사용

### 페르세우스그룹 · 개발팀 · Backend Developer (`2025.02 — 2025.03`)

- **해밀평생교육원 LMS** — Java JSP 기반 시스템 유지/보수 · MSSQL 관리
- 개발서버 이전 + 인수/인계 문서 작성
- 신입 개발자 채용을 위한 문제 출제 + 면접관 참여

### 삼성청년SW아카데미 9-10기 · 프로젝트 실습코치 (`2023.06 — 2024.05`)

- 교육생 프로젝트 코칭 + 전국 교육생 대상 **Linux 코치세션** 진행
- Docker · Jenkins · GitLab CI/CD 학습자료 제공

### 이팝콘 · 데이터수집팀 · Backend Developer (`2021.02 — 2022.05`)

- **한눈에쇼핑** — LG U+ IPTV 홈쇼핑 통합 서비스의 스크래핑 엔진 + 방송 상품 ↔ 온라인 쇼핑몰 상품 매칭 시스템 개발 (Python)
- **데이터 수집엔진** — 국내외 온라인 쇼핑몰 상품정보 웹 스크래핑 엔진 개발 (Java · Python · Node.js · AWS EC2)

---

## 📚 Education & Training

### SKT FLY AI Challenger 8기 · 교육생 (`2025.12 — 2026.02`)

- **[T.mate](https://github.com/skt-dorandoran)** — 청각장애인을 위한 AI 음성 통화 Android 앱 · **팀장** · **Android 앱 총괄** + 통화 시그널링 서버
- 상대방의 말 → **실시간 자막**, 입력한 글 → **음성**으로 전달 · Kotlin · Jetpack Compose · **커스텀 WebRTC**
- **[llm-chatbot](https://github.com/rigizer/llm-chatbot)** — 사용자가 정한 성격과 관계 설정으로 대화하는 LLM 챗봇 · 팀 프로젝트 · **FastAPI + LangChain** 백엔드와 채팅 화면 구현 + **Docker · Nginx Proxy Manager** 서버 구성 문서화
- **대상 (개인부문)** 수상

### 삼성청년SW아카데미 8기 · 교육생, 모바일 트랙 (`2022.08 — 2023.06`)

- [코드스피드](https://github.com/rigizer/codespeed) — IT 취업준비생을 위한 AI 모의면접 App (Java 17 · Spring Boot · JPA · Docker · Jenkins)
- [CAR-BORN](https://github.com/rigizer/carborn) — 블록체인 기반 중고차 거래 플랫폼 (Java · Spring Boot · Klaytn · AWS EC2)
- [비피](https://github.com/rigizer/kiosk-bp) — 우산 대여 키오스크 및 웹 서비스 · **6인 팀 팀장**, 백엔드 3인 중 한 명 · 날씨·주소·키오스크 지점 조회와 원격 관리 API + 라즈베리파이 키오스크 서버 (Spring Boot · JPA · FastAPI)
- [코발트 커피](https://github.com/rigizer/cobalt_coffee) — 카페 주문 Android 앱 · **2인 팀 팀장** · 상품·장바구니·주문 조회·쿠폰 API + Android 상품·주문내역·결제 완료·쿠폰 화면 (Kotlin · Spring Boot · MyBatis)

### 구디아카데미 GDJ29기 · 교육생 (`2020.08 — 2021.02`)

- 금융 오픈플랫폼(자바)기반 핀테크 개발자 양성과정 수료
- **[LMS-X](https://github.com/rigizer/LMS-X)** — 학생·강사·운영자·관리자가 수강 신청, 출석, 과제, 평가를 처리하는 교육기관용 학습 관리 시스템 · **6인 팀** · **초기 구성 · DB 스키마 · 강사 기능** 담당 (Java · Spring Boot · MyBatis · MariaDB · Docker)

---

## 🛠️ Tech Stack

**Languages**
![Java](https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**AI / LLM**
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![OpenAI API](https://img.shields.io/badge/OpenAI_API-412991?style=flat-square)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)

**Backend / Mobile**
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![MyBatis](https://img.shields.io/badge/MyBatis-B22222?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339939?style=flat-square&logo=nodedotjs&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white)
![WebRTC](https://img.shields.io/badge/WebRTC-333333?style=flat-square&logo=webrtc&logoColor=white)

**DB**
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MSSQL](https://img.shields.io/badge/MSSQL-CC2927?style=flat-square)

**DevOps / Infra**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)

**Tools**
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Gradle](https://img.shields.io/badge/Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)

---

## 🏆 Awards

| Tier | Date | Title | Project |
|------|------|-------|---------|
| 🥇 | 2026.02 | **SKT FLY AI Challenger 8기 대상** | 개인부문 |
| 🏅 | 2024.10 | **2024 도서관 데이터 활용 공모전 한국콘텐츠진흥원장상 (장려상)** | [아이 북 유](https://github.com/project-ibooku) — 동네 도서 리뷰 앱 |
| 🥈 | 2023.05 | SSAFY 8기 2학기 자율 프로젝트 우수상 (2위) | [코드스피드](https://github.com/rigizer/codespeed) — AI 모의면접 앱 |
| 🥉 | 2023.04 | SSAFY 8기 2학기 특화 프로젝트 우수상 (3위) | [CAR-BORN](https://github.com/rigizer/carborn) — 중고차 거래 플랫폼 |
| 🥇 | 2023.02 | **SSAFY 8기 2학기 공통 프로젝트 우수상 (1위)** | [비피](https://github.com/rigizer/kiosk-bp) — 우산 대여 키오스크 |
| 🥇 | 2022.11 | **SSAFY 8기 1학기 관통 프로젝트 최우수상 (1위)** | [코발트 커피](https://github.com/rigizer/cobalt_coffee) — 카페 주문 앱 |

## 🎖️ Certifications

- **COS Pro 2급 Python** · YBM IT (2025.03)
- **PCCP Python3 Lv.2** · 그렙 (2024.11)
- **OPIc IL** · ACTFL (2024.11)
- **SQLD** · 한국데이터산업진흥원 (2024.04)
- **정보처리기사** · 한국산업인력공단 (2022.09)
- **정보처리기능사** · 한국산업인력공단 (2019.12)
- **워드프로세서 1급** · 대한상공회의소 (2010.05)

---

## 📊 GitHub

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=rigizer&theme=tokyonight&hide_border=true&date_format=Y-m-j">
  <img alt="GitHub Streak" src="https://streak-stats.demolab.com?user=rigizer&theme=graywhite&hide_border=true&date_format=Y-m-j">
</picture>

</div>

---

<div align="center">
<sub>"첫 번째 사랑은 Java, 두 번째 사랑은 Spring, 마지막 사랑은 Docker."</sub>
</div>
