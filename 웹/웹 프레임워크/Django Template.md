---
source:
  - "[[02 정리노트/week17/day73_11.23]]"
  - "[[02 정리노트/week17/day77_11.27]]"
---

# Django Template

## 1. 개념

Django Template은 View에서 전달한 Context Data를 HTML 구조에 결합해 사용자에게 보여 줄 화면을 생성한다. Django Template Language(DTL)를 이용해 값 출력, 조건, 반복, URL과 Static File 참조를 표현하며, Template 상속으로 공통 Layout을 재사용할 수 있다.

> **핵심:** View의 Context를 DTL로 표현하고 부모 Template의 공통 구조와 자식 Template의 Block을 결합해 HTML Response를 만든다.

---

## 2. 쉽게 이해하기

Template을 빈 양식, Context를 양식에 채울 Data에 비유할 수 있다. 같은 Template도 Context가 달라지면 다른 제목과 목록을 표시할 수 있다.

```text
View의 Context
  +
Parent·Child Template과 DTL
  ↓ render()
완성된 HTML Response
```

---

## 3. 사용 방법

View에서 Context를 전달한다.

```python
from django.shortcuts import render


def todo_list(request):
    context = {
        "title": "Todo List",
        "message": "할 일 목록입니다.",
        "todo_items": [
            {"title": "Django 복습"},
            {"title": "URL 연결 확인"},
        ],
    }
    return render(request, "todolist/todolist.html", context)
```

Template에서는 Context Key를 DTL로 사용한다.

```django
<h1>{{ title }}</h1>
<p>{{ message }}</p>

<ul>
  {% for item in todo_items %}
    <li>{{ item.title }}</li>
  {% endfor %}
</ul>
```

공통 Layout은 부모 Template에 두고 자식이 채울 영역을 `block`으로 정의한다.

```django
<!-- base/index.html -->
<!DOCTYPE html>
<html lang="ko">
<head>
  <title>{% block title %}Django App{% endblock %}</title>
  {% block css %}{% endblock %}
</head>
<body>
  {% block content %}{% endblock %}
</body>
</html>
```

자식 Template은 `extends`로 부모를 지정하고 필요한 Block만 작성한다. `extends`는 자식 Template의 첫 Template Tag로 배치한다.

```django
{% extends "base/index.html" %}

{% block title %}Todo List{% endblock %}

{% block content %}
  <h1>할 일 목록</h1>
{% endblock %}
```

---

## 4. 예제

Static File과 이름이 지정된 URL까지 함께 사용하는 Template이다.

```django
{% load static %}
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>{{ title }}</title>
  <link rel="stylesheet" href="{% static 'css/todolist.css' %}">
</head>
<body>
  <h1>{{ title }}</h1>

  {% if todo_items %}
    <ul>
      {% for item in todo_items %}
        <li>{{ item.title }}</li>
      {% endfor %}
    </ul>
  {% else %}
    <p>등록된 할 일이 없습니다.</p>
  {% endif %}

  <a href="{% url 'user-login' %}">로그인</a>
  <script src="{% static 'js/todolist.js' %}"></script>
</body>
</html>
```

실제 Rendering 결과는 View에서 전달한 Context와 URL·Static 설정에 따라 달라진다.

Template 상속을 사용하면 로그인, 회원가입과 Todo Page가 HTML 문서 구조를 공유하면서 제목, CSS와 본문 Block만 다르게 구성할 수 있다. 부모와 자식 Template은 Server에서 결합되어 Browser에는 완성된 HTML이 전달된다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Template | Static File |
| --- | --- | --- |
| 역할 | Context와 결합해 HTML 생성 | CSS·JavaScript·Image Asset 제공 |
| Django 처리 | DTL Rendering | Static URL로 제공 |
| 대표 파일 | HTML Template | `.css`, `.js`, Image |

| 구분 | `{{ ... }}` | `{% ... %}` |
| --- | --- | --- |
| 역할 | 값 출력 | 조건·반복·URL·Static 같은 Tag 실행 |
| 예 | `{{ title }}` | `{% for item in items %}` |

| 구분 | 부모 Template | 자식 Template |
| --- | --- | --- |
| 역할 | 공통 HTML 구조와 Block 정의 | 부모 상속 후 Page별 Block 작성 |
| 핵심 문법 | `{% block name %}` | `{% extends "..." %}`, 같은 이름의 Block |
| 변경 범위 | 전체 Page 공통 Layout | 특정 Page의 제목·Style·Content |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Context는 View에서 Template으로 전달하는 Data Mapping이다.
- `render()`는 Template과 Context를 결합한 Response를 반환한다.
- DTL은 값 출력, 조건과 반복을 HTML에 표현한다.
- Template과 Static File은 역할과 처리 방식이 다르다.
- Template 상속은 부모의 공통 Layout과 자식의 Page별 Block을 결합한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `render(request, template, context)` | Template Rendering Response 반환 |
| `{{ variable }}` | Context 값 출력 |
| `{% if %}` | 조건부 Markup |
| `{% for %}` | 반복 출력 |
| `{% url 'name' %}` | 이름으로 URL 생성 |
| `{% static 'path' %}` | Static File URL 생성 |
| `{% extends "base/index.html" %}` | 부모 Template 지정 |
| `{% block content %}` | 자식이 정의할 Content 영역 지정 |

### ⭐ 한 줄 정리

> **Django Template은 Context를 DTL로 표현하고 부모 Layout과 자식 Block을 결합해 재사용 가능한 동적 HTML을 만든다.**

### 🔖 복습할 내용

- [ ] View·Context·Template의 Data 흐름 설명하기
- [ ] `{{ }}`와 `{% %}`의 역할 비교하기
- [ ] Template과 Static File의 차이 설명하기
- [ ] 부모·자식 Template의 `extends`와 `block` 흐름 설명하기
