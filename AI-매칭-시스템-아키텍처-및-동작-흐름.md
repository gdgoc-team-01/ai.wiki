## 📍 AI 매칭 시스템 아키텍처 및 동작 흐름

> 호반우레이더는 SigLIP2 기반 이미지·텍스트 검색에 분실·습득 시간과 위치 정보를 결합하여 관련 게시글을 추천한다. Gemini는 물품 카테고리 분류에 활용하며, 게시글 등록 시 임베딩과 카테고리를 저장하여 이후 매칭 및 알림에 재사용한다.

## 1. 🔄 전체 AI 서비스 통합 파이프라인

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/gdgoc-team-01/ai/images/ai-system/integrated-pipeline.png" alt="AI 서비스 통합 파이프라인" width="95%">
</p>
<p align="center"><em>Figure 1. 사용자 입력부터 AI 매칭, 게시글 등록, 데이터 재사용 및 알림까지의 전체 흐름</em></p>

사용자가 분실·습득 정보를 입력하면 Backend가 AI 서버에 매칭을 요청한다. AI 서버는 입력에 대한 임베딩 및 카테고리를 생성하고, PostgreSQL + pgvector에 저장된 반대 유형의 게시글을 검색하여 최대 20개의 후보를 반환한다.

추천 목록에 관련 물품이 존재하면 채팅을 통해 물품을 확인한다. 관련 물품이 없다면 입력한 정보를 재사용하여 게시글을 등록하고, 해당 게시글의 임베딩과 카테고리를 저장한다.

### 주요 모델 및 시스템의 역할

| 구성 요소 | 역할 |
| :--- | :--- |
| SigLIP2 Base 224 | 분실 텍스트 및 습득 이미지의 768차원 임베딩 생성 |
| Gemini | LOST 텍스트 / FOUND 이미지 기반 물품 카테고리 분류 |
| RapidOCR (PP-OCRv5 한국어), OpenCV | 사진 내 민감정보 탐지 및 마스킹 |
| FastAPI | 매칭, 임베딩 생성, 마스킹 API 제공 |
| PostgreSQL + pgvector | 게시글 및 임베딩 조회, 후보 필터링, 가중합 점수 계산 및 랭킹 |
| Spring Backend | AI API 호출, 게시글·임베딩 저장 및 서비스 기능 연계 |

> **구현 범위:** AI 서버의 API 및 내부 검색 로직은 AI 레포지토리 main 브랜치 기준이다. 게시글 저장, 마스킹 호출 순서 및 신규 게시글 알림 연계는 서비스 연동 설계를 나타내며, 최종 Backend 구현에 따라 달라질 수 있다. 이미지가 이미 마스킹되었다면 등록 시 재사용하며, Gemini에 이미지를 전달하기 전 개인정보 보호 정책을 적용하는 것을 전제로 한다.

---

## 2. 🔍 AI 서버 내부 매칭 알고리즘

### 2-1. 매칭 요청 및 입력 정보 분석

| 구분 | LOST → FOUND | FOUND → LOST |
| :--- | :--- | :--- |
| API | `POST /ai/match/lost` | `POST /ai/match/found` |
| 요청 형식 | JSON | multipart/form-data |
| 물품 정보 | `item_name`, `description` | `image`, `item_name`, 선택적 `description` |
| 시간 정보 | `last_seen_at`, `noticed_missing_at` | `found_at` |
| 위치 정보 | `location: {x, y}` | `location_x`, `location_y` |
| SigLIP2 입력 | 물품명 + 설명 | 이미지 |
| Gemini 입력 | 물품명 + 설명 | 이미지 |
| 검색 대상 | FOUND 게시글 | LOST 게시글 |

분실자의 텍스트는 SigLIP2 Text Encoder에, 습득자의 이미지는 Image Encoder에 입력한다. 두 인코더는 서로 다른 모달리티를 동일한 임베딩 공간에 표현하며, 생성된 768차원 벡터를 L2 정규화한다.

Gemini는 동일한 입력으로 물품 카테고리를 분류한다. 생성형 VLM은 후보별 세부 특징 검증에 사용하지 않고, 카테고리 분류에만 활용한다. 현재 기본 설정 모델은 `gemini-3.6-flash`이다.

> FOUND 요청의 물품명과 선택적 설명은 API에서 수신하지만, 현재 이미지 임베딩 생성 및 카테고리 분류에는 사용하지 않는다. 분실자의 선택적 첨부 사진 역시 기본 매칭 입력에 포함되지 않는다.

### 2-2. 매칭 파이프라인

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/gdgoc-team-01/ai/images/ai-system/matching-flow.png" alt="AI 매칭 알고리즘 흐름" width="100%">
</p>
<p align="center"><em>Figure 2. 입력 분석, 후보 필터링, 세 가지 점수 계산 및 최종 랭킹</em></p>

### 2-3. Candidate Filtering

AI 서버는 쿼리 임베딩, 카테고리, 시간 및 SVG 위치 좌표를 검색 조건으로 사용하여 PostgreSQL에서 `posts`와 `post_embeddings`를 조인한다.

- **게시글 유형:** LOST 요청은 FOUND, FOUND 요청은 LOST 게시글만 검색한다.
- **게시글 상태:** 해결되지 않은 `OPEN` 게시글만 검색한다.
- **카테고리:** 요청과 동일한 카테고리 및 `OTHER` 후보를 포함한다. 요청 카테고리가 `OTHER`라면 카테고리 필터를 적용하지 않는다.
- **유효성:** 유효한 임베딩·시간·위치 정보가 없는 후보를 제외한다.

Gemini 분류 실패 시 `OTHER`를 반환하여 임베딩 기반 매칭을 계속 진행할 수 있도록 한다. 단, 서로 다른 일반 카테고리로 잘못 분류된 정답 후보는 제외될 수 있다.

### 2-4. Time Hard Filtering 및 시간 점수

분실 시점은 정확하게 특정하기 어렵기 때문에 마지막으로 물품을 확인한 시각과 분실 사실을 인지한 시각 사이를 **분실 가능 시간 구간**으로 정의한다.

| 변수 | 의미 |
| :--- | :--- |
| `last_seen_at` | 마지막으로 물품을 확인한 시각 |
| `noticed_missing_at` | 분실 사실을 인지한 시각 |
| `found_at` | 습득자가 물품을 발견한 시각 |

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/gdgoc-team-01/ai/images/hpo/time-logic.png" alt="시간 계산 로직" width="90%">
</p>
<p align="center"><em>Figure 3. 분실 가능 시간 구간에 따른 후보 필터링 및 시간 점수 계산 (HPO 실험 그림 재사용)</em></p>

| 습득 시점 | 처리 방식 |
| :--- | :--- |
| `found_at`이 `last_seen_at` 이전 | 시간적으로 모순된 후보로 판단하여 제외 |
| `last_seen_at`부터 `noticed_missing_at`까지 | 시간 차이 0, 최대 점수 1.0 |
| `noticed_missing_at` 이후 | 경과 시간에 따라 지수 감쇠 적용 |

시간 필터를 통과한 후보의 점수는 다음과 같이 계산한다. 시간 차이의 단위는 시간(hour)이다.

$$
\Delta t = \max(0, t_{found}-t_{noticed})
$$

$$
S_{time}=2^{-\Delta t/48}
$$

시간 반감기는 HPO를 통해 선정한 **48시간**을 사용한다. 예를 들어 분실 가능 시간이 13:00~15:00이라면, 12:00에 습득된 후보는 제외하고 14:00에 습득된 후보는 1.0을 부여한다. 분실 인지 후 48시간이 지나 발견된 후보에는 0.5를 부여한다.

이 로직은 사용자의 입력 시간이 정확하다는 가정에 기반하며, 입력 오류가 발생하면 실제 정답이 제외될 수 있다.

### 2-5. 거리 점수

경북대학교 캠퍼스 지도는 1252 × 1298 크기의 SVG 좌표계를 사용한다. 분실·습득 위치의 x, y 좌표 사이의 **유클리드 거리**를 계산한다.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/gdgoc-team-01/ai/images/hpo/distance-logic.png" alt="SVG 좌표 기반 거리 계산" width="85%">
</p>
<p align="center"><em>Figure 4. 두 SVG 좌표 사이의 유클리드 거리 계산 (HPO 실험 그림 재사용)</em></p>

$$
d=\sqrt{(x_{lost}-x_{found})^2+(y_{lost}-y_{found})^2}
$$

$$
S_{dist}=2^{-d/200}
$$

거리 반감기는 **200 SVG 좌표 단위**로 설정한다. 동일한 위치에서는 1.0, 거리 200에서는 0.5, 거리 400에서는 0.25의 점수를 부여한다. 실제 미터 단위로 보정한 거리나 보행 경로 길이가 아니라 지도 좌표상 직선거리이다.

시간과 거리 모두 차이가 클수록 점수가 연속적으로 감소하며, 거리 또는 분실 인지 이후 경과 시간만으로 후보를 완전히 제외하지 않는다.

### 2-6. 임베딩 유사도 및 최종 가중합

L2 정규화된 이미지·텍스트 임베딩 간 코사인 유사도를 계산하고, 시간·거리 점수와 동일한 이론적 범위인 0~1로 변환한다. pgvector의 코사인 거리 연산자 `<=>`를 사용하므로 구현에서는 `1 - cosine_distance / 2`와 동일하다.

$$
S_{sim}=\frac{\cos(\theta)+1}{2}
$$

| 점수 | 가중치 | 계산 기준 |
| :--- | ---: | :--- |
| Embedding Similarity | **0.94** | 스케일링한 코사인 유사도 |
| Time Score | **0.03** | 시간 반감기 48시간 |
| Distance Score | **0.03** | 거리 반감기 200 SVG |

$$
S_{final}=0.94S_{sim}+0.03S_{time}+0.03S_{dist}
$$

> **전체 후보 대상 랭킹:** 임베딩 유사도로 Top-20을 먼저 선정한 뒤 재정렬하는 것이 아니라, 필터링을 통과한 전체 유효 후보에 가중합을 적용한 후 Top-20을 선정한다. 따라서 임베딩 유사도가 비슷한 물품 중 시간·위치 맥락이 더 일치하는 후보를 상위에 배치할 수 있다.

가중치는 순위 결정에 대한 영향력의 비율 그 자체를 의미하지 않는다. 각 점수의 실제 분포와 변동 폭에 따라 작은 시간·거리 가중치도 후보 간 순위를 바꿀 수 있다.

### 2-7. Top-20 반환 및 추천 게시글 표시

PostgreSQL에서 최종 점수 내림차순으로 정렬하며, 점수가 동일한 경우 게시글 ID 오름차순으로 정렬한다. AI 서버는 최대 20개의 게시글 ID와 점수만 반환하며, Backend는 해당 ID의 게시글 정보를 조회하여 사용자에게 표시하는 구조이다.

**응답 예시 (설명용 가상 값)**

```json
{
  "matches": [
    { "post_id": 103, "score": 0.6284 },
    { "post_id": 85, "score": 0.5913 }
  ]
}
```

유효 후보가 없으면 `{"matches": []}`를 반환한다. 최종 점수는 상대적인 추천 순위를 결정하기 위한 값이며 동일 물품일 확률을 의미하지 않는다.

---

## 3. 📥 게시글 등록 및 데이터 재사용

추천 후보에서 관련 물품을 찾지 못하면 기존에 입력한 정보를 그대로 활용하여 게시글을 등록한다. 이 과정에서 AI 서버는 게시글에 대한 임베딩과 카테고리를 생성하며, 이미지가 포함된 경우 개인정보 보호를 위한 마스킹 정책을 적용한다.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/gdgoc-team-01/ai/images/ai-system/registration-flow.png" alt="게시글 등록 및 데이터 재사용" width="95%">
</p>
<p align="center"><em>Figure 5. LOST/FOUND 게시글 등록, 마스킹, 임베딩 생성 및 DB 저장 흐름 (연동 설계)</em></p>

### 3-1. 이미지 내 민감정보 탐지 및 마스킹

습득물 사진에 학생증, 신분증, 카드번호, 얼굴, QR 코드 등의 민감정보가 포함될 수 있으므로 공개용 이미지에 자동 마스킹을 적용한다.

| 항목 | 내용 |
| :--- | :--- |
| API | `POST /ai/mask` |
| 요청 | multipart/form-data, `image` |
| 응답 | 마스킹된 JPEG 이미지 (`image/jpeg`) |

| 탐지 대상 | 적용 기술 및 처리 방식 |
| :--- | :--- |
| QR 코드 | OpenCV QR 탐지 후 평균색으로 덮음 |
| 얼굴 | OpenCV YuNet 기반 얼굴 탐지 및 모자이크 |
| 민감 텍스트 | RapidOCR(PP-OCRv5 한국어) + 정규표현식·키워드 기반 주민번호, 전화번호, 학번, 이메일, 카드번호 등 탐지 |
| 카드·신분증 | 카드 형태 검출 및 투시 변환 후 OCR, 민감정보가 있는 카드 영역 마스킹 |
| 카드 영역 보완 | OCR 단서를 활용한 GrabCut 영역 추정, 카드사·브랜드 정보 일부 보존 |
| 이미지 메타데이터 | JPEG 재인코딩으로 원본 EXIF 제거 |

물품 식별에 필요한 외형과 브랜드 정보는 가능한 한 유지하면서 개인정보 노출을 줄이는 것을 목표로 한다. 자동 탐지가 모든 민감정보를 검출한다고 보장하지는 않는다.

**연동 시 주의:** `/ai/mask`는 별도의 API이며 `/ai/match/found`나 `/ai/embed/found` 내부에서 자동 호출되지 않는다. Gemini에는 입력 이미지가 전달되므로, 민감정보가 있는 사진은 최초 이미지 분석 전에 마스킹 정책을 적용해야 한다. 이미 마스킹한 사진이 있다면 등록 과정에서 다시 사용할 수 있으며, 공개용 이미지 저장 및 정확한 호출 시점은 Backend 연동 정책에 따른다.

### 3-2. 임베딩 및 카테고리 생성

| 구분 | LOST 등록 | FOUND 등록 |
| :--- | :--- | :--- |
| API | `POST /ai/embed/lost` | `POST /ai/embed/found` |
| 입력 | `item_name`, `description` (JSON) | `image` (multipart/form-data) |
| 임베딩 모델 | SigLIP2 Text Encoder | SigLIP2 Image Encoder |
| 카테고리 분류 | Gemini 텍스트 분류 | Gemini 이미지 분류 |
| 응답 | 768차원 `embedding`, `category` | 768차원 `embedding`, `category` |

등록 지원 API는 임베딩과 카테고리를 생성하여 Backend에 반환한다. **AI 서버가 직접 게시글을 저장하는 것이 아니라 Backend에서 게시글 정보와 함께 저장한다.**

현재 매칭 API의 응답에는 임베딩과 카테고리가 포함되지 않으므로 매칭 이후 등록 API를 별도로 호출하면 새 게시글의 임베딩 생성 및 카테고리 분류를 다시 수행한다.

### 3-3. DB 저장 구조 및 재사용

| 테이블 | 주요 저장 데이터 |
| :--- | :--- |
| `posts` | `id`, `post_type`, `item_name`, `description`, `category`, 시간 정보, `location_x`, `location_y`, `image_key`, `status` |
| `post_embeddings` | `id`, `post_id` (FK, UNIQUE), `embedding` (VECTOR(768)) |

두 테이블은 게시글 ID를 기준으로 1:1 관계를 갖는다. LOST 게시글에는 텍스트 임베딩을, FOUND 게시글에는 이미지 임베딩을 저장한다.

이후 새로운 매칭 요청이 들어오면 **새로운 입력만 SigLIP2 및 Gemini로 분석하고 기존 게시글의 임베딩과 카테고리는 DB에서 조회하여 재사용한다.** 기존 이미지와 텍스트 전체를 매번 모델에 입력할 필요가 없으며 PostgreSQL에서 후보 필터링 및 최종 랭킹을 수행한다.

저장된 카테고리는 신규 게시글 알림 기준으로도 활용할 수 있다. 동일 카테고리의 반대 유형 게시글이 새롭게 등록되었을 때 관련 사용자에게 알림을 제공하는 방식으로 연계한다. 실제 알림 대상 조회 및 발송은 Backend 기능으로, AI 매칭 API가 직접 발송하지 않는다.

---

### 📎 관련 문서

- [AI API 명세서 (Notion)](https://app.notion.com/p/AI-API-41c3df0b367f80b2a7d8e970e124a506?source=copy_link)
- [매칭 Baseline 선정 실험](매칭-Baseline-모델-선정)
- [임베딩·시간·위치 가중치 HPO 실험](임베딩·시간·위치-가중치-HPO-실험)
- [AI 서버 코드](https://github.com/gdgoc-team-01/ai)
- [API 구현](https://github.com/gdgoc-team-01/ai/blob/main/app/routes.py) · [매칭 SQL](https://github.com/gdgoc-team-01/ai/blob/main/app/repository.py) · [마스킹 구현](https://github.com/gdgoc-team-01/ai/blob/main/app/masking/pipeline.py)
