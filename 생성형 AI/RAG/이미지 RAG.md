---
source:
  - "[[02 정리노트/week15/day63_11.09]]"
---

# 이미지 RAG

## 1. 개념

이미지 RAG는 사용자 이미지와 시각적으로 관련된 이미지를 검색하고, 검색 결과를 VLM에 제공하여 설명이나 추천 이유를 생성하는 방식이다. 검색 단계와 생성 단계를 결합하지만 각 단계의 역할은 분리되어 있다.

> **핵심:** 이미지 검색은 임베딩 모델과 벡터 DB가 수행하고, VLM은 검색된 이미지를 해석하여 응답을 만든다.

---

## 2. 쉽게 이해하기

사용자가 옷 사진을 보여 주면 먼저 비슷한 옷 사진을 보관함에서 찾고, 그다음 이미지 이해 모델이 후보를 비교하여 왜 추천하는지 설명하는 과정과 같다.

```text
사용자 이미지
  ↓ 이미지 임베딩
유사 이미지 검색
  ↓
추천 후보 + Metadata
  ↓ VLM
추천 이유와 설명
```

검색 후보가 적절하지 않으면 VLM도 좋은 추천을 만들기 어렵다. 반대로 후보가 적절하더라도 VLM이 이미지에 없는 특징을 추측할 수 있으므로 두 단계를 각각 검증해야 한다.

---

## 3. 사용 방법

```python
import base64
from pathlib import Path

import chromadb
from langchain_ollama import OllamaEmbeddings

client = chromadb.PersistentClient(path="./imagedb_ollama")
collection = client.get_collection("clothing")

embedding_model = OllamaEmbeddings(
    model="embeddinggemma-2:440m"
)

def embed_image(image_path: Path) -> list[float]:
    image_base64 = base64.b64encode(
        image_path.read_bytes()
    ).decode("ascii")

    response = embedding_model._client._request_raw(
        "POST",
        "/api/embed",
        json={
            "model": embedding_model.model,
            "input": {"image": image_base64},
        },
    )
    return response.json()["embeddings"][0]

def search_images(user: dict) -> list[dict]:
    query_embedding = embed_image(Path(user["user_img"]))
    search_results = collection.query(
        query_embeddings=query_embedding,
        n_results=3,
    )

    candidates = []
    for index, distance in enumerate(search_results["distances"][0]):
        if distance == 0.0:
            continue
        candidates.append(search_results["metadatas"][0][index])

    return candidates
```

- `embed_image(...)` → 사용자 이미지를 저장 이미지와 같은 벡터 공간으로 변환한다.
- `collection.query(...)` → 가까운 이미지 벡터와 Metadata를 검색한다.
- `n_results` → 가져올 상위 후보 수를 정한다.
- `distance == 0.0` → 실습에서는 동일한 이미지를 추천 후보에서 제외하는 기준으로 사용했다.

실제 서비스에서는 Distance의 정확한 `0.0` 비교뿐 아니라 이미지 ID나 원본 경로도 확인하고, 너무 먼 후보를 제외할 Threshold를 평가 데이터로 정한다.

---

## 4. 예제

```python
import ollama

def answer_with_vlm(question: str, user_image: str, candidates: list[dict]):
    image_paths = [user_image] + [item["source"] for item in candidates]
    candidate_text = "\n".join(
        f'- {item["source"]}: {item["gender"]} / {item["clothing_kind"]}'
        for item in candidates
    )

    response = ollama.chat(
        model="qwen3-vl:4b-instruct",
        messages=[
            {
                "role": "system",
                "content": (
                    "사용자 이미지와 추천 이미지를 비교하고, "
                    "확인되는 시각적 특징과 메타정보를 근거로 추천 이유를 설명하세요."
                ),
            },
            {
                "role": "user",
                "content": f"질문: {question}\n\n[추천 후보]\n{candidate_text}",
                "images": image_paths,
            },
        ],
    )
    return response["message"]["content"]

user = {
    "user_question": "나에게 어울리는 옷을 추천해줘.",
    "user_img": "data/clothing/man/pants/10.png",
}

candidates = search_images(user)
answer = answer_with_vlm(
    question=user["user_question"],
    user_image=user["user_img"],
    candidates=candidates,
)
print(answer)
```

수업에서는 남성 바지 이미지를 Query로 사용했을 때 남성 바지와 여성 바지가 유사 후보로 검색되었다. VLM이 후보의 특징과 추천 이유를 생성했지만, 이미지에서 확실히 확인하기 어려운 색상·소재 표현도 포함되어 검색 결과와 생성 답변을 따로 검증해야 함을 확인했다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 텍스트 RAG | 이미지 RAG |
| --- | --- | --- |
| 사용자 입력 | 자연어 질문 | 이미지와 이미지 관련 질문 |
| 임베딩 대상 | 문서와 질문 | 저장 이미지와 Query Image |
| 검색 결과 | 문서 Chunk | 유사 이미지와 Metadata |
| 생성 모델 | 주로 LLM | 이미지 이해가 가능한 VLM |
| 주요 활용 | 문서 질의응답 | 이미지 추천과 시각 정보 설명 |

두 방식 모두 관련 자료를 먼저 검색한 뒤 생성 모델이 검색 결과를 참고한다. 차이는 임베딩 대상과 검색 결과의 형태에 있다.

---

## 🟦 핵심 정리

### 💡 주요 개념

이미지 RAG의 품질은 검색 후보의 적합성과 VLM 설명의 정확성에 함께 좌우된다. Metadata Filter, 동일 이미지 제거와 거리 Threshold는 추천 후보를 정제하는 데 사용한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `collection.query(...)` | 유사 이미지 검색 |
| `search_results["distances"]` | 후보와 Query 사이 거리 확인 |
| `search_results["metadatas"]` | 원본 경로와 분류 정보 조회 |
| `ollama.chat(..., images=...)` | 사용자 이미지와 후보를 VLM에 전달 |

### ⭐ 한 줄 정리

> **이미지 RAG는 벡터 검색으로 관련 이미지를 찾고 VLM으로 그 결과의 의미와 추천 이유를 생성한다.**

### 🔖 복습할 내용

- [ ] 이미지 RAG에서 검색 모델과 VLM의 역할 구분하기
- [ ] 동일 이미지와 부적절한 후보를 제거하는 이유 설명하기
- [ ] 검색 품질과 생성 답변 품질을 각각 검증하기
