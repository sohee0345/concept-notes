---
source:
  - "[[02 정리노트/week11/day46_10.15]]"
---

# LangSmith

## 1. 개념

LangSmith는 LLM 애플리케이션의 실행 과정을 추적하고 데이터셋을 이용해 결과를 평가하는 도구다. 최종 답변뿐 아니라 프롬프트, 모델 호출, 분기와 도구 실행 같은 중간 단계를 관찰할 수 있다.

> **핵심:** 실행 추적은 어느 단계에서 문제가 생겼는지 찾고, 평가는 같은 데이터와 기준으로 변경 전후의 결과를 비교하는 데 사용한다.

---

## 2. 쉽게 이해하기

Trace를 하나의 배송 과정이라고 보면 Run은 포장, 이동, 분류처럼 그 안에서 수행된 개별 작업이다. Project는 관련 배송 기록을 모아 둔 공간이다.

```text
Project
  └─ Trace: 요청 전체
       ├─ Run: 프롬프트 생성
       ├─ Run: 모델 호출
       └─ Run: 결과 파싱
```

---

## 3. 사용 방법

```python
from langsmith import Client

client = Client()
dataset = client.create_dataset(
    dataset_name="qa_eval_dataset",
    description="간단한 Q&A 평가용 데이터셋",
)
```

- `Project` → 관련 실행 기록을 묶는 공간이다.
- `Trace` → 요청 하나의 전체 처리 기록이다.
- `Run` → Trace 안의 개별 실행 단계다.

---

## 4. 예제

```python
from langsmith import evaluate

result = evaluate(
    qa_chain,
    data="qa_eval_dataset",
    evaluators=[accuracy_evaluator, relevance_evaluator],
    experiment_prefix="qa_eval_run",
    max_concurrency=2,
)
```

평가 대상 함수는 데이터셋 입력을 받아 예측 결과를 반환해야 한다. 코드 기반 Evaluator나 LLM-as-a-Judge를 사용할 수 있지만, LLM 평가 결과도 평가 기준과 함께 검토해야 한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Observability | Evaluation |
| --- | --- | --- |
| 목적 | 실행 경로와 오류 관찰 | 결과 품질 측정·비교 |
| 대상 | Trace와 Run | 데이터셋의 예측 결과 |
| 질문 | 어떻게 실행되었는가 | 결과가 기준을 얼마나 만족하는가 |

---

## 🟦 핵심 정리

### 💡 주요 개념

추적 기록에서는 입력·출력, 선택한 분기와 도구, 실행 시간, 오류와 제공되는 토큰 사용량 정보를 확인할 수 있다. 일반 로깅과 콜백도 실행 관찰에 사용할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `Client()` | LangSmith 클라이언트 생성 |
| `create_dataset(...)` | 평가 데이터셋 생성 |
| `create_example(...)` | 입력·기준 출력 예제 등록 |
| `evaluate(...)` | 대상 함수와 Evaluator로 평가 실행 |
| `@traceable` | 함수 실행 추적 |

### ⭐ 한 줄 정리

> **LangSmith는 체인과 에이전트의 실행 과정을 관찰하고 데이터셋 기반으로 결과를 평가한다.**

### 🔖 복습할 내용

- [ ] Project·Trace·Run 관계 설명하기
- [ ] 관찰과 평가의 목적 구분하기
- [ ] LLM 평가자의 한계 확인하기

