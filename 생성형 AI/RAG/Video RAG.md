---
source:
  - "[[02 정리노트/week15/day64_11.10]]"
---

# Video RAG

## 1. 개념

Video RAG는 긴 영상을 클립 단위로 나누고, 각 클립의 요약을 임베딩하여 질문과 관련된 구간을 검색한 뒤 해당 구간의 원본 프레임으로 답변을 생성하는 구조다.

> **핵심:** 전체 영상을 한 번에 분석하지 않고, 클립 요약으로 관련 구간을 먼저 찾은 뒤 필요한 원본 프레임만 자세히 분석한다.

---

## 2. 쉽게 이해하기

긴 영상에서 특정 장면을 찾기 위해 처음부터 끝까지 매번 확인하는 대신, 각 구간에 짧은 설명과 시간표를 붙여 둔다고 생각할 수 있다. 질문이 들어오면 설명에서 관련 구간을 찾고, 그 구간의 실제 프레임을 다시 확인한다.

```text
긴 영상
  ↓ 클립 분할
클립별 대표 프레임
  ↓ VLM 요약
클립 요약 텍스트
  ↓ Embedding
Vector Store + clip_id
  ↓ 질문 검색
관련 clip_id
  ↓ 원본 프레임 복원
VLM 답변
```

PDF 멀티모달 RAG가 페이지 요약과 원본 페이지를 연결하듯, Video RAG는 클립 요약과 원본 프레임을 연결한다.

---

## 3. 사용 방법

```python
CLIP_LEN_SEC = 180

clips = []
clip_id = 0
start = 0.0

while start < info["duration_sec"]:
    end = min(start + CLIP_LEN_SEC, info["duration_sec"])
    clips.append({
        "clip_id": clip_id,
        "start": start,
        "end": end,
    })
    start = end
    clip_id += 1
```

- `CLIP_LEN_SEC` → 한 검색 단위가 담당하는 시간 길이다.
- `clip_id` → 검색용 요약과 원본 프레임을 연결하는 식별자다.
- `start`, `end` → 검색 결과를 실제 영상 시간으로 표시하는 Metadata다.

클립이 너무 길면 여러 사건이 한 요약에 섞이고, 너무 짧으면 클립 수와 처리 비용이 증가한다. 실습의 `180`초는 예제 설정이며 영상과 질문의 특성에 맞게 평가해야 한다.

---

## 4. 예제

```python
import chromadb

import video_utils as vu

client = chromadb.Client()
collection = client.create_collection("video_clips")
documents = {}

for clip in clips:
    frames = vu.extract_frames_range(
        VIDEO,
        clip["start"],
        clip["end"],
        n_frames=3,
    )
    documents[clip["clip_id"]] = frames

    summary = vu.ask_video(
        frames,
        "이 구간의 핵심 장면과 사건을 한 문장으로 요약해줘.",
    ).strip()

    collection.add(
        ids=[str(clip["clip_id"])],
        embeddings=[vu.embed_text(summary)],
        documents=[summary],
        metadatas=[{
            "start": clip["start"],
            "end": clip["end"],
        }],
    )

question = "농촌이나 목장 장면에 동물이 나오나요?"
result = collection.query(
    query_embeddings=[vu.embed_text(question)],
    n_results=1,
)

clip_id = int(result["ids"][0][0])
metadata = result["metadatas"][0][0]
matched_frames = documents[clip_id]

print(f"검색된 구간: {metadata['start']:.0f}s ~ {metadata['end']:.0f}s")
```

실행 결과:

```text
검색된 구간: 180s ~ 360s
```

검색 단계는 요약 텍스트를 사용하지만, 최종 답변은 `documents[clip_id]`에 보관한 원본 프레임을 다시 VLM에 전달하여 생성한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 영상 전체 분석 | Video RAG |
| --- | --- | --- |
| 처리 범위 | 전체 영상의 많은 프레임 | 관련 클립의 대표 프레임 |
| 검색 | 별도 검색 없이 바로 분석 | 클립 요약 임베딩 검색 |
| 긴 영상 | Context와 비용 부담이 큼 | 필요한 구간만 분석 가능 |
| 주요 설계 | 프레임 수와 입력 한도 | 클립 길이, 요약 품질, 원본 연결 |

Video RAG의 검색 품질은 클립 요약에 크게 의존한다. 요약이 너무 짧으면 사건과 객체가 빠지고, 너무 길면 중복 정보가 늘어 검색 표현이 흐려질 수 있다.

---

## 🟦 핵심 정리

### 💡 주요 개념

Video RAG는 긴 영상을 검색 가능한 클립 요약으로 바꾸고, `clip_id`를 이용해 검색된 요약에서 원본 프레임으로 돌아간다. 검색과 답변 생성의 역할을 분리하면 긴 영상도 필요한 구간만 분석할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `extract_frames_range(...)` | 특정 시간 구간의 대표 프레임 추출 |
| `ask_video(...)` | 클립 프레임을 텍스트로 요약하거나 답변 생성 |
| `embed_text(summary)` | 클립 요약을 검색 벡터로 변환 |
| `collection.query(...)` | 질문과 관련된 클립 요약 검색 |
| `documents[clip_id]` | 검색된 클립의 원본 프레임 복원 |

### ⭐ 한 줄 정리

> **Video RAG는 클립 요약으로 긴 영상의 관련 구간을 검색하고, 그 구간의 원본 프레임을 근거로 답한다.**

### 🔖 복습할 내용

- [ ] 클립 길이가 검색 정밀도와 비용에 미치는 영향 설명하기
- [ ] Vector Store와 Document Store의 역할 구분하기
- [ ] 클립 요약 품질과 최종 답변 품질의 관계 설명하기
