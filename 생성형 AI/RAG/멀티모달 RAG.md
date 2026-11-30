---
source:
  - "[[02 정리노트/week15/day64_11.10]]"
---

# 멀티모달 RAG

## 1. 개념

멀티모달 RAG(Multimodal Retrieval-Augmented Generation)는 텍스트뿐 아니라 이미지, 표, 차트 같은 여러 형태의 데이터를 검색하고, 검색된 원본을 LLM이나 VLM의 답변 근거로 사용하는 구조다.

> **핵심:** 데이터 유형에 맞는 검색 표현을 만들고, 검색용 표현을 답변에 사용할 원본 자료와 연결하는 것이 핵심이다.

---

## 2. 쉽게 이해하기

사진과 표가 많은 PDF에서 텍스트만 추출하면 시각 자료의 정보가 빠질 수 있다. 멀티모달 RAG는 페이지를 이미지로 렌더링하고 VLM으로 핵심 내용을 요약하거나, 이미지 자체를 임베딩하여 시각 자료도 검색 대상에 포함한다.

```text
PDF 페이지 이미지
  ↓ VLM 요약
검색용 요약 텍스트
  ↓ Embedding
Vector Store + doc_id
  ↓ 질문과 관련된 요약 검색
doc_id로 원본 페이지 이미지 복원
  ↓ VLM
원본 시각 자료에 근거한 답변
```

검색에는 자연어와 잘 비교되는 요약 텍스트를 사용하고, 답변에는 세부 정보가 보존된 원본 이미지를 사용하는 방식이다.

---

## 3. 사용 방법

```python
from pathlib import Path

import fitz

PDF_PATH = Path("./data/korea_travel_guide_book.pdf")
PAGE_IMAGE_DIR = Path("./pages/korea_travel_guide_book")
PAGE_IMAGE_DIR.mkdir(parents=True, exist_ok=True)

doc = fitz.open(PDF_PATH)
page_image_paths = []

for page_index, page in enumerate(doc):
    pix = page.get_pixmap(dpi=150)
    image_path = PAGE_IMAGE_DIR / f"page_{page_index:02d}.png"
    pix.save(image_path)
    page_image_paths.append(image_path)
```

- `page.get_pixmap(...)` → PDF 페이지를 VLM이 읽을 수 있는 이미지로 렌더링한다.
- `dpi` → 이미지 선명도와 처리 비용에 함께 영향을 준다.
- `page_image_paths` → 페이지별 원본 이미지 위치를 보존한다.

렌더링한 이미지는 VLM으로 요약하고, 표지나 목차처럼 실제 질문에 불필요한 페이지는 색인에서 제외한다.

---

## 4. 예제

```python
import chromadb

from rag_utils import embed_text

client = chromadb.PersistentClient(path="./chroma_db")
collection = client.get_or_create_collection(
    name="travel_guide_pages",
    metadata={"hnsw:space": "cosine"},
)

summary_embeddings = [embed_text(summary) for summary in detail_summaries]

collection.add(
    ids=detail_doc_ids,
    embeddings=summary_embeddings,
    documents=detail_summaries,
    metadatas=[
        {
            "page": page_image_paths.index(image_path),
            "image_path": str(image_path),
        }
        for image_path in detail_image_paths
    ],
)

query = "휠체어를 타고 이용할 수 있는 관광지를 알려줘"
results = collection.query(
    query_embeddings=[embed_text(query)],
    n_results=3,
)

for doc_id, summary, distance in zip(
    results["ids"][0],
    results["documents"][0],
    results["distances"][0],
):
    print(f"[{doc_id}] 거리={distance:.4f}")
    print(summary)
```

실행 결과 일부:

```text
[page_05] 거리=0.6346
[page_13] 거리=0.6829
[page_12] 거리=0.6910
```

`doc_id`는 검색용 요약과 원본 페이지를 연결한다. 검색된 `doc_id`로 원본 이미지 경로를 찾은 뒤 VLM에 전달하면, 요약으로 검색하면서도 답변은 원본 시각 자료를 근거로 생성할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 이미지 직접 임베딩 | 요약만 임베딩 | 요약 임베딩 + 원본 복원 |
| --- | --- | --- | --- |
| 검색 표현 | 이미지 특징 벡터 | VLM이 만든 요약 벡터 | VLM이 만든 요약 벡터 |
| 답변 근거 | 검색된 이미지 | 요약 텍스트 | 검색된 원본 이미지 |
| 강점 | 시각적 유사성 검색 | 자연어 의미 검색 | 의미 검색과 원본 근거를 함께 활용 |
| 한계 | 세부 의미 조건 검색이 어려울 수 있음 | 요약에서 빠진 정보는 복원 불가 | ID와 원본 저장 구조가 필요 |

표나 차트처럼 의미 해석이 중요하면 요약 임베딩이 유리하고, 외형이나 장면 유사성이 중요하면 이미지 직접 임베딩이 유리하다. 두 방식의 검색 점수를 함께 사용하는 [[하이브리드 검색]]도 가능하다.

---

## 🟦 핵심 정리

### 💡 주요 개념

멀티모달 RAG는 텍스트와 시각 자료를 각 특성에 맞게 처리한다. Multi-Vector Retriever 패턴에서는 Vector Store에 검색용 요약 임베딩을 저장하고, Document Store에 답변용 원본을 보관한 뒤 같은 ID로 연결한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `page.get_pixmap(...)` | PDF 페이지를 이미지로 렌더링 |
| `embed_text(summary)` | 페이지 요약을 검색 벡터로 변환 |
| `collection.add(...)` | 요약 벡터와 ID·Metadata 저장 |
| `collection.query(...)` | 질문과 가까운 페이지 요약 검색 |

### ⭐ 한 줄 정리

> **멀티모달 RAG는 검색하기 쉬운 표현과 정보가 풍부한 원본을 연결하여 여러 데이터 형태를 답변 근거로 활용한다.**

### 🔖 복습할 내용

- [ ] 텍스트 RAG에서 시각 정보가 빠질 수 있는 이유 설명하기
- [ ] 검색용 요약과 답변용 원본을 분리하는 이유 설명하기
- [ ] 이미지 직접 임베딩과 요약 임베딩의 적합한 사용 상황 비교하기

