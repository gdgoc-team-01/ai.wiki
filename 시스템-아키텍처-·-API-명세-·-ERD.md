## 📍 시스템 아키텍처 · API 명세 · ERD

> **호반우레이더의 서비스 흐름** · 분실자가 기억하는 특징과 습득자가 찍은 사진으로 후보를 찾고, 두 사람이 채팅에서 물품을 확인합니다.

이 문서는 화면 설계와 서버 구현을 함께 보여줍니다. **설계**는 사용자가 경험할 목표 흐름, **코드 확인**은 해당 저장소에서 확인한 동작을 뜻합니다. 확인 기준은 [Frontend main](https://github.com/gdgoc-team-01/frontend/tree/22ba65b66cc95e3086103447172daa110d63c0e2), [Backend dev](https://github.com/gdgoc-team-01/backend/tree/ec6f9f5ca7b570db47962c406d78c345e55f904a), [AI main](https://github.com/gdgoc-team-01/ai/tree/86c6ddb5ec51e3e7d8445acb80bb1e44245c2ee3)입니다. Backend는 게시글·채팅·배포 설정이 포함된 통합 개발 브랜치를 기준으로 했습니다.

---

## 1. 🧭 전체 서비스 User Flow

아래는 설계된 이용 흐름을 두 장면으로 나눈 도식입니다. 화면 배치와 전환의 디자인 원본은 FigJam 보드에서 확인할 수 있습니다. [Figma Wireflow 원본](https://www.figma.com/board/NL0QRejmZyZtZIeTlIxpWm/High5_Fetch_Wireflow?node-id=0-1)

**① 처음 방문해 캠퍼스의 게시글을 둘러보기**

```mermaid
flowchart LR
    A["첫 접속"] --> B["로그인·인증"]
    B --> C["닉네임 설정"]
    C --> D["캠퍼스 지도"]
    D --> E["구역별 게시글"]
    E --> F["게시글 상세"]
```

**② 내 물건을 찾거나, 주인을 찾기 위해 등록하기**

```mermaid
flowchart TD
    H["홈 · 지도"] --> L["잃어버렸어요<br/>특징·시간·위치 입력"]
    H --> F["주웠어요<br/>사진·시간·위치 입력"]
    L --> M["AI 추천 후보"]
    F --> M
    M -->|확인할 후보 있음| P["상대 게시글 상세"]
    M -->|내 글 남기기| R["분실·습득 글 등록"]
    R --> N["새 관련 글 알림"]
    N --> P
    P --> C["1:1 채팅"]
    C --> X["특징 확인 · 인계 협의"]
```

| 화면에서 보이는 흐름 | 현재 코드와의 접점 |
| :--- | :--- |
| 로그인 → 닉네임 → 홈 | FE는 학교 이메일 인증코드 화면과 모의 로그인 상태를 사용합니다. BE에는 Google OAuth2/OIDC 로그인과 사용자·닉네임 API가 있어, 최종 앱 인증 방식은 연동 확인이 필요합니다. |
| 지도 → 목록 → 상세 | FE에는 캠퍼스 구역 선택 및 게시글 화면이 있고, BE에는 구역·유형별 목록과 상세 조회 API가 있습니다. |
| AI 매칭 → 등록 → 알림 | FE 홈의 분실·습득 버튼은 등록 화면으로 이동합니다. 확인한 FE의 등록 화면은 자리표시자이고 알림 목록은 모의 데이터를 사용합니다. 위 도식의 전체 경로는 서비스 설계입니다. |
| 상세 → 채팅 → 인계 | BE에 채팅방과 메시지 API가 있습니다. 사용자가 채팅에서 물품을 확인하고 인계를 협의합니다. |

---

## 2. 🏗️ 전체 시스템 아키텍처

실선은 코드 또는 배포 설정에서 확인한 연결, 점선은 앱과 운영 환경에서 연결 확인이 필요한 구간입니다. DB 노드는 양쪽 코드가 사용하는 PostgreSQL을 나타내며, 실제 운영 인스턴스 공유 여부는 확인 대상입니다.

```mermaid
flowchart TD
    FE["모바일 앱<br/>Expo · React Native"]
    PX["Caddy<br/>리버스 프록시"]
    BE["Backend<br/>Spring Boot"]
    AI["AI Server<br/>FastAPI"]
    DB[("PostgreSQL")]
    O["Google 로그인"]
    G["Gemini API"]
    FE -.->|HTTP · 채팅 SSE| PX
    PX -->|HTTP| BE
    BE -->|OAuth2 · OIDC| O
    BE -->|JPA · 읽기와 쓰기| DB
    BE -->|HTTP · RestClient| AI
    AI -->|SQL · pgvector 검색| DB
    AI -->|카테고리 분류| G
```

**배포 구성** · BE 워크플로는 `feat/server-deploy` 푸시 시 Docker 이미지를 GHCR에 올리고 배포 러너에서 Compose를 실행하도록 설정돼 있습니다. 운영용 Compose의 구성은 Caddy, Backend, PostgreSQL 17이며 Caddy는 요청을 `backend:8080`으로 전달합니다. AI 주소는 Backend 설정으로 주입합니다. 이 설정만으로 현재 실행 중인 버전, AI 호스트, 앱 배포처 또는 운영 DB의 pgvector 설치 여부까지 확인할 수는 없습니다. [배포 워크플로](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/.github/workflows/deploy.yml) · [운영 Compose](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/docker-compose.prod.yml)

---

## 3. 🧰 기술 스택

| Part | 기술 스택 | 활용 목적 |
| :--- | :--- | :--- |
| Frontend | React Native · Expo · TypeScript · Expo Router · Zustand | 모바일 화면, 인증·탭 내비게이션, 로그인과 게시글 상태 관리 |
| Backend | Java 21 · Spring Boot · Spring MVC · Spring Security OAuth2 Client · Spring Data JPA | 로그인, 게시글·채팅 API, AI HTTP 호출, 메시지 SSE 전송 |
| AI | Python · FastAPI · Uvicorn · PyTorch · Transformers · Google Gen AI SDK · OpenCV · RapidOCR | SigLIP2 임베딩, Gemini 카테고리 분류, 이미지 민감정보 처리 |
| Database | PostgreSQL · pgvector · Psycopg | BE의 게시글·채팅 저장, AI의 게시글과 임베딩 조인 및 후보 검색 |
| Infrastructure | Docker · Compose · Caddy · GitHub Actions · GHCR | Backend 이미지 빌드·배포, 서비스 기동, 외부 요청 프록시 |
| Design | Figma / FigJam | Wireflow 보드에서 사용자 행동과 화면 전환 공유 |
| Collaboration | GitHub · GitHub Wiki · Notion | 파트별 코드·변경 이력, 통합 설계 문서, FE·AI API 계약 공유 |

[Frontend 의존성](https://github.com/gdgoc-team-01/frontend/blob/22ba65b66cc95e3086103447172daa110d63c0e2/package.json) · [Backend 빌드 설정](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/build.gradle) · [AI 의존성](https://github.com/gdgoc-team-01/ai/blob/86c6ddb5ec51e3e7d8445acb80bb1e44245c2ee3/requirements.txt)

---

## 4. 🔄 Frontend · Backend · AI 서버 연동

### 4-1. 등록 전 AI 매칭

FE에서 필요한 입력과 BE→AI 요청 형식은 아래와 같습니다. **FE→BE 공개 매칭 경로는 미확인**입니다. BE에는 두 유형의 AI 호출 클라이언트가 있으며, AI의 두 검색 라우트는 구현돼 있습니다.

| 입력 | 앱에서 전달할 정보 | BE → AI |
| :--- | :--- | :--- |
| 분실 | 물품명·설명, 마지막 확인 시각과 분실 인지 시각, 지도 좌표 | `POST /ai/match/lost` · JSON. 시간은 `last_seen_at`, `noticed_missing_at`, 위치는 `location.x/y` |
| 습득 | 사진, 물품명, 선택 설명, 습득 시각, 지도 좌표 | `POST /ai/match/found` · multipart. `image`, `item_name`, `found_at`, `location_x/y` 등 |

```mermaid
sequenceDiagram
    participant F as Frontend
    participant B as Backend
    participant A as AI Server
    participant D as PostgreSQL
    F->>B: 매칭 입력 전달 (설계)
    B->>A: 유형별 match 요청 (클라이언트 구현)
    A->>D: posts와 post_embeddings에서 반대 유형 후보 검색
    D-->>A: 게시글 ID와 점수 (최대 20개)
    A-->>B: matches 배열 · post_id, score
    B-->>F: 게시글 정보와 추천 목록 표시 (설계)
```

AI는 기존 후보 임베딩을 DB에서 읽고 순위와 ID를 반환합니다. 게시글 상세를 붙여 화면에 표시하는 단계는 앱과 BE의 책임입니다. [BE 호출 코드](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/src/main/java/com/gdg/backend/infra/ai/AiServerClient.java) · [AI 라우트](https://github.com/gdgoc-team-01/ai/blob/86c6ddb5ec51e3e7d8445acb80bb1e44245c2ee3/app/routes.py) · [검색 SQL](https://github.com/gdgoc-team-01/ai/blob/86c6ddb5ec51e3e7d8445acb80bb1e44245c2ee3/app/repository.py) · [AI 내부 아키텍처 및 동작 흐름](https://github.com/gdgoc-team-01/ai/wiki/AI-매칭-시스템-아키텍처-및-동작-흐름)

### 4-2. 게시글 등록 · 이미지 보호 · 임베딩 저장

```mermaid
sequenceDiagram
    participant F as Frontend
    participant B as Backend
    participant D as PostgreSQL
    participant A as AI Server
    F->>B: POST /api/posts · 등록 폼 (BE 수신부 구현)
    opt 이미지 보호 단계 (호출 주체와 시점 미확정)
        B->>A: POST /ai/mask · 이미지 (연동안)
        A-->>B: 마스킹된 JPEG
    end
    B->>D: 게시글과 embedding_outbox를 함께 저장
    Note over B,D: 커밋 후 비동기 처리 · AI 주소 설정 시
    B->>A: POST /ai/embed/lost 또는 /ai/embed/found
    A-->>B: 정상 응답 계약 · embedding, category
    Note over B,D: 응답의 벡터·카테고리 영속화는 확인 필요
```

- **등록과 후속 처리** · BE는 업로드 이미지를 게시글에 연결해 DB에 저장할 수 있습니다. 게시글 커밋 후 리스너가 분실 텍스트 또는 습득 이미지를 AI에 보내며, 호출 성공 시 outbox 작업을 삭제합니다. 확인한 리스너는 응답의 임베딩과 카테고리를 저장하지 않습니다. [등록 서비스](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/src/main/java/com/gdg/backend/application/post/PostService.java) · [임베딩 이벤트 리스너](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/src/main/java/com/gdg/backend/application/post/EmbeddingEventListener.java)
- **계약 차이** · 분실 등록에서 BE는 `post_id`도 보내지만 AI의 `LostText`는 추가 필드를 거부합니다. 게시글 등록은 `zoneLabel`을 저장하는 반면 AI 검색에는 좌표가 필요합니다. 양쪽 계약과 저장 경로를 맞춰야 신규 글이 검색 후보에 포함됩니다. [AI 입력 스키마](https://github.com/gdgoc-team-01/ai/blob/86c6ddb5ec51e3e7d8445acb80bb1e44245c2ee3/app/schemas.py) · [BE 게시글 모델](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/src/main/java/com/gdg/backend/domain/post/Post.java)
- **마스킹 경계** · AI의 `POST /ai/mask`는 독립 API이며 보호 처리한 JPEG를 반환합니다. 공개 저장 또는 외부 이미지 분석에 앞서 이 결과를 재사용하는 것이 설계 의도입니다. 현재 BE 등록·매칭 클라이언트에서 마스킹을 자동 호출하는 경로는 확인되지 않았습니다.

### 4-3. 신규 매칭 알림

| 순서 | 서비스가 의도한 동작 | 확인 범위 |
| :--- | :--- | :--- |
| ① 등록 | 새 게시글의 유형과 카테고리를 확보 | BE 등록 및 AI 분류 API 확인. 분류 결과 저장 연동은 위 4-2 참조 |
| ② 대상 선정 | 같은 카테고리의 반대 유형 게시글 작성자를 알림 대상으로 선택 | 서비스 설계. BE 발송 처리와 푸시 공급자는 미확인 |
| ③ 확인 | 수신자가 알림에서 새 게시글을 열고 채팅으로 이동 | FE 알림 화면은 모의 데이터 사용. 실제 기기 수신은 검증 필요 |

### 4-4. 채팅 및 물품 인계

```mermaid
sequenceDiagram
    participant F as 채팅 화면
    participant B as Backend
    participant D as PostgreSQL
    F->>B: POST /api/chatrooms · postId
    B->>D: 해당 게시글의 채팅방 조회 또는 생성
    B-->>F: 방 정보
    F->>B: GET messages · 대화 내역 조회
    F->>B: GET events · SSE 구독
    F->>B: POST messages · 메시지 전송
    B->>D: 메시지 저장
    B-->>F: SSE message 이벤트
```

위 경로는 BE 구현 기준입니다. 메시지·이벤트의 기본 경로는 `/api/chatrooms/{roomId}`입니다. 사용자는 채팅으로 물품의 특징을 대조하고 인계 방법을 정합니다. FE 모의 채팅 화면과 실제 스트림의 연결은 별도 확인이 필요합니다. [채팅방 컨트롤러](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/src/main/java/com/gdg/backend/presentation/ChatRoomController.java) · [메시지·SSE 컨트롤러](https://github.com/gdgoc-team-01/backend/blob/ec6f9f5ca7b570db47962c406d78c345e55f904a/src/main/java/com/gdg/backend/presentation/ChatMessageController.java)

---

## 5. 📑 API 명세

#### FE

- [FE API 명세서](https://app.notion.com/p/API-41c3df0b367f808fb41ce5204a9e5816?source=copy_link)

#### AI

- [AI API 명세서](https://app.notion.com/p/AI-API-41c3df0b367f80b2a7d8e970e124a506?source=copy_link)

---

## 6. 🗄️ ERD

<!-- ERD를 첨부하고 주요 엔터티의 키와 관계를 설명해 주세요. -->

기존 페이지의 ERD 원본 첨부 자리입니다. 아래는 현재 코드에서 확인되는 주요 관계입니다.

| 관계 | 연결 기준 |
| :--- | :--- |
| 게시글 → 임베딩 작업 | `embedding_outbox.post_id`가 요청 대상 게시글을 참조 |
| 게시글 → 검색 벡터 | AI SQL이 `posts.id = post_embeddings.post_id`로 조인. 운영 스키마와 벡터 저장 주체 확인 필요 |
| 게시글 → 채팅방 → 메시지 | 방은 게시글과 요청자 조합으로 구분하며, 메시지는 `room_id`로 소속 방을 참조 |

[BE 엔터티](https://github.com/gdgoc-team-01/backend/tree/ec6f9f5ca7b570db47962c406d78c345e55f904a/src/main/java/com/gdg/backend/domain) · [AI 검색 스키마 사용처](https://github.com/gdgoc-team-01/ai/blob/86c6ddb5ec51e3e7d8445acb80bb1e44245c2ee3/app/repository.py)
