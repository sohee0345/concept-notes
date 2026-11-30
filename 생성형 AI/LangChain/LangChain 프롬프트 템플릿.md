---
source:
  - "[[02 정리노트/week11/day45_10.14]]"
---

# LangChain 프롬프트 템플릿

## 1. 개념

프롬프트 템플릿은 고정된 지시문과 실행 시 채워지는 입력 변수를 결합해 모델에 전달할 입력을 만드는 틀이다. 반복되는 역할, 설명 수준과 출력 조건을 서비스가 일관되게 관리할 수 있다.

> **핵심:** 사용자는 핵심 값만 입력하고, 템플릿은 서비스 목적에 맞는 문맥과 조건을 덧붙인다.

---

## 2. 쉽게 이해하기

편지 양식에서 이름과 날짜만 바꾸는 것과 비슷하다. 문장의 기본 구조는 유지하고 `{topic}` 같은 자리만 실행할 때 채운다.

```text
고정 지시문 + 입력 변수
  ↓
완성된 프롬프트
  ↓
모델 호출
```

---

## 3. 사용 방법

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate.from_template(
    "초등학생에게 {topic}을(를) 쉽게 설명해줘."
)
```

- `PromptTemplate` → 문자열 형태의 프롬프트를 구성한다.
- `ChatPromptTemplate` → 역할이 구분된 메시지 형태로 구성한다.
- Few-shot 프롬프트 → 입력·출력 예시로 원하는 작업 패턴을 보여준다.

---

## 4. 예제

```python
from langchain_core.prompts import ChatPromptTemplate

prompt = ChatPromptTemplate.from_messages([
    ("system", "항상 한국어로 친절하게 답변하세요."),
    ("human", "{user_input}"),
])

messages = prompt.invoke({"user_input": "인공지능이란 무엇인가요?"})
```

`user_input`은 실행할 때 전달되며, 시스템 메시지는 모든 요청에 공통으로 적용할 지시를 담는다.

---

## 5. 헷갈리는 개념 비교

| 구분 | PromptTemplate | ChatPromptTemplate | Few-shot |
| --- | --- | --- | --- |
| 입력 표현 | 하나의 문자열 | 역할별 메시지 | 예시와 실제 입력 |
| 핵심 목적 | 문자열 프롬프트 구성 | 채팅 역할 구분 | 답변 패턴 제시 |
| 주의점 | 변수명 일치 | 대화 기억은 별도 관리 | 예시도 문맥 길이를 사용 |

---

## 🟦 핵심 정리

### 💡 주요 개념

입력 변수는 사용자 질문뿐 아니라 저장된 대상 수준이나 말투 설정과 결합해 개인화에 활용할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `PromptTemplate.from_template(...)` | 문자열 템플릿 생성 |
| `ChatPromptTemplate.from_messages(...)` | 역할별 메시지 템플릿 생성 |
| `prompt.invoke({...})` | 입력 변수를 채워 프롬프트 생성 |

### ⭐ 한 줄 정리

> **프롬프트 템플릿은 반복되는 지시를 고정하고 필요한 값만 바꿔 일관된 모델 입력을 만든다.**

### 🔖 복습할 내용

- [ ] 고정 지시문과 입력 변수 구분하기
- [ ] PromptTemplate과 ChatPromptTemplate 비교하기
- [ ] Few-shot 예시의 역할 설명하기

