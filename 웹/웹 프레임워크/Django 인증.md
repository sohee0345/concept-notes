---
source:
  - "[[02 정리노트/week17/day75_11.25]]"
---

# Django 인증

## 1. 개념

Django 인증은 User Model과 인증 Backend, Session을 이용해 회원가입, 로그인, 로그아웃과 현재 사용자 확인을 처리하는 기능이다. `create_user()`로 비밀번호를 안전하게 저장하고, `authenticate()`로 인증한 사용자를 `login()`으로 Session에 연결한다.

> **핵심:** 계정 생성은 `create_user()`, 계정 검증은 `authenticate()`, 인증 상태 설정과 종료는 `login()`과 `logout()`이 담당한다.

---

## 2. 쉽게 이해하기

Django 인증 기능은 계정 등록 창구, 신원 확인 창구와 출입증 관리 기능을 함께 제공한다고 볼 수 있다.

```text
create_user() → 비밀번호 Hash와 계정 저장
authenticate() → 계정 정보 검증
login() → Session에 인증 상태 연결
request.user → 현재 사용자 확인
logout() → 인증 Session 종료
```

---

## 3. 사용 방법

| 기능 | 역할 |
| --- | --- |
| `User.objects.create_user()` | 비밀번호를 해싱하여 계정 생성 |
| `authenticate()` | 인증 Backend로 ID·비밀번호 검증 |
| `login()` | 인증된 사용자를 Session과 연결 |
| `logout()` | 현재 인증 Session 종료 |
| `request.user` | 현재 Request의 사용자 객체 |
| `is_authenticated` | 현재 사용자의 인증 여부 |
| `login_required` | 인증된 사용자만 View 접근 허용 |

계정 ID와 Email은 앞뒤 공백을 정리할 수 있지만, 비밀번호는 사용자가 입력한 값을 임의로 변형하지 않고 인증 기능에 전달한다. 로그인 실패 Message는 계정 존재 여부를 구체적으로 노출하지 않는 형태로 제공한다.

---

## 4. 예제

```python
from django.contrib import messages
from django.contrib.auth import authenticate, login, logout
from django.contrib.auth.decorators import login_required
from django.contrib.auth.models import User
from django.shortcuts import redirect, render


def register_view(request):
    if request.method == "POST":
        username = request.POST.get("username", "").strip()
        password = request.POST.get("password", "")
        email = request.POST.get("email", "").strip()

        if not username or not password or not email:
            messages.error(request, "필수 정보를 모두 입력해 주세요.")
            return redirect("user-register")

        if User.objects.filter(username=username).exists():
            messages.error(request, "이미 사용 중인 아이디입니다.")
            return redirect("user-register")

        User.objects.create_user(
            username=username,
            password=password,
            email=email,
        )
        return redirect("user-login")

    return render(request, "user/register.html")


def login_view(request):
    if request.method == "POST":
        user = authenticate(
            request,
            username=request.POST.get("username", "").strip(),
            password=request.POST.get("password", ""),
        )
        if user is None:
            messages.error(request, "아이디 또는 비밀번호를 확인해 주세요.")
            return redirect("user-login")

        login(request, user)
        return redirect("todo-list")

    return render(request, "user/login.html")


@login_required(login_url="/user/login/")
def todo_list(request):
    return render(request, "todolist/todo.html")


def logout_view(request):
    logout(request)
    return redirect("user-login")
```

`authenticate()`는 인증에 실패하면 `None`을 반환한다. 성공한 User 객체를 `login()`에 전달하면 이후 Request에서 `request.user`로 현재 사용자를 확인할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `authenticate()` | `login()` |
| --- | --- | --- |
| 역할 | 계정 정보 검증 | 인증 상태 설정 |
| 입력 | ID·비밀번호 등 인증 정보 | 인증된 User 객체 |
| 결과 | User 또는 `None` | Session에 사용자 연결 |

| 구분 | `request.user` | `is_authenticated` |
| --- | --- | --- |
| 의미 | 현재 Request의 사용자 객체 | 해당 사용자의 인증 여부 값 |
| 사용 | 사용자별 Query, 화면 표시 | 접근 허용 여부 분기 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- `create_user()`는 비밀번호를 안전하게 처리하여 계정을 생성한다.
- `authenticate()`와 `login()`은 인증 정보 검증과 Session 설정으로 역할이 다르다.
- `request.user`와 `is_authenticated`로 현재 사용자를 확인한다.
- `login_required`로 인증되지 않은 사용자의 View 접근을 제한할 수 있다.
- 로그아웃은 현재 인증 Session을 종료한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `User.objects.create_user(...)` | 계정 생성과 비밀번호 Hash 저장 |
| `authenticate(...)` | 계정 정보 검증 |
| `login(request, user)` | Session 로그인 처리 |
| `logout(request)` | Session 로그아웃 처리 |
| `request.user` | 현재 사용자 확인 |
| `@login_required(...)` | View 접근 제한 |

### ⭐ 한 줄 정리

> **Django 인증은 안전한 계정 생성, 인증 정보 검증과 Session 기반 로그인 상태 관리를 하나의 흐름으로 제공한다.**

### 🔖 복습할 내용

- [ ] `create_user()`를 사용해야 하는 이유 설명하기
- [ ] `authenticate()`와 `login()` 비교하기
- [ ] `request.user`와 `is_authenticated`의 역할 구분하기
- [ ] 보호된 View에 접근 제한 적용하기
