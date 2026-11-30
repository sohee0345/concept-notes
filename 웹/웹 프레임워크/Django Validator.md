---
source:
  - "[[02 정리노트/week17/day76_11.26]]"
---

# Django Validator

## 1. 개념

Django Validator는 입력값이 정해진 조건을 만족하는지 검사하고, 조건을 위반하면 `ValidationError`를 발생시키는 기능이다. Field Option, Form·Model 검증과 업무 규칙을 조합해 잘못된 Data가 저장되는 것을 줄인다.

> **핵심:** Validator는 저장 전에 값의 형식과 조건을 확인하고 실패 이유를 명확한 예외로 전달한다.

---

## 2. 쉽게 이해하기

Validator는 제출된 신청서를 접수하기 전에 필수 항목과 형식을 확인하는 검사표와 비슷하다.

```text
사용자 입력
  ↓
필수값·형식·길이 검사
  ↓
중복·업무 규칙 검사
  ├── 성공 → 저장
  └── 실패 → ValidationError·안내 Message
```

---

## 3. 사용 방법

| 방식 | 확인 범위 |
| --- | --- |
| `max_length` | 문자열 최대 길이 |
| `unique=True` | 중복 값 제한 |
| `null=True` | Database `NULL` 허용 |
| `blank=True` | Django 검증에서 빈 값 허용 |
| `default` | 값이 없을 때 기본값 적용 |
| `validate_email()` | Email 형식 검사 |
| Manager·Service 검증 | 여러 Field와 업무 규칙 검사 |

`null`은 Database 저장 형태, `blank`는 Django 입력 검증과 관련된다. 두 Option은 역할이 다르므로 문자열 Field에 무조건 함께 지정하지 않는다.

---

## 4. 예제

```python
from django.core.exceptions import ValidationError
from django.core.validators import validate_email


def validate_user_input(name, email, password):
    if not name:
        raise ValueError("사용자 이름은 필수입니다.")
    if not password:
        raise ValueError("비밀번호는 필수입니다.")

    try:
        validate_email(email)
    except ValidationError as error:
        raise ValueError("올바른 Email 형식이 아닙니다.") from error
```

```python
try:
    validate_user_input(name, email, password)
except ValueError as error:
    messages.error(request, str(error))
    return redirect("user-register")
```

첫 함수는 입력 조건을 검사하고, View는 예상 가능한 검증 실패를 사용자 Message와 Redirect Response로 변환한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `null=True` | `blank=True` |
| --- | --- | --- |
| 대상 | Database 저장 | Django 검증 |
| 의미 | `NULL` 허용 | 빈 입력 허용 |
| 대표 사용 | 선택적인 Date·Relation | 선택적인 Form 입력 |

| 구분 | Field Validator | 업무 규칙 검증 |
| --- | --- | --- |
| 대상 | 개별 값의 형식·범위 | 여러 값, 중복과 Service 정책 |
| 예 | Email 형식 | 같은 이름의 계정 존재 여부 |
| 위치 | Model·Form Field | Manager·Form·Service |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Validator는 잘못된 Data를 저장 전에 발견한다.
- Field Option과 Validator는 서로 다른 범위의 조건을 담당한다.
- `null`과 `blank`는 Database와 Django 검증이라는 서로 다른 영역의 설정이다.
- 예외는 원인을 전달하고 View가 사용자 Message로 변환할 수 있게 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `validate_email(email)` | Email 형식 검사 |
| `raise ValidationError(...)` | Django 검증 실패 표현 |
| `unique=True` | 중복 값 제한 |
| `except ValidationError` | 예상 가능한 검증 실패 처리 |

### ⭐ 한 줄 정리

> **Django Validator는 Field 조건과 업무 규칙을 검사해 유효한 Data만 다음 처리 단계로 전달한다.**

### 🔖 복습할 내용

- [ ] `null`과 `blank` 비교하기
- [ ] Field Validator와 업무 규칙 검증 구분하기
- [ ] 검증 예외를 사용자 Message로 변환하는 흐름 설명하기
