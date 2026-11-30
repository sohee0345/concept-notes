---
source:
  - "[[02 정리노트/week13/day56_10.29]]"
---

# Deep Agent Backend

## 1. 개념

Deep Agent Backend는 Agent의 파일 Tool이 데이터를 읽고 쓰는 실제 저장 방식을 결정하는 구성 요소이다. StateBackend, StoreBackend와 FilesystemBackend를 목적에 따라 선택하거나 Composite Backend로 결합할 수 있다.

> **핵심:** 임시 상태, 장기 기억과 실제 파일은 수명과 공유 범위가 다르므로 서로 다른 Backend에 저장한다.

---

## 2. 쉽게 이해하기

작업대, 개인 기록장과 파일 보관함을 따로 사용하는 것과 비슷하다.

```text
현재 작업 메모 → StateBackend
오래 기억할 정보 → StoreBackend
코드·문서 결과물 → FilesystemBackend
```

Composite Backend는 파일 경로를 보고 어떤 보관 장소를 사용할지 선택하는 안내 데스크 역할을 한다.

---

## 3. 사용 방법

```python
from deepagents.backends import (
    CompositeBackend,
    FilesystemBackend,
    StateBackend,
    StoreBackend,
)

def make_backend(runtime):
    return CompositeBackend(
        default=StateBackend(runtime),
        routes={
            "/memories/": StoreBackend(runtime),
            "/files/": FilesystemBackend(
                root_dir=files_dir,
                virtual_mode=True,
            ),
        },
    )
```

- `StateBackend` → 현재 thread의 임시 작업 데이터
- `StoreBackend` → 여러 thread에서 공유할 장기 기억
- `FilesystemBackend` → 로컬 디스크의 실제 파일
- `CompositeBackend` → 경로 규칙으로 여러 Backend 연결

System Prompt에도 `/memories/`와 `/files/`의 용도를 알려줘야 Agent가 올바른 경로를 선택한다.

---

## 4. 예제

```python
from deepagents import create_deep_agent

agent = create_deep_agent(
    model=llm,
    checkpointer=checkpointer,
    store=postgre_store,
    backend=make_backend,
    system_prompt="""장기 기억은 /memories/에 저장하고,
실제 문서와 코드는 /files/에 저장하세요.
현재 작업의 임시 정보는 기본 경로를 사용하세요.""",
)
```

실행 결과:

```text
/memories/user_birthdates/1990-03-02.json에 생년월일 저장
/files/weekly_report.txt에 주간 보고서 저장
/files/simple_todo.txt에 TODO 저장
```

같은 파일 인터페이스를 사용해도 경로에 따라 PostgreSQL Store, 로컬 파일 시스템 또는 StateBackend로 전달된다.

---

## 5. 헷갈리는 개념 비교

| 구분 | StateBackend | StoreBackend | FilesystemBackend |
| --- | --- | --- | --- |
| 데이터 | 임시 작업 상태 | 장기 기억 | 실제 파일 결과물 |
| 공유 범위 | 주로 현재 thread | 여러 thread | 설정한 파일 루트 |
| 대표 예 | 중간 메모 | 사용자 선호 | 코드, 보고서 |
| 지속성 | Checkpointer 설정에 영향 | 삭제 전까지 유지 | 디스크에 유지 |

Checkpointer는 실행 State를 자동 저장하고, Store는 필요한 장기 정보를 선택적으로 저장한다. 두 저장소를 같은 의미의 메모리로 취급하면 데이터 수명과 접근 범위가 불분명해진다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Backend는 Deep Agent 파일 Tool의 실제 저장 위치를 결정한다.
- Composite Backend는 경로를 기준으로 저장소를 라우팅한다.
- 사용자별 장기 기억은 namespace로, 파일은 사용자별 루트로 격리한다.
- 중요한 정보는 기본 State 경로가 아니라 명시적인 장기 저장 경로를 사용한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `StateBackend(runtime)` | 임시 상태 저장 |
| `StoreBackend(runtime)` | 장기 기억 저장 |
| `FilesystemBackend(...)` | 실제 파일 저장 |
| `CompositeBackend(...)` | 여러 Backend를 경로별로 결합 |

### ⭐ 한 줄 정리

> **Deep Agent Backend는 데이터의 수명과 용도에 맞춰 State, Store와 File System을 선택한다.**

### 🔖 복습할 내용

- [ ] State·Store·File System의 차이 설명하기
- [ ] Composite Backend 경로 규칙 작성하기
- [ ] 사용자별 기억과 파일 격리 방법 설명하기
