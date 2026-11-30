---
source:
  - "[[02 정리노트/week12/day52_10.23]]"
---

# Ragas

## 1. 개념

Ragas는 RAG 시스템의 평가 데이터 생성과 품질 지표 계산을 지원하는 도구다. 원본 문서에서 평가 질문과 기준 자료를 만들고, 실제 RAG가 생성한 답변과 검색 문서를 이용해 검색·생성 품질을 평가할 수 있다.

> **핵심:** Ragas는 평가 과정을 반복 가능하게 만들지만, 생성 데이터와 평가 모델의 판단까지 자동으로 정답이 되는 것은 아니다.

---

## 2. 쉽게 이해하기

Ragas는 RAG 시스템을 위한 시험 문제 제작기와 채점 도구를 함께 제공한다고 생각할 수 있다.

```text
원본 문서
  ↓ 시험 문제 제작
평가 질문 + 기준 답변 + 기준 근거
  ↓ 실제 RAG 실행
생성 답변 + 검색 문서
  ↓ 채점
검색 지표 + 생성 지표
```

같은 평가 데이터로 여러 RAG 설정을 반복 측정하면 청크 크기, Retriever, 프롬프트와 모델을 바꾼 효과를 비교할 수 있다.

---

## 3. 사용 방법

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

- `dataset` → 평가 질문, 기준 자료와 실제 RAG 결과가 들어 있는 Dataset
- `metrics` → 계산할 평가 지표 목록
- `llm` → 답변과 근거를 검토하는 평가 모델
- `result.to_pandas()` → 평균뿐 아니라 질문별 결과를 분석할 DataFrame 변환

---

## 4. 예제

실습에서는 Pandas DataFrame을 Dataset으로 변환하고 Answer Relevancy를 계산했다.

```python
from datasets import Dataset
from ragas import evaluate
from ragas.metrics import answer_relevancy

test_dataset = Dataset.from_pandas(df)

result = evaluate(
    dataset=test_dataset,
    metrics=[answer_relevancy],
    llm=judge_llm,
)

print(result)
```

실행 결과:

```text
{'answer_relevancy': 0.7453}
```

이 결과는 실습의 15개 질문, 실제 RAG 출력과 평가 모델을 기준으로 계산된 평균이다. 정답률 74.53%를 뜻하지 않으므로 질문별 결과를 함께 확인한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Ragas 평가 | Self-RAG 실행 중 평가 |
| --- | --- | --- |
| 대상 | 여러 평가 질문의 검색·답변 결과 | 현재 요청의 검색 문서와 답변 |
| 시점 | 개발, 실험과 품질 점검 | 사용자 요청 처리 중 |
| 목적 | 전체 품질 측정과 설정 비교 | 현재 응답의 처리 방식 조정 |
| 결과 활용 | 실패 사례 분석과 회귀 평가 | 문서 선택, 재검색과 응답 정책 |

---

## 🟦 핵심 정리

### 💡 주요 개념

Ragas 평가는 평가 데이터와 평가 모델에 의존한다. 자동 생성한 질문·기준 답변을 검토하고, 평가 모델의 결과도 일부 사람 평가와 비교해야 한다. 설정을 비교할 때는 질문과 기준 자료를 동일하게 유지해야 변화의 원인을 해석할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `TestsetGenerator(...)` | 문서 기반 합성 평가 데이터 생성기 |
| `Dataset.from_pandas(df)` | 평가 DataFrame을 Dataset으로 변환 |
| `evaluate(...)` | 지정한 지표로 평가 실행 |
| `result.to_pandas()` | 질문별 평가 결과 확인 |

### ⭐ 한 줄 정리

> **Ragas는 RAG 평가 데이터 생성과 지표 계산을 자동화하여 검색과 생성 품질을 반복 비교하게 해 주는 도구다.**

### 🔖 복습할 내용

- [ ] Ragas의 데이터 생성과 지표 계산 역할 구분하기
- [ ] 평가 Dataset에 필요한 필드 확인하기
- [ ] 평균 점수를 정답률로 해석하면 안 되는 이유 설명하기

