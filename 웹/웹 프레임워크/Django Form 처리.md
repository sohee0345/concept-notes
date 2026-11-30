---
source:
  - "[[02 정리노트/week17/day74_11.24]]"
---

# Django Form 처리

## 1. 개념

Django Form 처리는 HTML Form으로 전송된 값을 View에서 읽고, 검증한 뒤 Model에 저장하거나 오류 Message를 전달하는 흐름이다. Template의 입력 요소에 지정한 `name`이 `request.POST`에서 값을 찾는 Key가 된다.

> **핵심:** POST Data는 신뢰하지 말고 정리·검증한 뒤 저장하며, 처리 후에는 Redirect로 화면을 다시 요청한다.

---

## 2. 쉽게 이해하기

Form을 사용자가 작성하는 신청서, View를 접수 창구로 생각할 수 있다. 접수 창구는 신청서의 항목을 확인하고 문제가 없을 때만 Database에 저장한다.

```text
HTML Form 입력
  ↓ POST
request.POST
  ↓
공백 제거·빈 값·중복 검증
  ↓
Model 저장 또는 오류 Message
  ↓
목록 URL로 Redirect
```

---

## 3. 사용 방법

Template에서 POST Form을 만들고 CSRF Token을 포함한다.

```django
<form method="post">
  {% csrf_token %}
  <input type="text" name="task" placeholder="할 일을 입력하세요">
  <button type="submit">추가</button>
</form>
```

View에서는 Method를 구분하고 `name="task"`와 같은 Key로 값을 읽는다.

```python
if request.method == "POST":
    name = request.POST.get("task", "").strip()
```

- `request.method` → GET·POST 등 요청 Method 확인
- `request.POST` → POST Form Data를 담은 QueryDict
- `strip()` → 문자열 앞뒤 공백 제거
- `{% csrf_token %}` → 내부 POST Form의 CSRF 검증에 필요한 Token 출력

---

## 4. 예제

```python
from django.contrib import messages
from django.shortcuts import redirect, render

from .models import Todo


def todo_list(request):
    if request.method == "POST":
        name = request.POST.get("task", "").strip()

        if not name:
            messages.error(request, "할 일을 입력해 주세요.")
            return redirect("todo-list")

        if Todo.objects.filter(name=name).exists():
            messages.error(request, "이미 등록된 할 일입니다.")
            return redirect("todo-list")

        Todo.objects.create(name=name)
        return redirect("todo-list")

    return render(
        request,
        "todolist/todo.html",
        {"todos": Todo.objects.all()},
    )
```

```django
{% if messages %}
  {% for message in messages %}
    <p>{{ message }}</p>
  {% endfor %}
{% endif %}
```

빈 문자열과 중복 값을 저장하지 않고 Message로 이유를 전달한다. 정상 저장과 검증 실패 모두 목록 URL로 Redirect하므로 Browser가 변경된 목록을 새 GET 요청으로 받아온다.

---

## 5. 헷갈리는 개념 비교

| 구분 | GET | POST |
| --- | --- | --- |
| 주 용도 | Data 조회 | Form 제출과 상태 변경 |
| Django 접근 | `request.GET` | `request.POST` |
| Todo 예 | 목록 보기 | 새 Todo 등록 |

| 구분 | `render()` | `redirect()` |
| --- | --- | --- |
| 역할 | Template과 Context로 HTML 생성 | 다른 URL로 이동하는 Response 생성 |
| Request | 현재 Request에서 응답 완성 | Browser가 대상 URL로 새 Request 전송 |
| Todo 예 | 목록 화면 표시 | 등록·수정·삭제 후 목록 이동 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- 입력 요소의 `name`과 `request.POST`의 Key는 일치해야 한다.
- 사용자 입력은 공백 제거, 빈 값과 중복 여부 검증을 거쳐야 한다.
- Messages Framework는 검증 실패 이유를 다음 화면에 전달한다.
- POST 처리 후 Redirect하면 같은 제출의 반복을 줄일 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `request.method == "POST"` | POST 요청 확인 |
| `request.POST.get("task", "")` | Form 값 읽기 |
| `.strip()` | 앞뒤 공백 제거 |
| `.filter(...).exists()` | 중복 Data 존재 여부 확인 |
| `messages.error(...)` | 오류 Message 저장 |
| `redirect("todo-list")` | 목록 URL로 이동 |

### ⭐ 한 줄 정리

> **Django Form Data는 POST로 받고 검증한 뒤 저장하며, 결과는 Message와 Redirect를 이용해 사용자에게 전달한다.**

### 🔖 복습할 내용

- [ ] HTML `name`과 `request.POST`의 관계 설명하기
- [ ] 빈 값과 중복 값 검증 순서 작성하기
- [ ] `render()`와 `redirect()` 비교하기
- [ ] Messages Framework가 필요한 이유 설명하기
