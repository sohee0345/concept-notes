---
source:
  - "[[02 정리노트/week17/day76_11.26]]"
---

# Django Custom User Model

## 1. 개념

Django Custom User Model은 기본 User Model 대신 서비스에 필요한 로그인 식별자, 계정 정보와 권한 속성을 직접 정의한 Model이다. `AbstractBaseUser`, `PermissionsMixin`과 `BaseUserManager`를 조합해 인증 기능과 계정 생성 규칙을 구성할 수 있다.

> **핵심:** Custom User Model은 Field만 만드는 작업이 아니라 인증 식별자, 비밀번호 처리, 권한과 생성 Manager를 함께 설계하는 작업이다.

---

## 2. 쉽게 이해하기

기본 User Model이 미리 정해진 회원 양식이라면 Custom User Model은 서비스에 맞게 새로 만든 회원 양식이다. 새 양식을 사용할 때는 계정을 만드는 담당자 역할의 Manager와 Django가 새 양식을 찾도록 하는 설정도 함께 필요하다.

```text
Custom User Field
  + 인증 기반 AbstractBaseUser
  + 권한 기반 PermissionsMixin
  + 생성 로직 BaseUserManager
  ↓
AUTH_USER_MODEL로 Project에 등록
```

---

## 3. 사용 방법

| 구성 | 역할 |
| --- | --- |
| `AbstractBaseUser` | 비밀번호 Hash와 인증 기반 제공 |
| `PermissionsMixin` | Group·사용자 권한과 Superuser 기능 제공 |
| `BaseUserManager` | `create_user()`, `create_superuser()` 구현 기반 |
| `USERNAME_FIELD` | 로그인에 사용할 고유 Field 지정 |
| `REQUIRED_FIELDS` | 관리자 생성 명령에서 추가 입력할 Field 지정 |
| `AUTH_USER_MODEL` | Project에서 사용할 User Model 지정 |

Custom User Model은 가능하면 첫 Migration 전에 정한다. 이미 운영 중인 Project에서 바꾸려면 기존 Table, ForeignKey, Data와 Migration 의존성을 포함한 이관 계획이 필요하다.

---

## 4. 예제

```python
from django.contrib.auth.models import (
    AbstractBaseUser,
    BaseUserManager,
    PermissionsMixin,
)
from django.core.exceptions import ValidationError
from django.core.validators import validate_email
from django.db import models


class CustomUserManager(BaseUserManager):
    def create_user(self, name, email, password=None, **extra_fields):
        if not name or not email or not password:
            raise ValueError("이름, Email과 비밀번호는 필수입니다.")

        try:
            validate_email(email)
        except ValidationError as error:
            raise ValueError("올바른 Email 형식이 아닙니다.") from error

        user = self.model(
            name=name,
            email=self.normalize_email(email),
            **extra_fields,
        )
        user.set_password(password)
        user.save(using=self._db)
        return user

    def create_superuser(self, name, email, password=None, **extra_fields):
        extra_fields.setdefault("is_staff", True)
        extra_fields.setdefault("is_superuser", True)
        extra_fields.setdefault("is_active", True)

        if extra_fields.get("is_staff") is not True:
            raise ValueError("관리자는 is_staff=True여야 합니다.")
        if extra_fields.get("is_superuser") is not True:
            raise ValueError("관리자는 is_superuser=True여야 합니다.")

        return self.create_user(name, email, password, **extra_fields)


class CustomUser(AbstractBaseUser, PermissionsMixin):
    name = models.CharField(max_length=100, unique=True)
    email = models.EmailField(max_length=255, unique=True)
    is_staff = models.BooleanField(default=False)
    is_active = models.BooleanField(default=True)
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)

    objects = CustomUserManager()

    USERNAME_FIELD = "name"
    REQUIRED_FIELDS = ["email"]
```

```python
# settings.py
AUTH_USER_MODEL = "user.CustomUser"
```

`set_password()`는 비밀번호를 Django의 Hash 형식으로 설정한다. `auto_now_add`는 생성 시각, `auto_now`는 갱신 시각에 사용한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `USERNAME_FIELD` | `REQUIRED_FIELDS` |
| --- | --- | --- |
| 역할 | 로그인 고유 식별자 지정 | 추가 입력 Field 지정 |
| 포함 조건 | 반드시 고유해야 함 | `USERNAME_FIELD`와 비밀번호는 제외 |
| 예 | `name`, `email` | `email`, `date_of_birth` |

| 구분 | `set_password()` | 비밀번호 직접 대입 |
| --- | --- | --- |
| 저장 | Django 비밀번호 Hash | 입력 문자열 그대로 저장될 수 있음 |
| 인증 연동 | 정상적인 비밀번호 검증 가능 | 올바른 인증이 되지 않음 |
| 사용 | 반드시 사용 | 사용하지 않음 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- `AbstractBaseUser`는 인증과 비밀번호 기능의 기반이다.
- `PermissionsMixin`은 Django 권한 기능을 추가한다.
- `BaseUserManager`에서 일반 사용자와 관리자 생성 방식을 정의한다.
- `set_password()`로 비밀번호를 안전하게 처리한다.
- `AUTH_USER_MODEL`은 첫 Migration 전에 설정하는 것이 안전하다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `user.set_password(password)` | 비밀번호 Hash 설정 |
| `self.normalize_email(email)` | Email 정규화 |
| `USERNAME_FIELD = "name"` | 로그인 식별 Field 지정 |
| `REQUIRED_FIELDS = ["email"]` | 추가 필수 입력 Field 지정 |
| `AUTH_USER_MODEL = "user.CustomUser"` | Custom User Model 등록 |

### ⭐ 한 줄 정리

> **Django Custom User Model은 사용자 Field, 인증 식별자, 권한과 안전한 계정 생성 방식을 Project 요구사항에 맞게 정의한다.**

### 🔖 복습할 내용

- [ ] 세 기반 Class의 역할 설명하기
- [ ] `create_user()`와 `create_superuser()` 구분하기
- [ ] `USERNAME_FIELD`와 `REQUIRED_FIELDS` 비교하기
- [ ] User Model을 Project 초기에 결정해야 하는 이유 설명하기
