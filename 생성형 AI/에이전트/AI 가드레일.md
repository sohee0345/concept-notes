---
source:
  - "[[02 정리노트/week12/day48_10.19]]"
---

# AI 가드레일

## 1. 개념

AI 가드레일은 입력, 검색 자료, 모델 출력과 도구 실행이 정해진 정책과 안전 범위를 벗어나지 않도록 검사하고 통제하는 장치다. 탐지뿐 아니라 차단, 마스킹, 승인 요청과 기록까지 포함한다.

> **핵심:** 모델에게 주의사항을 말하는 것과 실제 프로그램·권한 계층이 위험 행동을 막는 것은 다르다.

---

## 2. 쉽게 이해하기

모델이 행동을 제안하는 담당자라면 가드레일은 신분, 권한, 대상과 영향을 확인한 뒤 실제 실행을 허용하거나 막는 통제 절차다.

```text
입력 검사
  ↓
LLM 판단
  ↓
도구·인자·권한 검사
  ↓ 고위험
사람 승인
  ↓
제한된 실행
  ↓
출력 검사와 감사 로그
```

---

## 3. 사용 방법

```python
ROLE_LEVELS = {
    "general": 0,
    "analyst": 1,
    "manager": 2,
    "admin": 3,
}

TOOL_MIN_ROLE = {
    "search_employee": "general",
    "get_salary_report": "analyst",
    "send_notice_email": "manager",
    "delete_employee_record": "admin",
}

def get_tools_for_role(role: str):
    role_level = ROLE_LEVELS[role]
    return [
        tool for tool in ALL_TOOLS
        if ROLE_LEVELS[TOOL_MIN_ROLE[tool.name]] <= role_level
    ]
```

- 입력 가드레일 → 범위 밖 요청, 개인정보와 공격 패턴을 검사한다.
- Tool 가드레일 → 도구 허용 목록, 인자와 실제 권한을 검사한다.
- 출력 가드레일 → 개인정보·비밀정보와 출력 구조를 검사한다.

---

## 4. 예제

```python
from langgraph.types import interrupt, Command

decision = interrupt({
    "action": tool_call["name"],
    "args": tool_call["args"],
    "message": "도구 실행을 승인하시겠습니까?",
})

if decision == "approve":
    result = tool.invoke(tool_call["args"])
else:
    result = "실행이 취소되었습니다."

# 체크포인터에 저장된 중단 지점에서 재개
graph.invoke(Command(resume="approve"), config=config)
```

`interrupt()`를 이용한 Human-in-the-loop는 실행을 일시정지하므로 중단 위치를 저장할 체크포인터가 필요하다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 프롬프트 지시 | 실행 가드레일 |
| --- | --- | --- |
| 적용 위치 | 모델 입력 | 정책 코드·API·DB·실행기 |
| 강제력 | 모델이 따르지 않을 수 있음 | 실제 권한과 실행을 제한 |
| 예시 | “삭제하지 마세요” | 삭제 도구 미제공·승인 필수 |

프롬프트 인젝션은 사용자 입력이나 외부 문서의 악성 지시를 모델이 높은 권한의 명령으로 오인하게 만드는 공격이다. 입력 필터만으로 부족하므로 최소 권한과 실행 전 검사를 함께 적용한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| 프롬프트 인젝션 | 데이터 속 악성 지시로 모델 행동을 바꾸는 공격 |
| 최소 권한 | 필요한 도구와 데이터 권한만 부여하는 원칙 |
| Human-in-the-loop | 고위험 행동을 사람이 확인하는 절차 |
| 다층 방어 | 입력·검색·도구·출력에서 반복 검증하는 설계 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `interrupt(...)` | 사람 승인을 위해 실행 일시정지 |
| `Command(resume=...)` | 승인 결과와 함께 실행 재개 |
| `mask_pii(...)` | 개인정보를 저장·전송 전에 마스킹 |
| `compile(checkpointer=...)` | 중단 지점 저장 가능하게 구성 |

### ⭐ 한 줄 정리

> **AI 가드레일은 모델의 선의가 아니라 실제 정책·권한·승인 절차로 입력부터 행동과 출력까지 통제한다.**

### 🔖 복습할 내용

- [ ] 입력·검색·도구·출력 가드레일 구분하기
- [ ] 직접·간접 프롬프트 인젝션 설명하기
- [ ] 고위험 행동에 최소 권한과 승인 적용하기
