---
source:
  - "[[02 정리노트/week17/day73_11.23]]"
---

# Django 구조

## 1. 개념

Django는 Python 기반 Web Framework로 URL 처리, Database 연동, 인증, Template Rendering과 Admin Site 등 Web Application의 공통 구조와 기능을 제공한다. Project 안에서 기능별 App을 나누고 MTV Pattern으로 Data, 화면과 Request 처리의 책임을 분리한다.

> **핵심:** Django는 Project·App과 MTV를 이용해 Web Service의 설정, 기능과 Request 처리 책임을 구조화한다.

---

## 2. 쉽게 이해하기

Project를 전체 건물의 운영 체계, App을 사용자 관리·Todo·상품처럼 목적이 다른 공간에 비유할 수 있다. MTV는 각 공간 안에서 Data, 화면과 요청 처리를 맡는 역할을 나눈다.

```text
Django Project
  ├── config      전체 설정
  ├── user App    사용자 기능
  └── todo App    Todo 기능

각 App
  ├── Model       Data
  ├── Template    화면
  └── View        Request 처리
```

---

## 3. 사용 방법

| 구성 | 역할 |
| --- | --- |
| Project | 전체 Service 설정과 여러 App 구성 관리 |
| App | 하나의 기능 영역 담당 |
| Model | Data 구조와 Database 처리 정의 |
| Template | 전달받은 Data를 HTML로 표현 |
| View | HTTP Request 처리와 Response 결정 |

주요 파일은 다음과 같다.

| 파일 | 역할 |
| --- | --- |
| `manage.py` | 관리 명령 실행 |
| `settings.py` | Project 전역 설정 |
| `urls.py` | URL Pattern 연결 |
| `views.py` | Request 처리 |
| `models.py` | Database Model 정의 |
| `admin.py` | Admin Site 설정 |

---

## 4. 예제

Windows PowerShell에서 Project와 두 App을 생성하는 흐름이다.

```powershell
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install django

mkdir django-study
cd django-study
django-admin startproject config .

python manage.py startapp user
python manage.py startapp todolist
python manage.py runserver
```

생성한 App은 `settings.py`에 등록한다.

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "user",
    "todolist",
]
```

명령을 실행하면 Project 설정 Package와 App Directory가 생성되며, 실제 환경에서는 설치된 Python과 Django Version에 맞게 명령을 사용한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Project | App |
| --- | --- | --- |
| 범위 | 전체 Web Service | 특정 기능 영역 |
| 주요 내용 | 설정, Root URL, Server 진입점 | View, Model, App URL, Template |
| 관계 | 여러 App을 포함·연결 | Project 설정에 등록되어 사용 |

| Django MTV | 개념적으로 유사한 MVC 역할 |
| --- | --- |
| Model | Model |
| Template | View |
| View | Controller와 유사 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Django는 Application의 구조와 Request 처리 흐름을 제공하는 Framework다.
- Project는 전체 설정, App은 기능 영역을 담당한다.
- MTV는 Model·Template·View의 책임을 분리한다.
- App은 생성 후 `INSTALLED_APPS`에 등록해야 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `django-admin startproject config .` | Project 생성 |
| `python manage.py startapp user` | App 생성 |
| `python manage.py runserver` | 개발 Server 실행 |
| `INSTALLED_APPS` | 사용할 App 등록 |

### ⭐ 한 줄 정리

> **Django는 Project 안에 기능별 App을 구성하고 MTV로 Data·화면·Request 처리의 책임을 나눈다.**

### 🔖 복습할 내용

- [ ] Project와 App의 역할 비교하기
- [ ] Model·Template·View의 역할 설명하기
- [ ] 주요 Django 파일의 책임 구분하기
