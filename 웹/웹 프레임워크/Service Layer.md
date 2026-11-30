---
source:
  - "[[02 정리노트/week17/day74_11.24]]"
---

# Service Layer

## 1. 개념

Service Layer는 입력 검증, 중복 확인과 여러 Data 작업의 조합처럼 Application의 업무 규칙을 View에서 분리하는 계층이다. Django가 반드시 요구하는 MTV 구성 요소는 아니지만, 로직이 복잡하거나 여러 곳에서 재사용될 때 책임을 선명하게 만들 수 있다.

> **핵심:** View는 HTTP 흐름을, Service는 업무 규칙을, Model·ORM은 Data 구조와 Query를 담당한다.

---

## 2. 쉽게 이해하기

View를 고객 요청을 받는 안내 창구, Service를 실제 업무를 처리하는 담당 부서에 비유할 수 있다. 안내 창구가 모든 업무를 직접 처리하지 않고 필요한 정보를 담당 부서에 넘기면 역할이 명확해진다.

```text
Request
  ↓
View: 입력 추출·Response 결정
  ↓
Service: 검증·중복 확인·업무 규칙
  ↓
Model·ORM: Query 실행
  ↓
Database
```

---

## 3. 사용 방법

App 안에 `services.py`를 만들고 업무 규칙과 Data 처리 함수를 배치한다.

```python
# services.py
from .models import Todo


def create_todo(name):
    if not name:
        raise ValueError("할 일을 입력해 주세요.")

    if Todo.objects.filter(name=name).exists():
        raise ValueError("이미 등록된 할 일입니다.")

    return Todo.objects.create(name=name)


def get_todos():
    return Todo.objects.all()
```

View는 Request에서 값을 꺼내 Service를 호출하고 Response를 결정한다.

- View → HTTP Method와 입력을 해석하고 `render()` 또는 `redirect()` 결정
- Service → 검증과 업무 규칙 처리
- Model·ORM → Database Data 구조와 Query 담당

---

## 4. 예제

```python
# views.py
from django.contrib import messages
from django.shortcuts import redirect, render

from .services import create_todo, get_todos


def todo_list(request):
    if request.method == "POST":
        name = request.POST.get("task", "").strip()

        try:
            create_todo(name)
        except ValueError as error:
            messages.error(request, str(error))

        return redirect("todo-list")

    return render(
        request,
        "todolist/todo.html",
        {"todos": get_todos()},
    )
```

View에는 HTTP 처리와 화면 이동만 남고, Todo 생성 규칙은 `create_todo()`에 모인다. 같은 생성 규칙이 다른 View에서도 필요하다면 Service 함수를 재사용할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | View | Service | Model·ORM |
| --- | --- | --- | --- |
| 중심 관심사 | HTTP Request·Response | 업무 규칙과 처리 흐름 | Data 구조와 Query |
| 대표 작업 | Form 값 읽기, Message, Redirect | 검증, 중복 확인, 여러 작업 조합 | `filter()`, `create()`, `save()` |
| Django 필수 요소 | MTV의 View | 선택적인 Application 구조 | MTV의 Model |

Service Layer를 만들었다고 모든 ORM Code를 무조건 옮겨야 하는 것은 아니다. 단순한 조회까지 지나치게 나누면 오히려 흐름을 찾기 어려울 수 있으므로, 복잡도와 재사용 필요성을 기준으로 분리한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Service Layer는 업무 규칙을 View에서 분리하는 선택적인 계층이다.
- View가 HTTP 처리에 집중할 수 있어 책임과 Code 흐름이 선명해진다.
- 중복되는 업무 규칙을 한곳에 모아 재사용하기 쉽다.
- 단순한 Application에서는 불필요한 계층을 억지로 만들 필요가 없다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `create_todo(name)` | Todo 생성 규칙을 묶은 Service 함수 |
| `get_todos()` | Todo 목록을 반환하는 Service 함수 |
| `raise ValueError(...)` | 처리할 수 없는 입력을 View에 알림 |
| `except ValueError as error` | View에서 오류를 Message와 Response로 변환 |

### ⭐ 한 줄 정리

> **Service Layer는 View와 Model 사이에서 업무 규칙을 담당해 각 계층의 책임을 분명하게 만든다.**

### 🔖 복습할 내용

- [ ] View·Service·Model의 책임 비교하기
- [ ] Service Layer를 도입하면 좋은 상황 설명하기
- [ ] 단순한 로직을 지나치게 분리할 때의 단점 설명하기
