---
source:
  - "[[02 정리노트/week11/day45_10.14]]"
---

# LangChain 체인 제어

## 1. 개념

LangChain 체인 제어는 여러 실행 흐름을 순차적으로 연결하거나, 독립적으로 실행하거나, 조건에 따라 선택하는 구성 방식이다. 대표적으로 순차 체인, `RunnableParallel`, `RunnableBranch`가 있다.

> **핵심:** 순차는 단계 연결, 병렬은 여러 결과 생성, 분기는 조건에 맞는 경로 선택에 사용한다.

---

## 2. 쉽게 이해하기

하나의 작업을 다음 작업으로 넘기거나, 여러 담당자에게 동시에 나누거나, 문의 종류에 맞는 담당자를 선택하는 흐름과 같다.

```text
순차: A → B → C
병렬: 입력 → A·B·C → 결과 모음
분기: 입력 → 조건 판단 → 선택된 경로
```

---

## 3. 사용 방법

```python
from langchain_core.runnables import RunnableParallel, RunnableBranch

parallel = RunnableParallel(
    pros=pros_chain,
    cons=cons_chain,
)

branch = RunnableBranch(
    (lambda x: "코딩" in x["question"], coding_chain),
    general_chain,
)
```

- `RunnableParallel` → 같은 입력으로 독립적인 여러 체인을 실행한다.
- `RunnableBranch` → 조건을 순서대로 검사해 일치하는 체인을 실행한다.
- 기본 체인 → 어느 분기 조건에도 맞지 않을 때 실행한다.

---

## 4. 예제

```python
parallel = RunnableParallel(
    advantages=advantages_chain,
    disadvantages=disadvantages_chain,
)

result = parallel.invoke({"topic": "로컬 LLM"})
print(result["advantages"])
print(result["disadvantages"])
```

반환값은 지정한 이름을 키로 사용하는 결과 모음이다. 작업이 서로 독립적일 때 병렬 구성이 자연스럽다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 순차 체인 | RunnableParallel | RunnableBranch |
| --- | --- | --- | --- |
| 실행 방식 | 앞 결과를 다음 단계로 전달 | 여러 경로 실행 | 조건에 맞는 한 경로 선택 |
| 적합한 상황 | 처리 단계가 의존함 | 작업들이 서로 독립적임 | 입력마다 처리 방식이 다름 |
| 주의점 | 단계 간 자료형 | 호출 제한과 자원 | 조건의 순서와 기본 경로 |

---

## 🟦 핵심 정리

### 💡 주요 개념

키워드 기반 분기는 단순하고 예측하기 쉽지만, 같은 의미를 다른 단어로 표현하면 원하는 경로를 놓칠 수 있다. 병렬 실행의 실제 속도도 제공자와 실행 환경에 따라 달라진다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `RunnableParallel(...)` | 여러 실행 결과를 이름별로 수집 |
| `RunnableBranch(...)` | 조건에 맞는 체인 선택 |
| `parallel.invoke(...)` | 병렬 체인 실행 |

### ⭐ 한 줄 정리

> **처리 단계의 의존성과 선택 조건을 기준으로 순차·병렬·분기 구조를 구분한다.**

### 🔖 복습할 내용

- [ ] 순차·병렬·분기 체인 비교하기
- [ ] 병렬 실행에 적합한 독립 작업 찾기
- [ ] 분기 조건의 누락 가능성 점검하기

