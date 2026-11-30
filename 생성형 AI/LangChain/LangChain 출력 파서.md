---
source:
  - "[[02 정리노트/week11/day45_10.14]]"
---

# LangChain 출력 파서

## 1. 개념

출력 파서는 모델의 응답을 문자열, 리스트, JSON 또는 스키마 객체처럼 애플리케이션에서 사용하기 쉬운 자료형으로 변환하는 구성 요소다.

> **핵심:** 안정적인 구조화 결과를 얻으려면 파서와 함께 출력 형식 지시문을 프롬프트에 포함해야 한다.

---

## 2. 쉽게 이해하기

모델의 자유로운 문장을 프로그램이 다룰 수 있는 정해진 서식으로 정리하는 변환기와 같다.

```text
모델의 텍스트 응답
  ↓ 출력 파서
문자열·리스트·딕셔너리·Pydantic 객체
```

---

## 3. 사용 방법

```python
from langchain_core.output_parsers import JsonOutputParser

parser = JsonOutputParser()
format_instructions = parser.get_format_instructions()
```

- `StrOutputParser` → 채팅 메시지에서 문자열 내용을 얻는다.
- `CommaSeparatedListOutputParser` → 쉼표로 구분된 응답을 리스트로 변환한다.
- `JsonOutputParser` → JSON 응답을 파싱한다.
- `PydanticOutputParser` → 정의한 필드와 자료형에 맞춰 검증한다.

---

## 4. 예제

```python
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import JsonOutputParser

parser = JsonOutputParser()
prompt = PromptTemplate(
    template="{destination} 여행 정보를 작성하세요.\n{format_instructions}",
    input_variables=["destination"],
    partial_variables={
        "format_instructions": parser.get_format_instructions()
    },
)

chain = prompt | model | parser
result = chain.invoke({"destination": "부산"})
```

`partial_variables`는 매번 바뀌지 않는 형식 지시문을 템플릿에 미리 넣는다. 반환 구조가 올바르더라도 값의 사실성은 별도로 확인해야 한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 형식 검증 | 내용 검증 |
| --- | --- | --- |
| 확인 대상 | 필드, JSON 문법, 자료형 | 사실성, 적절성, 완전성 |
| 도구 예시 | JsonOutputParser, PydanticOutputParser | 규칙, 데이터 조회, 별도 검토 흐름 |
| 한계 | 구조가 맞아도 내용은 틀릴 수 있음 | 구조 오류를 자동으로 해결하지 않음 |

---

## 🟦 핵심 정리

### 💡 주요 개념

스키마는 필요한 필드와 자료형을 정의하며, 출력 형식 지시문은 모델이 그 구조로 답하도록 안내한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `get_format_instructions()` | 모델에 줄 출력 형식 지시 생성 |
| `partial_variables` | 고정 값을 템플릿에 미리 삽입 |
| `prompt | model | parser` | 생성과 파싱을 하나의 체인으로 연결 |

### ⭐ 한 줄 정리

> **출력 파서는 모델 응답의 구조를 다루기 쉽게 만들지만 내용의 사실성까지 보장하지 않는다.**

### 🔖 복습할 내용

- [ ] 파서별 결과 자료형 비교하기
- [ ] 형식 지시문이 필요한 이유 설명하기
- [ ] 형식 검증과 내용 검증 구분하기

