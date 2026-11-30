---
source:
  - "[[02 정리노트/week11/day46_10.15]]"
---

# Tool Calling

## 1. 개념

Tool Calling은 모델이 사용자 요청을 처리하는 데 필요한 외부 도구와 입력 인자를 구조화된 형태로 요청하는 기능이다. 모델이 호출 정보를 만드는 단계와 프로그램이 실제 함수를 실행하는 단계는 구분된다.

> **핵심:** 도구의 이름, 설명과 입력 스키마가 명확해야 모델이 올바른 도구와 인자를 선택하기 쉽다.

---

## 2. 쉽게 이해하기

모델은 작업 지시서를 작성하고, 프로그램은 그 지시서를 검증한 뒤 실제 작업자를 호출한다. 작업 결과는 다시 모델에 전달되어 최종 설명에 사용될 수 있다.

```text
모델이 도구와 인자 선택
  ↓
프로그램이 함수 실행
  ↓
도구 결과 반환
  ↓
모델이 최종 답변 생성
```

---

## 3. 사용 방법

```python
from langchain_core.tools import tool

@tool
def add_numbers(a: float, b: float) -> float:
    """두 숫자를 더합니다."""
    return a + b
```

- 도구 이름 → 모델이 기능을 식별한다.
- 설명 → 어떤 상황에 사용할지 알려 준다.
- 입력 스키마 → 필요한 인자와 자료형을 정의한다.

---

## 4. 예제

```python
from pydantic import BaseModel, Field
from langchain_core.tools import tool

class ReminderInput(BaseModel):
    task: str = Field(description="할 일 내용")
    hours_from_now: int = Field(
        description="현재부터 몇 시간 후에 알림할지"
    )

@tool("new_schedule_reminder", args_schema=ReminderInput)
def schedule_reminder(task: str, hours_from_now: int) -> str:
    """할 일 알림 시간을 계산하는 도구입니다."""
    return f"{hours_from_now}시간 후: {task}"
```

Pydantic 입력 모델은 필드의 자료형과 의미를 명시한다. 실제 예약 기능이 필요한 서비스에서는 문자열을 반환하는 것뿐 아니라 외부 일정 시스템에 등록하는 구현도 필요하다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Tool Calling 요청 | 도구 실행 |
| --- | --- | --- |
| 수행 주체 | 모델 | 애플리케이션 코드 |
| 결과 | 도구 이름과 입력 인자 | 함수의 실제 반환값 |
| 주의점 | 잘못된 도구·인자 선택 가능 | 권한·오류·부작용 관리 필요 |

---

## 🟦 핵심 정리

### 💡 주요 개념

도구를 모델에 바인딩하는 것은 사용 가능한 도구 정보를 제공하는 단계다. 인자 검증, 실제 실행, 결과 전달과 오류 처리는 애플리케이션이 구성해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `@tool` | 함수를 LangChain 도구로 정의 |
| `StructuredTool.from_function(...)` | 함수에서 구조화된 도구 생성 |
| `args_schema=...` | Pydantic 입력 스키마 지정 |
| `tool.invoke({...})` | 도구를 입력 인자로 직접 실행 |
| `return_direct=True` | 지원되는 실행기에서 도구 결과를 직접 반환 |

### ⭐ 한 줄 정리

> **Tool Calling은 모델이 도구 사용을 요청하는 기능이며 실제 실행과 안전 관리는 프로그램의 책임이다.**

### 🔖 복습할 내용

- [ ] 도구의 이름·설명·스키마 작성하기
- [ ] 모델 요청과 함수 실행 구분하기
- [ ] 실제 외부 작업의 부작용과 권한 확인하기

