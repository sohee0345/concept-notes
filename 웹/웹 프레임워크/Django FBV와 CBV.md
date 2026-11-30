---
source:
  - "[[02 정리노트/week17/day76_11.26]]"
  - "[[02 정리노트/week17/day77_11.27]]"
---

# Django FBV와 CBV

## 1. 개념

FBV(Function-Based View)는 함수로 Request를 처리하고, CBV(Class-Based View)는 Class와 HTTP Method별 Method로 Request를 처리한다. 두 방식 모두 `HttpResponse`를 반환하지만 Code를 구조화하고 재사용하는 방법이 다르다.

> **핵심:** FBV는 함수의 직접적인 흐름이 강점이고 CBV는 Method 분리, 상속과 재사용이 강점이다.

---

## 2. 쉽게 이해하기

FBV는 한 함수 안에서 요청 종류를 확인해 처리하는 방식이고, CBV는 GET·POST 담당 Method를 각각 나눈 Class와 비슷하다.

```text
FBV: Request → 함수 → Method 분기 → Response

CBV: Request → Class View
               ├── GET → get()
               └── POST → post()
```

---

## 3. 사용 방법

FBV는 URL Pattern에 함수를 직접 연결한다. CBV는 `as_view()`를 호출해 URL Pattern에 연결한다.

```python
# FBV
path("", todo_list, name="todo-list")

# CBV
path("", TodoListView.as_view(), name="todo-list")
```

- `View` → `get()`, `post()` 등 HTTP Method를 직접 구현하는 기본 CBV
- `TemplateView` → 단순히 Template을 보여 주는 GET 화면에 적합한 CBV
- `as_view()` → CBV를 Django URL Dispatcher가 호출할 수 있는 View로 변환

`TemplateView`처럼 자주 반복되는 Web 동작을 미리 구현한 Class를 Generic CBV라고 한다. 기본 동작을 그대로 사용하거나 필요한 Method와 Context 처리만 확장할 수 있다.

```python
from django.views.generic.base import TemplateView


class LoginView(TemplateView):
    template_name = "user/login.html"

    def post(self, request):
        # 로그인 Form 처리
        ...
```

Context가 필요하면 기존 Context를 유지하면서 값을 추가한다.

```python
class TodoPageView(TemplateView):
    template_name = "todolist/todo.html"

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["todos"] = select_todos(self.request.user)
        return context
```

---

## 4. 예제

같은 Todo 목록·등록 기능을 FBV와 CBV로 표현한 예다.

```python
# FBV
from django.shortcuts import redirect, render

from .services import create_todo, select_todos


def todo_list(request):
    if request.method == "POST":
        create_todo(
            name=request.POST.get("task", "").strip(),
            user=request.user,
        )
        return redirect("todo-list")

    return render(
        request,
        "todolist/todo.html",
        {"todos": select_todos(request.user)},
    )
```

```python
# CBV
from django.views import View


class TodoListView(View):
    def get(self, request):
        return render(
            request,
            "todolist/todo.html",
            {"todos": select_todos(request.user)},
        )

    def post(self, request):
        create_todo(
            name=request.POST.get("task", "").strip(),
            user=request.user,
        )
        return redirect("todo-list")
```

CBV에서는 `request.method` 조건 대신 `get()`과 `post()`가 각 Method를 처리한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | FBV | CBV |
| --- | --- | --- |
| 구성 | 함수 | Class |
| Method 처리 | 조건문으로 분기 | `get()`, `post()` 등으로 분리 |
| URL 연결 | 함수 이름 | `ClassName.as_view()` |
| 장점 | 단순하고 흐름이 직접적 | 상속·Mixin·공통 동작 재사용 |
| 적합한 상황 | 작고 독립적인 처리 | 반복되는 구조와 Method별 동작 |

한 방식이 항상 더 좋은 것은 아니다. View의 복잡도, 팀의 익숙함과 공통 동작 재사용 여부를 기준으로 선택한다.

| 구분 | `View` | `TemplateView` |
| --- | --- | --- |
| 기본 목적 | HTTP Method별 동작을 직접 구현 | Template Rendering 중심 |
| GET 처리 | `get()` 작성 | `template_name`으로 기본 처리 가능 |
| Context | 직접 `render()` 또는 별도 구성 | `get_context_data()`로 확장 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- FBV와 CBV는 모두 Request를 처리해 Response를 반환한다.
- FBV는 함수 안에서 HTTP Method를 분기한다.
- CBV는 `get()`, `post()`처럼 Method별 동작을 나눈다.
- CBV는 URL Pattern에 `as_view()`로 연결한다.
- 단순한 Template 화면은 `TemplateView`로 줄일 수 있다.
- Generic CBV는 반복 동작을 제공하며 필요한 부분만 확장한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `def todo_list(request)` | FBV 정의 |
| `class TodoListView(View)` | 기본 CBV 정의 |
| `def get(self, request)` | GET Request 처리 |
| `def post(self, request)` | POST Request 처리 |
| `TodoListView.as_view()` | URL Pattern에 CBV 연결 |
| `template_name = "..."` | `TemplateView`의 Template 지정 |
| `get_context_data()` | Template Context 확장 |

### ⭐ 한 줄 정리

> **FBV는 함수 중심의 직접적인 흐름, CBV는 HTTP Method와 공통 동작을 Class로 구조화하는 방식이다.**

### 🔖 복습할 내용

- [ ] FBV와 CBV의 Method 처리 방식 비교하기
- [ ] CBV에서 `as_view()`가 필요한 이유 설명하기
- [ ] `View`와 `TemplateView`의 사용 상황 구분하기
- [ ] `get_context_data()`로 Context 추가하기
