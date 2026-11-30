---
source:
  - "[[02 정리노트/week12/day48_10.19]]"
---

# RAG 문서 분할

## 1. 개념

RAG 문서 분할은 긴 문서를 검색 가능한 작은 단위인 Chunk로 나누는 과정이다. 관련 내용을 하나의 검색 단위로 묶고 서로 다른 주제가 지나치게 섞이지 않도록 경계를 정한다.

> **핵심:** 같은 글자 수로 자르는 것보다 문서 구조와 의미가 유지되도록 나누는 것이 중요하다.

---

## 2. 쉽게 이해하기

책 전체를 한 장의 색인으로 만드는 대신 제목과 절을 기준으로 작은 카드로 나누면 질문과 관련된 내용을 더 정확히 찾을 수 있다.

```text
긴 문서
  ↓ 제목·문단·문장 경계 확인
의미 단위 Chunk
  ↓ 너무 긴 부분 추가 분할
검색 결과로 품질 확인
```

---

## 3. 사용 방법

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

splitter = RecursiveCharacterTextSplitter(
    chunk_size=200,
    chunk_overlap=20,
    length_function=len,
)

chunks = splitter.split_documents(documents)
```

- `chunk_size` → 청크의 목표 또는 최대 크기 기준이다.
- `chunk_overlap` → 인접 청크 사이에 겹치는 내용의 크기다.
- `length_function` → 문자 수나 토큰 수 등 길이 계산 방식이다.

---

## 4. 예제

```python
splitter = RecursiveCharacterTextSplitter(
    chunk_size=200,
    chunk_overlap=20,
    separators=[
        "\n\n",
        "\n",
        r"(?<=[.?!])\s+",
        r"(?<=[다요죠음함임니다])[\.\?!]?\s+",
        " ",
        "",
    ],
    is_separator_regex=True,
)

chunks = splitter.split_documents(documents)
```

문단부터 글자까지 구분자를 순서대로 시도하여 가능한 한 큰 의미 경계를 먼저 보존한다. 실습의 200자와 20자 오버랩은 예시이므로 실제 문서와 질문으로 조정한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 청크가 너무 작음 | 청크가 너무 큼 |
| --- | --- | --- |
| 문맥 | 필요한 설명이 흩어짐 | 서로 다른 주제가 섞임 |
| 검색 | 근거가 여러 결과로 분산 | 관련 없는 내용도 함께 검색 |
| 모델 입력 | 여러 청크 조합 필요 | 불필요한 토큰 증가 |

`CharacterTextSplitter`는 지정한 구분자를 중심으로 분할하므로 `chunk_size`보다 큰 덩어리가 남을 수 있다. `RecursiveCharacterTextSplitter`는 여러 경계를 순차적으로 시도한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

오버랩은 분할 경계의 문맥 손실을 줄이지만 중복 저장과 검색 결과 중복을 늘릴 수 있다. 제목·페이지·절 정보는 메타데이터로 유지하면 검색 결과의 출처를 확인하기 쉽다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `CharacterTextSplitter(...)` | 지정 구분자 중심으로 분할 |
| `RecursiveCharacterTextSplitter(...)` | 여러 경계를 재귀적으로 시도 |
| `split_documents(...)` | Document 목록을 Chunk로 분할 |
| `chunk_size` | 청크 크기 기준 |
| `chunk_overlap` | 인접 청크 중복 범위 |

### ⭐ 한 줄 정리

> **RAG 문서 분할은 검색할 정보의 의미와 구조가 유지되도록 문서를 적절한 Chunk로 나누는 과정이다.**

### 🔖 복습할 내용

- [ ] Chunk Size와 Overlap의 영향 설명하기
- [ ] 문서 구조에 맞는 구분자 선택하기
- [ ] 실제 질문으로 분할 품질 확인하기

