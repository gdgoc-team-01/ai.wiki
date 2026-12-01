## 📍 AI 매칭 시스템 아키텍처 및 동작 흐름

> 호반우레이더는 **SigLIP2 기반 이미지·텍스트 검색과 시간·위치 맥락을 결합**하여 관련 분실·습득 게시글을 추천합니다. Gemini는 물품 카테고리 분류에 활용하며, 게시글 등록 시 생성한 임베딩과 카테고리를 이후 매칭 및 알림에 재사용합니다.

## 1. 🔄 전체 AI 서비스 통합 파이프라인

```mermaid
flowchart TD
    U["물품 정보 작성"] --> T{"게시글 유형"}
    T -->|LOST| L["물품명 · 설명<br/>분실 시간 구간 · 좌표"]
    T -->|FOUND| F["물품 사진 · 물품명<br/>습득 시각 · 좌표"]
    F --> M["POST /ai/mask<br/>필요 시 개인정보 보호 처리"]
    L --> ML["POST /ai/match/lost"]
    M --> MF["POST /ai/match/found"]
    subgraph MATCH["AI 매칭"]
        ML --> A["SigLIP2 · Gemini<br/>임베딩 및 카테고리 생성"]
        MF --> A
        A --> B["PostgreSQL + pgvector<br/>후보 필터링 · 가중합 랭킹"]
        B --> R["최대 20개 후보<br/>post_id · score"]
    end
    R --> C{"관련 후보가 있는가?"}
    C -->|있음| CHAT["채팅 · 물품 확인"]
    C -->|없음| REG{"게시글 등록"}
    REG -->|LOST| EL["POST /ai/embed/lost"]
    REG -->|FOUND| EF["POST /ai/embed/found<br/>보호 처리된 이미지 재사용"]
    EL --> V["Embedding · Category"]
    EF --> V
    V --> DB[("Backend에서 DB 저장")]
    DB -.->|"이후 검색에서 재사용"| B
    DB -.-> N["신규 게시글 알림 연계"]
    N -.-> CHAT
    classDef api fill:#e0edff,stroke:#527bb9,color:#17365d,stroke-width:1.3px
    classDef model fill:#eee8fa,stroke:#9077ba,color:#402b66,stroke-width:1.3px
    classDef algo fill:#fff1dc,stroke:#bd8b42,color:#674719,stroke-width:1.3px
    classDef data fill:#e1f2e9,stroke:#529576,color:#214e3c,stroke-width:1.3px
    class M,ML,MF,EL,EF api
    class A model
    class B algo
    class R,V,DB,N,CHAT data
```

<p align="center"><em>Figure 1. 사용자 입력 → AI 매칭 → 게시글 등록 → 데이터 재사용</em></p>

| 단계 | 핵심 처리 | 결과 |
| :--- | :--- | :--- |
| **① 매칭** | 입력 분석, 반대 유형 게시글 검색, 시공간 랭킹 | 추천 후보 최대 20개 |
| **② 연결** | 사용자가 관련 후보 선택 | 채팅 및 물품 인계 협의 |
| **③ 등록** | 관련 후보가 없다면 기존 입력으로 게시글 등록 | 임베딩·카테고리 저장 |
| **④ 재사용** | 저장된 정보 기반 후속 검색 및 알림 연계 | 반복적인 기존 후보 추론 방지 |

> [!NOTE]
> AI 서버의 API와 내부 매칭 알고리즘은 소스코드를 기준으로 설명합니다. 마스킹 호출 시점, 게시글 저장 및 알림 발송 순서는 서비스 연동 설계이며 최종 Backend 구현에 따라 달라질 수 있습니다. FOUND 이미지는 Gemini 전달 및 공개 저장 전 개인정보 보호 정책을 적용하는 것을 전제로 합니다. `/ai/mask`는 매칭·임베딩 API에 자동으로 포함되지 않는 별도 API입니다.

---

## 2. 🔍 AI 서버 내부 매칭 알고리즘

### 2-1. 매칭 요청 및 입력 분석

**분실자의 텍스트와 습득자의 이미지**를 동일한 임베딩 공간에서 비교합니다. 시간과 위치는 임베딩 유사도만으로 구별하기 어려운 물품의 추가적인 식별 단서로 사용합니다.

| | LOST → FOUND | FOUND → LOST |
| :--- | :--- | :--- |
| **API** | `POST /ai/match/lost` | `POST /ai/match/found` |
| 요청 형식 | JSON | multipart/form-data |
| 물품 정보 | `item_name`, `description` | `image`, `item_name`, 선택적 `description` |
| 시간 정보 | `last_seen_at`, `noticed_missing_at` | `found_at` |
| 위치 정보 | `location: {x, y}` | `location_x`, `location_y` |
| **모델 입력** | 물품명 + 설명 | 물품 이미지 |
| **검색 대상** | 습득 게시글 | 분실 게시글 |

시간은 KST 기반 ISO 8601 형식으로, 위치는 캠퍼스 SVG 지도 좌표로 전달합니다. FOUND 요청의 물품명·설명은 API에서 수신하지만 현재 모델 추론에는 사용하지 않습니다. LOST의 선택적 첨부 사진도 기본 매칭 입력에는 포함하지 않습니다.

#### 매칭 파이프라인

```mermaid
flowchart TD
    L["LOST Text<br/>물품명 + 설명"] --> I["요청 유형에 맞는 입력"]
    F["FOUND Image<br/>물품 사진"] --> I
    I --> S["SigLIP2 Base 224<br/>Text 또는 Image Encoder"]
    I --> G["Gemini<br/>텍스트 또는 이미지 분류"]
    S --> E["768차원 Embedding<br/>L2 Normalization"]
    G --> C["Category<br/>예: EARPHONES"]
    E --> Q["PostgreSQL + pgvector"]
    C --> Q
    X["시간 정보 · SVG 좌표"] --> Q
    Q --> P["Candidate Filtering<br/>반대 유형 · OPEN · 카테고리"]
    P --> H["Time Hard Filtering<br/>유효하지 않은 후보 제외"]
    H --> A["Embedding Score<br/>Cosine Similarity"]
    H --> B["Time Score<br/>반감기 48시간"]
    H --> D["Distance Score<br/>반감기 200 SVG"]
    A -->|0.94| W["Weighted Score Fusion<br/>전체 유효 후보 대상"]
    B -->|0.03| W
    D -->|0.03| W
    W --> R["Top-20 Ranking<br/>post_id · score 반환"]
    classDef model fill:#eee8fa,stroke:#9077ba,color:#402b66,stroke-width:1.3px
    classDef algo fill:#fff1dc,stroke:#bd8b42,color:#674719,stroke-width:1.3px
    classDef data fill:#e1f2e9,stroke:#529576,color:#214e3c,stroke-width:1.3px
    class S,G model
    class P,H,A,B,D,W algo
    class E,C,Q,R data
```

<p align="center"><em>Figure 2. 입력 분석부터 최종 가중합 랭킹까지의 매칭 알고리즘</em></p>

| 구성 요소 | 담당 역할 |
| :--- | :--- |
| **SigLIP2 Base 224** | Text/Image Encoder를 통한 768차원 임베딩 생성 및 L2 정규화 |
| **Gemini** | 텍스트·이미지 기반 물품 카테고리 분류 (`gemini-3.6-flash`, 기본 설정) |
| **PostgreSQL + pgvector** | 기존 게시글 및 임베딩 조회, 후보 필터링, 점수 계산 및 랭킹 |

생성형 VLM은 후보별 세부 시각적 특징 검증이나 Reranking에 사용하지 않고, 카테고리 분류에만 활용합니다.

---

### 2-2. Candidate Filtering — 검색 후보 선별

AI 서버는 요청에 대한 임베딩·카테고리·시공간 정보를 PostgreSQL에 전달합니다. `posts`와 `post_embeddings`를 조인하여 다음 조건을 만족하는 후보만 검색 대상으로 사용합니다.

| 필터 | 적용 조건 |
| :--- | :--- |
| **게시글 유형** | 요청과 반대 유형의 게시글만 검색 |
| **게시글 상태** | 해결되지 않은 `OPEN` 게시글만 검색 |
| **카테고리** | 동일 카테고리 또는 `OTHER` 후보 포함 |
| **데이터 유효성** | 유효한 임베딩·시간·위치 정보가 존재하는 후보 |

카테고리 분류 결과가 `OTHER`인 요청에는 카테고리 필터를 적용하지 않습니다. Gemini 분류 실패 시에도 `OTHER`로 처리하여 검색을 계속합니다. 다만 서로 다른 일반 카테고리로 잘못 분류된 정답은 검색에서 제외될 수 있습니다.

---

### 2-3. Time Hard Filtering & Time Score — 시간 정보 처리

정확한 분실 시점을 알기 어렵기 때문에, **마지막 확인 시각부터 분실 인지 시각까지**를 분실 가능 시간 구간으로 정의합니다.

| 변수 | 의미 |
| :--- | :--- |
| `last_seen_at` | 마지막으로 물품을 가지고 있었던 시각 |
| `noticed_missing_at` | 분실 사실을 인지한 시각 |
| `found_at` | 습득자가 물품을 발견한 시각 |

```mermaid
flowchart LR
    A["마지막 확인 이전<br/>후보 제외"] --> B["분실 가능 시간 구간<br/>최대 점수 1.0"] --> C["분실 인지 이후<br/>시간에 따른 감쇠"]
    classDef excluded fill:#fae6e6,stroke:#b66b6b,color:#742f2f
    classDef full fill:#e1f2e9,stroke:#529576,color:#214e3c
    classDef decay fill:#fff1dc,stroke:#bd8b42,color:#674719
    class A excluded
    class B full
    class C decay
```

<p align="center"><em>Figure 3. 습득 시각에 따른 세 가지 처리 구간 (개념도)</em></p>

**① Time Hard Filtering**

$$
 t_{found} < t_{last\_seen} \quad\Rightarrow\quad \text{Exclude}
$$

마지막으로 물품을 가지고 있었던 시각보다 이전에 습득된 후보는 시간적으로 모순된 것으로 판단하여 제외합니다. 유효한 분실 구간(`last_seen_at ≤ noticed_missing_at`)도 확인합니다.

**② 분실 가능 시간 구간과의 차이 계산**

$$
\Delta t = \max(0,\ t_{found}-t_{noticed})
$$

시간 차이는 시간(hour) 단위입니다. 구간 내부에서 습득한 경우 시간 차이를 0으로 처리하고, 분실 인지 이후 습득한 경우에만 경과 시간을 계산합니다.

**③ Exponential Decay 적용**

$$
S_{time}=2^{-\Delta t/48}
$$

시간 반감기는 **48시간**입니다. 분실 가능 구간이 13:00~15:00인 상황을 예시로 들면 다음과 같습니다.

| 습득 시각 | 시간 차이 | Time Score | 처리 |
| :--- | ---: | ---: | :--- |
| 당일 12:00 | — | — | 후보 제외 |
| 당일 14:00 | 0h | **1.000** | 최대 점수 |
| 당일 15:00 | 0h | **1.000** | 최대 점수 |
| 당일 21:00 | 6h | 0.917 | 지수 감쇠 |
| 2일 후 15:00 | 48h | 0.500 | 반감기 도달 |
| 4일 후 15:00 | 96h | 0.250 | 추가 감쇠 |

> 시간 Hard Filtering은 사용자 입력이 정확하다는 가정에 기반하므로, 시간 입력 오류로 인해 정답 후보가 제외될 가능성이 있습니다.

---

### 2-4. Distance Score — 위치 정보 처리

경북대학교 캠퍼스 지도는 **1252 × 1298 SVG 좌표계**를 사용합니다. 분실 위치와 습득 위치의 좌표를 이용해 유클리드 직선거리를 계산합니다.

**① 두 좌표 사이의 거리 계산**

$$
d=\sqrt{(x_{lost}-x_{found})^2+(y_{lost}-y_{found})^2}
$$

| 예시 | X | Y |
| :--- | ---: | ---: |
| LOST | 100 | 100 |
| FOUND | 220 | 190 |
| 좌표 차이 | 120 | 90 |

위 예시의 거리는 $\sqrt{120^2+90^2}=150$ SVG입니다.

**② Exponential Decay 적용**

$$
S_{dist}=2^{-d/200}
$$

거리 반감기는 **200 SVG**입니다. 실제 미터 단위로 보정된 거리나 보행 경로가 아닌, 지도 좌표계에서의 직선거리를 사용합니다.

| 거리 차이 | Distance Score |
| ---: | ---: |
| 0 SVG | **1.000** |
| 100 SVG | 0.707 |
| 200 SVG | 0.500 |
| 400 SVG | 0.250 |
| 600 SVG | 0.125 |

시간 점수와 거리 점수 모두 반감기를 기준으로 관련성이 연속적으로 감소합니다. 시간적으로 모순된 후보를 제외하는 Hard Filtering과 달리, 분실 인지 이후 경과 시간이나 거리만으로 후보를 완전히 제외하지 않습니다.

---

### 2-5. Embedding Similarity & Weighted Score Fusion

**① 임베딩 유사도 계산**

SigLIP2가 생성한 이미지·텍스트 임베딩 사이의 코사인 유사도를 계산합니다. 시간·거리 점수와 동일한 이론적 범위인 0~1로 변환하기 위해 선형 스케일링을 적용합니다.

$$
S_{sim}=\frac{\cos(\theta)+1}{2}
$$

실제 SQL에서는 pgvector의 코사인 거리 연산자 `<=>`를 사용하므로 `1 - cosine_distance / 2`로 계산합니다.

**② 최종 가중합**

| 점수 | 가중치 | 계산 기준 |
| :--- | ---: | :--- |
| Embedding Similarity | **0.94** | 스케일링된 코사인 유사도 |
| Time Score | **0.03** | 시간 반감기 48시간 |
| Distance Score | **0.03** | 거리 반감기 200 SVG |

$$
S_{final}=0.94S_{sim}+0.03S_{time}+0.03S_{dist}
$$

임베딩 유사도를 핵심 검색 기준으로 유지하고 시간·위치는 보조적으로 활용합니다. 작은 시공간 가중치도 임베딩 점수가 비슷한 후보들의 순위를 바꿀 수 있습니다. 가중치 자체가 실제 순위 결정에 대한 영향력의 비율을 뜻하지는 않습니다.

> [!IMPORTANT]
> 임베딩 유사도 기준 Top-N을 먼저 선정한 뒤 재정렬하는 방식이 아닙니다. **필터링을 통과한 전체 후보에 가중합을 적용한 후 Top-20을 선정**합니다. 이를 통해 임베딩 순위가 상대적으로 낮지만 시공간 맥락이 일치하는 후보도 상위에 배치될 수 있습니다.

가중치와 반감기는 [임베딩·시간·위치 가중치 HPO 실험](임베딩·시간·위치-가중치-HPO-실험)을 통해 선정하였습니다. 합성 데이터 기반의 초기 운영 파라미터이며, 실제 서비스 데이터 확보 후 재검증이 필요합니다.

---

### 2-6. Top-20 Ranking — 최종 결과 반환

PostgreSQL에서 최종 점수의 내림차순으로 정렬하며, 동점인 경우 게시글 ID의 오름차순으로 정렬합니다. AI 서버는 최대 20개 후보의 `post_id`와 `score`를 반환합니다.

```json
{
  "matches": [
    { "post_id": 103, "score": 0.6284 },
    { "post_id": 85, "score": 0.5913 }
  ]
}
```

*설명용 가상 응답 예시입니다. 후보가 없다면 `{"matches": []}`를 반환합니다.*

Backend는 반환된 ID를 이용해 추천 게시글의 상세 정보를 조회하고 사용자에게 표시하는 구조입니다. 최종 점수는 후보 순위를 결정하기 위한 값이며 동일 물품일 확률이나 소유권을 나타내지 않습니다.

---

## 3. 📥 등록 파이프라인

추천 목록에 관련 물품이 없으면 사용자가 입력한 정보를 그대로 활용하여 게시글을 등록합니다. 이때 개인정보 보호, 임베딩 생성 및 카테고리 분류를 수행하고, 결과를 저장하여 이후 요청에서 재사용합니다.

```mermaid
flowchart TD
    R["관련 후보 없음<br/>기존 입력으로 등록 요청"] --> T{"등록 유형"}
    T -->|LOST| L["물품명 · 설명"]
    T -->|FOUND| F["물품 이미지"]
    F --> Q{"보호 처리 완료?"}
    Q -->|아니오| M["POST /ai/mask<br/>민감정보 탐지 · 마스킹"]
    Q -->|예| J["보호 처리된 이미지"]
    M --> J
    L --> EL["POST /ai/embed/lost"]
    J --> EF["POST /ai/embed/found"]
    EL --> A["SigLIP2<br/>Embedding 생성"]
    EF --> A
    EL --> G["Gemini<br/>Category 분류"]
    EF --> G
    A --> V["embedding · category 반환"]
    G --> V
    V --> B["Spring Backend<br/>게시글 정보와 함께 저장"]
    B --> P[("posts<br/>category · 시간 · 위치")]
    B --> E[("post_embeddings<br/>post_id · VECTOR 768")]
    P ---|"1 : 1"| E
    P --> N["카테고리 기반 알림 연계"]
    P --> K["이후 매칭 요청에서 재사용"]
    E --> K
    classDef api fill:#e0edff,stroke:#527bb9,color:#17365d,stroke-width:1.3px
    classDef model fill:#eee8fa,stroke:#9077ba,color:#402b66,stroke-width:1.3px
    classDef data fill:#e1f2e9,stroke:#529576,color:#214e3c,stroke-width:1.3px
    class M,EL,EF api
    class A,G model
    class J,V,P,E,N,K data
```

<p align="center"><em>Figure 4. 게시글 등록, 이미지 보호 처리, 임베딩·카테고리 생성 및 재사용 (연동 설계)</em></p>

### 3-1. 이미지 민감정보 탐지 및 마스킹

| API | 요청 | 응답 |
| :--- | :--- | :--- |
| `POST /ai/mask` | multipart/form-data · `image` | 마스킹된 JPEG (`image/jpeg`) |

**탐지 대상 및 처리 방식**

| 탐지 대상 | 활용 기술 | 처리 방식 |
| :--- | :--- | :--- |
| QR 코드 | OpenCV QR Detector | 탐지 영역을 평균색으로 덮음 |
| 얼굴 | OpenCV YuNet | 모자이크 처리 |
| 민감 텍스트 | RapidOCR (PP-OCRv5 한국어), 정규표현식, 키워드 | 주민번호·전화번호·카드번호·학번·이메일 등 마스킹 |
| 카드·신분증 | 카드 형태 검출, 투시 변환, OCR | 민감정보가 확인된 카드 영역 마스킹 |
| 카드 영역 보완 | GrabCut | OCR 단서 기반 영역 추정 및 일부 브랜드 정보 보존 |
| 이미지 메타데이터 | JPEG 재인코딩 | 원본 EXIF 제거 |

물품 식별에 필요한 외형과 브랜드 정보는 가능한 한 유지하면서 개인정보 노출을 줄이는 것이 목표입니다. 자동 마스킹이 모든 민감정보를 검출한다고 보장하지는 않습니다.

> [!NOTE]
> 마스킹은 등록 API의 내부 기능이 아니라 독립적인 API입니다. 이미지가 최초 매칭 시 이미 보호 처리되었다면 등록에서도 해당 이미지를 재사용할 수 있습니다. Gemini에 원본 민감정보가 전달되지 않도록 이미지 분석 전에 개인정보 보호 정책을 적용해야 하며, 실제 호출 순서는 Backend 연동 시 확인이 필요합니다.

### 3-2. 임베딩 및 카테고리 생성

| | LOST 등록 | FOUND 등록 |
| :--- | :--- | :--- |
| **API** | `POST /ai/embed/lost` | `POST /ai/embed/found` |
| 요청 형식 | JSON | multipart/form-data |
| 입력 | `item_name`, `description` | `image` |
| 임베딩 | SigLIP2 Text Encoder | SigLIP2 Image Encoder |
| 카테고리 | Gemini 텍스트 분류 | Gemini 이미지 분류 |
| **응답** | `embedding`, `category` | `embedding`, `category` |

두 API는 동일한 응답 구조를 사용합니다. `embedding`은 768개의 실수로 구성된 벡터이고, `category`는 정규화된 물품 종류입니다.

```text
embedding : float[768]
category  : EARPHONES  (예시)
```

현재 매칭 API는 후보 ID와 점수만 반환하므로, 매칭 이후 등록 API를 호출하면 신규 입력의 임베딩 생성과 카테고리 분류가 다시 수행됩니다. 등록 지원 API 자체는 DB에 게시글을 저장하지 않습니다.

### 3-3. DB 저장 및 데이터 재사용

**게시글 정보와 임베딩은 Backend가 PostgreSQL에 저장합니다.**

| 테이블 | 주요 저장 정보 |
| :--- | :--- |
| `posts` | 게시글 ID, 유형, 물품명·설명, 카테고리, 시간·위치 정보, 이미지 키, 상태 |
| `post_embeddings` | `post_id` (FK, UNIQUE), `embedding` (`VECTOR(768)`) |

`posts.id`와 `post_embeddings.post_id`는 1:1 관계입니다. LOST 게시글에는 텍스트 임베딩, FOUND 게시글에는 이미지 임베딩을 저장합니다.

| 이후 활용 | 데이터 재사용 방식 |
| :--- | :--- |
| **AI 매칭** | 새로운 입력만 모델로 분석하고 기존 게시글의 임베딩·카테고리·시간·위치 정보를 DB에서 조회하여 비교 |
| **신규 게시글 알림** | 저장된 카테고리를 활용하여 동일 카테고리의 반대 유형 게시글 등록 시 관련 사용자 알림 연계 |

> **핵심 설계:** 기존 게시글 전체를 매칭 요청마다 다시 모델에 입력하지 않습니다. 게시글별 임베딩과 카테고리를 저장하고 재사용하여 신규 입력 분석과 DB 검색만 수행할 수 있도록 구성합니다. 알림 대상 조회 및 발송은 Backend의 역할입니다.

---

### 📎 관련 문서

- [AI API 명세서 (Notion)](https://app.notion.com/p/AI-API-41c3df0b367f80b2a7d8e970e124a506?source=copy_link)
- [매칭 Baseline 모델 선정](매칭-Baseline-모델-선정)
- [임베딩·시간·위치 가중치 HPO 실험](임베딩·시간·위치-가중치-HPO-실험)
- [AI 서버 GitHub](https://github.com/gdgoc-team-01/ai) · [API 구현](https://github.com/gdgoc-team-01/ai/blob/main/app/routes.py) · [매칭 SQL](https://github.com/gdgoc-team-01/ai/blob/main/app/repository.py) · [마스킹 구현](https://github.com/gdgoc-team-01/ai/blob/main/app/masking/pipeline.py)
