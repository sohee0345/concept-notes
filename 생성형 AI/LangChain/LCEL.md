---
source:
  - "[[02 정리노트/week11/day45_10.14]]"
---

# LCEL

## 1. 개념

LCEL(LangChain Expression Language)은 프롬프트, 모델, 출력 파서 등의 실행 가능한 구성 요소를 연결해 처리 흐름을 표현하는 방식이다.

> **핵심:** `|`로 연결하면 앞 단계의 출력이 다음 단계의 입력으로 전달된다.

---

## 2. 쉽게 이해하기

재료가 공정의 각 단계를 차례로 통과하는 조립 라인처럼 이해할 수 있다.

```text
입력값
  ↓
프롬프트
  ↓
모델
  ↓
출력 파서
```

---

## 3. 사용 방법

```python
chain = prompt | model | parser
result = chain.invoke({"topic": "인공지능"})
```

- `|` → 실행 가능한 구성 요소를 순서대로 연결한다.
- `invoke()` → 하나의 입력으로 체인을 실행한다.
- 단계 사이의 출력과 입력 자료형이 호환되어야 한다.

---

## 4. 예제

```python
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

prompt = PromptTemplate.from_template(
    "{topic}을 초보자에게 한 문단으로 설명해줘."
)
parser = StrOutputParser()

chain = prompt | model | parser
answer = chain.invoke({"topic": "LCEL"})
print(answer)
```

프롬프트가 완성된 입력을 만들고, 모델이 응답을 생성하며, 파서가 최종 문자열을 반환한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 구성 요소 | 체인 |
| --- | --- | --- |
| 의미 | 한 단계의 작업 | 여러 단계를 연결한 실행 흐름 |
| 예시 | 프롬프트, 모델, 파서 | `prompt \| model \| parser` |
| 실행 | 개별 호출 가능 | 전체 흐름을 한 번에 호출 |

---

## 🟦 핵심 정리

### 💡 주요 개념

LCEL은 구성 요소를 분리한 채 조합하므로 프롬프트, 모델이나 파서를 교체하고 재사용하기 쉽다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `prompt \| model` | 프롬프트 출력을 모델 입력으로 연결 |
| `model \| parser` | 모델 출력을 파서 입력으로 연결 |
| `chain.invoke(...)` | 완성된 체인 실행 |

### ⭐ 한 줄 정리

> **LCEL은 각 처리 단계의 출력과 입력을 연결해 LLM 애플리케이션의 실행 흐름을 만든다.**

### 🔖 복습할 내용

- [ ] LCEL의 기본 실행 순서 설명하기
- [ ] 단계 간 자료형 호환 확인하기
- [ ] 체인의 구성 요소를 교체해 보기

