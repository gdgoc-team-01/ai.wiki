# 📍 시스템 아키텍처 · API 명세 · ERD

## 1. 🏗️ 전체 시스템 아키텍처

호반우레이더는 Frontend, Backend, AI Server를 분리하여 구성하며, 각 서버는 API를 통해 연동됩니다.

```mermaid
flowchart TD
    U["User"]
    FE["Frontend<br/>React Native · Expo"]
    PX["Caddy<br/>Reverse Proxy"]
    BE["Backend<br/>Spring Boot"]
    AI["AI Server<br/>FastAPI"]
    DB[("PostgreSQL + pgvector")]
    O["Google OAuth2"]
    G["Gemini API"]

    U --> FE
    FE -->|"REST API · SSE"| PX
    PX -->|"HTTP"| BE
    BE -->|"사용자 인증"| O
    BE -->|"JPA · 데이터 관리"| DB
    BE -->|"REST API"| AI
    AI -->|"SQL · 벡터 검색"| DB
    AI -->|"카테고리 분류"| G

    classDef frontend fill:#e0edff,stroke:#527bb9,color:#17365d
    classDef backend fill:#e1f2e9,stroke:#529576,color:#214e3c
    classDef ai fill:#eee8fa,stroke:#9077ba,color:#402b66
    classDef database fill:#fff1dc,stroke:#bd8b42,color:#79551e
    classDef external fill:#f1f5f9,stroke:#94a3b8,color:#334155

    class FE frontend
    class BE backend
    class AI ai
    class DB database
    class PX,O,G external
```

### 주요 구성 요소 및 역할

| 구성 요소 | 주요 역할 |
| :--- | :--- |
| **Frontend** | 캠퍼스 지도, 게시글 조회 및 작성, AI 매칭 결과, 채팅 및 알림 UI |
| **Backend** | 사용자 인증, 게시글 관리, 채팅 및 알림, AI 서버 연동 |
| **AI Server** | 멀티모달 임베딩 생성, 시공간 기반 매칭, 카테고리 분류, 민감정보 마스킹 |
| **PostgreSQL + pgvector** | 서비스 데이터 및 임베딩 저장, 벡터 유사도 검색 |
| **Caddy** | 외부 요청을 Backend로 전달하는 Reverse Proxy |
| **Google OAuth2** | 사용자 인증 |
| **Gemini API** | 이미지·텍스트 기반 물품 카테고리 분류 |

### 배포 및 운영 구조

- **Docker / Docker Compose** — 컨테이너 기반 서버 실행 및 관리
- **GitHub Actions** — 자동화된 이미지 빌드 및 배포
- **GHCR** — Docker 이미지 저장 및 관리
- **Caddy** — 외부 요청 프록시

> AI 서버의 세부적인 매칭 알고리즘 및 처리 흐름은 [AI 매칭 시스템 아키텍처 및 동작 흐름](https://github.com/gdgoc-team-01/ai/wiki/AI-매칭-시스템-아키텍처-및-동작-흐름)을 참고해 주세요.

---

## 2. 🧰 기술 스택

| Part | Tech Stack | 활용 목적 |
| :--- | :--- | :--- |
| **Frontend** | React Native, Expo, TypeScript | 모바일 애플리케이션 개발 |
| | Expo Router | 화면 전환 및 내비게이션 |
| | Zustand | 클라이언트 상태 관리 |
| | TanStack Query, Axios | 서버 상태 관리 및 API 연동 |
| **Backend** | Java 21, Spring Boot | 서버 및 비즈니스 로직 구현 |
| | Spring MVC | REST API 구현 |
| | Spring Security, OAuth2/OIDC | 사용자 인증 |
| | Spring Data JPA | 데이터베이스 연동 및 데이터 관리 |
| | SSE | 실시간 채팅 메시지 전달 |
| **AI** | Python, FastAPI, Uvicorn | AI 서버 및 API 구현 |
| | PyTorch, Hugging Face Transformers | AI 모델 로딩 및 추론 |
| | SigLIP2 Base 224 | 이미지·텍스트 멀티모달 임베딩 |
| | Gemini API | 물품 카테고리 분류 |
| | OpenCV, RapidOCR, YuNet, ONNX Runtime | 이미지 민감정보 탐지 및 마스킹 |
| **Database** | PostgreSQL | 서비스 데이터 관리 |
| | pgvector | 벡터 임베딩 저장 및 유사도 검색 |
| **Infrastructure** | Docker, Docker Compose | 컨테이너 기반 서버 운영 |
| | Caddy | Reverse Proxy |
| | GitHub Actions, GHCR | 빌드 및 배포 자동화 |
| **Design** | Figma, FigJam | UI/UX 디자인 및 Wireflow 설계 |
| **Collaboration** | Git, GitHub | 버전 관리 및 협업 |
| | GitHub Wiki, Notion | 프로젝트 문서화 및 API 명세 관리 |

### GitHub Repository

| Part | Repository |
| :--- | :--- |
| Frontend | [gdgoc-team-01/frontend](https://github.com/gdgoc-team-01/frontend) |
| Backend | [gdgoc-team-01/backend](https://github.com/gdgoc-team-01/backend) |
| AI | [gdgoc-team-01/ai](https://github.com/gdgoc-team-01/ai) |

---

## 3. 📑 API 명세

### Frontend · Backend

- [FE API 명세서](https://app.notion.com/p/API-41c3df0b367f808fb41ce5204a9e5816?source=copy_link)

### Backend · AI

- [AI API 명세서](https://app.notion.com/p/AI-API-41c3df0b367f80b2a7d8e970e124a506?source=copy_link)

---

## 4. 🗄️ ERD

