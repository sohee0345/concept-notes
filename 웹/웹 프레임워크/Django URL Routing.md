---
source:
  - "[[02 정리노트/week17/day73_11.23]]"
---

# Django URL Routing

## 1. 개념

Django URL Routing은 HTTP Request의 URL Path를 처리할 View에 연결하는 과정이다. Project URLconf는 큰 경로를 App에 나누어 주고, App URLconf는 세부 Path를 실제 View와 연결할 수 있다.

> **핵심:** Project `urls.py`에서 App URLconf로 연결하고, App `urls.py`에서 Path와 View를 연결한다.

---

## 2. 쉽게 이해하기

Project URLconf는 건물 안내판, App URLconf는 각 층의 안내판과 비슷하다. 먼저 기능 영역을 찾고, 그 안에서 요청을 처리할 View를 찾는다.

```text
/user/login/
  ↓ Project urls.py: user/
  ↓ user/urls.py: login/
  ↓ user.views.login
  ↓ HTTP Response
```

---

## 3. 사용 방법

Project `config/urls.py`:

```python
from django.urls import include, path

urlpatterns = [
    path("user/", include("user.urls")),
    path("", include("todolist.urls")),
]
```

App `user/urls.py`:

```python
from django.urls import path
from .views import join, login

urlpatterns = [
    path("login/", login, name="user-login"),
    path("join/", join, name="user-join"),
]
```

- `path("user/", include(...))` → `user/` 이후 Path 처리를 App URLconf에 위임
- `path("login/", login, ...)` → `login/` Path와 `login` View 연결
- `name` → Reverse URL 조회에 사용할 Pattern 이름

---

## 4. 예제

View와 Template까지 연결하면 다음과 같이 Request를 처리할 수 있다.

```python
# user/views.py
from django.shortcuts import render


def login(request):
    return render(request, "user/login.html")
```

```django
<!-- templates/user/login.html -->
<h1>Login Page</h1>
<a href="{% url 'user-join' %}">회원가입</a>
```

`/user/login/` Request는 Project URLconf와 App URLconf를 차례로 지나 `login` View를 실행한다. Template의 URL Tag는 `user-join`이라는 이름으로 회원가입 주소를 생성한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | URL Path | View |
| --- | --- | --- |
| 의미 | 사용자가 Request하는 주소 규칙 | Request를 처리하는 Python 함수 또는 Class |
| 예 | `login/` | `login(request)` |

| 구분 | Project URLconf | App URLconf |
| --- | --- | --- |
| 범위 | 전체 Service의 Root Routing | 특정 기능 영역의 세부 Routing |
| 주요 연결 | `include()`로 App 연결 | `path()`로 View 연결 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- URL Routing은 Request Path를 View와 연결한다.
- `include()`로 App별 URL Pattern을 분리한다.
- URL Path와 View 함수 이름은 서로 다른 개념이다.
- URL 이름을 사용하면 Template과 Redirect에서 주소를 안정적으로 참조할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `path(route, view, name=...)` | Path와 View 연결 |
| `include("app.urls")` | App URLconf 연결 |
| `{% url 'user-join' %}` | 이름으로 URL 생성 |
| `render(request, template)` | Template Response 반환 |

### ⭐ 한 줄 정리

> **Django URL Routing은 Project와 App URLconf를 거쳐 Request Path를 처리할 View에 연결한다.**

### 🔖 복습할 내용

- [ ] Project URLconf와 App URLconf 비교하기
- [ ] URL Path와 View의 차이 설명하기
- [ ] URL Pattern에 이름을 지정하는 이유 설명하기
