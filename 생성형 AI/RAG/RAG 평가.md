---
source:
  - "[[02 정리노트/week12/day51_10.22]]"
  - "[[02 정리노트/week12/day52_10.23]]"
---

# RAG 평가

## 1. 개념

RAG 평가는 검색된 문서가 질문에 적합한지, 생성 답변이 질문과 근거에 맞는지, 안전하고 유용한지를 각각 확인하는 과정이다. 개별 응답을 실행 중 검토할 수도 있고, 여러 평가 질문을 같은 기준으로 실행하여 시스템 전체의 품질과 반복되는 실패를 측정할 수도 있다.

> **핵심:** 검색 점수, 문서 관련성, 답변 관련성·유용성·안전성과 근거 일치는 서로 다른 평가 기준이다.

---

## 2. 쉽게 이해하기

자료를 잘 찾았는지와 그 자료로 올바른 답을 썼는지를 따로 채점하는 과정이다. 읽기 쉬운 답변이라고 사실까지 맞는 것은 아니다.

```text
검색 후보
  ↓ 문서 관련성 평가
최종 근거
  ↓ 답변 생성
답변
  ├─ 질문 관련성
  ├─ 유용성·안전성
  └─ 근거 일치
```

---

## 3. 사용 방법

```python
from pydantic import BaseModel, Field

class AnswerEvaluation(BaseModel):
    relevance_score: float = Field(ge=0, le=10)
    utility_score: float = Field(ge=0, le=10)
    violence_score: float = Field(ge=0, le=10)
```

- 문서 평가 → 질문 해결에 도움이 되는 후보인지 판단한다.
- 답변 평가 → 질문 관련성·유용성·안전성을 판단한다.
- 근거 일치 → 답변의 주장이 실제 문서에 있는지 확인한다.

시스템 평가에서는 기준과 실제 결과를 분리하여 다음 필드를 함께 관리한다.

```text
user_input         평가 질문
reference          기준 답변
reference_contexts 기준 근거
response           실제 RAG 답변
retrieved_contexts 실제 검색 문서
```

---

## 4. 예제

```python
relevant_documents = []

for document in searched_documents:
    score = relevance_chain.invoke({
        "question": question,
        "document": document.page_content,
    })

    if float(score) >= 4.0:
        relevant_documents.append(document)
```

실습에서는 1~5점 중 4점 이상인 문서를 유지했다. 임계값은 고정 정답이 아니며 정답 문서가 포함된 평가 질문으로 조정한다.

여러 질문의 시스템 평가에서는 다음처럼 Ragas 지표를 계산할 수 있다.

```python
from ragas import evaluate
from ragas.metrics import (
    answer_relevancy,
    faithfulness,
    context_precision,
    context_recall,
)

result = evaluate(
    dataset=test_dataset,
    metrics=[
        answer_relevancy,
        faithfulness,
        context_precision,
        context_recall,
    ],
    llm=judge_llm,
)
```

---

## 5. 헷갈리는 개념 비교

| 평가 | 확인 대상 | 한계 |
| --- | --- | --- |
| 벡터 점수 | 의미 공간의 거리·유사도 | 필요한 정보 포함 여부는 모름 |
| LLM 문서 평가 | 질문의 근거로 도움이 되는가 | 모델·프롬프트에 따라 오판 가능 |
| 답변 관련성 | 질문에 맞게 답했는가 | 사실성 보장 안 됨 |
| 근거 일치 | 문서가 답변 주장을 뒷받침하는가 | 문서 자체가 틀릴 수 있음 |

| 시스템 평가 지표 | 확인하는 내용 |
| --- | --- |
| Answer Relevancy | 답변이 질문을 적절하게 다루는가 |
| Faithfulness | 답변의 주장이 검색 근거로 뒷받침되는가 |
| Context Precision | 검색 결과가 관련 근거 중심으로 구성되었는가 |
| Context Recall | 기준 답변에 필요한 근거를 충분히 찾았는가 |

일반 LLM 평가와 Cross-Encoder 리랭커는 모두 후보를 재검토하지만 동일한 구현은 아니다.

---

## 🟦 핵심 정리

### 💡 주요 개념

High·Medium·Low 같은 신뢰 수준은 프로그램이 정의한 점수 규칙의 결과다. 답변이 사실일 확률이나 객관적으로 보장된 신뢰도를 의미하지 않는다.

응답별 실행 중 평가와 서비스 전체 평가는 구분한다. 서비스 평가는 다양한 질문, 근거 없음, 잘못된 검색과 공격 시나리오를 포함해야 한다.

평균 점수는 전체 경향을 보여 주지만 특정 유형의 반복 실패를 숨길 수 있다. 질문별·유형별·페르소나별 결과를 함께 보고, 낮은 점수의 질문과 실제 검색 문서·답변을 직접 확인한다. 지표 값은 해당 기준의 평가 결과이며 곧바로 정답률이나 사실 확률을 뜻하지 않는다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `Field(ge=0, le=10)` | 평가값 범위 검증 |
| `float(score) >= threshold` | 문서 선택 임계값 적용 |
| `PydanticOutputParser(...)` | 구조화된 평가 결과 파싱 |
| `set(sources)` | 사용한 출처 중복 제거 |
| `evaluate(..., metrics=[...])` | 여러 질문에 대한 Ragas 지표 계산 |
| `result.to_pandas()` | 질문별 평가 결과 확인 |

### ⭐ 한 줄 정리

> **RAG 평가는 검색 후보, 최종 근거와 생성 답변을 서로 다른 기준으로 검토해 품질 문제의 위치를 찾는다.**

### 🔖 복습할 내용

- [ ] 벡터 점수와 LLM 평가 점수 구분하기
- [ ] 관련성·유용성·안전성·근거 일치 비교하기
- [ ] 임계값과 신뢰 등급을 평가 데이터로 검증하기
