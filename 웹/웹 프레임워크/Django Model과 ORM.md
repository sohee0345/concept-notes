---
source:
  - "[[02 정리노트/week17/day74_11.24]]"
  - "[[02 정리노트/week17/day75_11.25]]"
---

# Django Model과 ORM

## 1. 개념

Django Model은 Application이 저장할 Data의 Field와 동작을 Python Class로 정의한다. ORM(Object-Relational Mapping)은 이 Model 객체와 관계형 Database의 Table·Record를 연결하여 SQL 대신 Python Code로 Data를 다룰 수 있게 한다.

> **핵심:** Model이 Data 구조를 표현하고 ORM이 Model 작업을 Database Query로 변환한다.

---

## 2. 쉽게 이해하기

Model은 Data 설계도이고 ORM은 Python과 Database 사이의 통역사라고 볼 수 있다.

```text
Model Class·객체
  ↓ ORM이 SQL로 변환
Database Table·Record
  ↓ ORM이 결과 변환
Model 객체·QuerySet
```

Model을 바꾸면 Migration File로 변경 내용을 기록한 뒤 Database Schema에 적용해야 한다.

---

## 3. 사용 방법

Model은 `models.Model`을 상속해 작성한다. 사용자별 Data를 분리하려면 인증 User와의 관계도 Field로 표현한다.

```python
from django.contrib.auth.models import User
from django.db import models


class Todo(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    name = models.CharField(max_length=100)
    status = models.BooleanField(default=False)

    def __str__(self):
        return self.name
```

```powershell
python manage.py makemigrations
python manage.py migrate
```

- `CharField` → 길이가 제한된 문자열 Field
- `BooleanField` → `True` 또는 `False`를 저장하는 Field
- `ForeignKey` → 여러 Todo가 한 User에 속하는 관계 표현
- `on_delete=models.CASCADE` → User 삭제 시 연결된 Todo도 함께 삭제
- `makemigrations` → Model 변경으로 Migration File 생성
- `migrate` → Migration을 Database Schema에 적용

---

## 4. 예제

```python
# Create
todo = Todo(name="Django ORM 복습")
todo.save()

# Read
todos = Todo.objects.all()
pending_todos = Todo.objects.filter(status=False)
todo = Todo.objects.get(id=1)

# 현재 로그인한 사용자의 Data만 조회하는 View 내부 Query
def get_my_todos(request, todo_id):
    my_todos = Todo.objects.filter(user=request.user)
    my_todo = Todo.objects.get(id=todo_id, user=request.user)
    return my_todos, my_todo

# Update
todo.status = True
todo.save()

# Delete
todo.delete()
```

`all()`과 `filter()`는 여러 객체를 담을 수 있는 QuerySet을 반환한다. `get()`은 객체 하나를 반환하며 결과가 없거나 여러 개이면 예외가 발생한다. `save()`는 새 객체를 저장하거나 기존 객체의 변경 내용을 반영하고, `delete()`는 해당 객체를 삭제한다. 사용자별 Data를 처리할 때는 목록뿐 아니라 상세 조회·수정·삭제 대상에도 `user=request.user` 조건을 포함해야 한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `makemigrations` | `migrate` |
| --- | --- | --- |
| 의미 | Model 변경을 Migration File로 기록 | Migration을 Database에 적용 |
| 대상 | Code의 변경 내역 | 실제 Database Schema |
| 순서 | 먼저 실행 | 다음에 실행 |

| 구분 | `filter()` | `get()` |
| --- | --- | --- |
| 반환 | QuerySet | Model 객체 하나 |
| 결과 없음 | 빈 QuerySet | 예외 발생 |
| 여러 결과 | 모두 포함 | 예외 발생 |
| 사용 | 조건 목록 조회 | 고유한 객체 하나 조회 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Model Class는 일반적으로 Database Table에, Field는 Column에 대응한다.
- ORM은 Python Code를 Database Query로 변환하고 결과를 Model 객체로 돌려준다.
- Model 변경은 Migration File 생성과 적용의 두 단계를 거친다.
- CRUD는 생성·조회·수정·삭제를 뜻한다.
- `ForeignKey`로 Data의 소유 User를 연결하고 Query에 소유자 조건을 포함할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `Todo.objects.all()` | 전체 객체 조회 |
| `Todo.objects.filter(...)` | 조건을 만족하는 객체 목록 조회 |
| `Todo.objects.get(...)` | 객체 하나 조회 |
| `Todo.objects.filter(user=request.user)` | 현재 사용자 소유 객체 조회 |
| `todo.save()` | 새 객체 저장 또는 변경 반영 |
| `todo.delete()` | 객체 삭제 |

### ⭐ 한 줄 정리

> **Django Model로 Data 구조를 정의하고 Migration으로 Schema를 반영한 뒤 ORM으로 CRUD를 수행한다.**

### 🔖 복습할 내용

- [ ] Model Class와 Database Table의 관계 설명하기
- [ ] `makemigrations`와 `migrate` 구분하기
- [ ] `filter()`와 `get()`의 반환 특성 비교하기
- [ ] ORM으로 CRUD 흐름 작성하기
- [ ] `ForeignKey`와 사용자별 Query의 관계 설명하기
