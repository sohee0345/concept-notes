---
source:
  - "[[02 정리노트/week11/day46_10.15]]"
---

# LangChain Runnable

## 1. 개념

Runnable은 LangChain에서 입력을 받아 처리하고 결과를 반환하는 공통 실행 인터페이스다. 프롬프트, 모델, 출력 파서와 Python 함수를 같은 방식으로 연결하고 실행할 수 있게 한다.

> **핵심:** Runnable 체인을 구성할 때는 각 단계가 요구하는 입력 키와 자료형, 반환하는 출력 형태가 서로 맞아야 한다.

---

## 2. 쉽게 이해하기

각 Runnable은 정해진 입력을 받아 한 가지 작업을 수행하는 조립 공정과 같다. LCEL의 `|`는 앞 공정의 결과를 다음 공정으로 넘긴다.

```text
입력
  ↓ RunnableLambda: 전처리
가공된 입력
  ↓ 모델
응답
  ↓ 출력 파서
최종 문자열
```

---

## 3. 사용 방법

```python
from langchain_core.runnables import (
    RunnableLambda,
    RunnablePassthrough,
)

preprocess = RunnableLambda(preprocess_function)
chain = preprocess | model | parser
```

- `RunnablePassthrough` → 입력을 그대로 전달한다.
- `RunnablePassthrough.assign()` → 원본 입력에 새로운 키와 결과를 추가한다.
- `RunnableLambda` → 일반 Python 함수를 Runnable로 감싼다.

---

## 4. 예제

```python
from langchain_core.runnables import RunnablePassthrough

complex_chain = (
    RunnablePassthrough.assign(keywords=keywords_chain)
    | detail_chain
)

result = complex_chain.invoke({"topic": "인공지능"})
```

`topic`은 그대로 유지되고 `keywords_chain`이 만든 결과가 `keywords` 키에 추가된다. 이어지는 `detail_chain`은 두 값을 함께 사용한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | RunnablePassthrough | RunnableLambda |
| --- | --- | --- |
| 핵심 역할 | 입력 유지·필드 추가 | Python 함수 연결 |
| 대표 사용 | 원본과 중간 결과 결합 | 전처리·후처리 |
| 주의점 | 추가할 키 구조 확인 | 함수 입출력 자료형 확인 |

---

## 🟦 핵심 정리

### 💡 주요 개념

Runnable은 `invoke`, `batch`, `stream`이라는 공통 실행 방식을 제공한다. 배치는 하나의 Runnable에 여러 입력을 전달하고, 병렬 체인은 하나의 입력을 여러 처리 경로에 전달한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `RunnableLambda(func)` | Python 함수를 Runnable로 변환 |
| `RunnablePassthrough.assign(...)` | 원본 입력에 중간 결과 추가 |
| `chain.invoke(input)` | 입력 하나 처리 |
| `chain.batch(inputs)` | 여러 입력 처리 |
| `chain.stream(input)` | 결과를 조각 단위로 전달 |

### ⭐ 한 줄 정리

> **Runnable은 LangChain 구성 요소를 공통 방식으로 연결하고 실행하게 하는 기본 단위다.**

### 🔖 복습할 내용

- [ ] Runnable 단계 사이의 자료형 확인하기
- [ ] Passthrough와 Lambda 비교하기
- [ ] invoke·batch·stream의 용도 구분하기

