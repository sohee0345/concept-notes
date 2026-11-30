---
source:
  - "[[02 정리노트/week09/day35_09.28]]"
---

# logging

## 1. 개념

`logging`은 프로그램의 실행 상태와 오류를 중요도에 따라 기록하는 Python 표준 라이브러리 모듈이다. 시간, 로그 수준, 메시지를 일정한 형식으로 남기고 필요한 수준 이상의 메시지만 선택해 출력할 수 있다.

> **핵심:** 로그 수준을 사용하면 코드를 고치지 않고도 상황에 맞게 출력 범위를 조절할 수 있다.

---

## 2. 쉽게 이해하기

모든 상황을 같은 색으로 적는 대신 중요도에 따라 구분하는 작업 일지와 같다.

```text
DEBUG → 상세 진단 정보
INFO → 정상 진행 정보
WARNING → 주의할 상황
ERROR → 작업 실패
CRITICAL → 심각한 장애
```

설정 수준이 `INFO`라면 `INFO`와 그보다 심각한 메시지는 보이고 `DEBUG`는 숨겨진다.

---

## 3. 사용 방법

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s | %(levelname)s | %(message)s",
    datefmt="%Y-%m-%d %H:%M:%S",
)
```

- `level` → 출력할 최소 로그 수준을 정한다.
- `format` → 시간, 수준, 메시지의 출력 모양을 정한다.
- `datefmt` → 로그 시간의 표시 형식을 정한다.

---

## 4. 예제

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(levelname)s | %(message)s",
)

logging.debug("배치 텐서 형태 확인")
logging.info("학습을 시작합니다.")
logging.warning("검증 손실이 개선되지 않았습니다.")
```

실행 결과:

```text
INFO | 학습을 시작합니다.
WARNING | 검증 손실이 개선되지 않았습니다.
```

최소 수준이 `INFO`이므로 `DEBUG` 메시지는 출력되지 않는다.

---

## 5. 헷갈리는 개념 비교

| 구분 | `print()` | `logging` |
| --- | --- | --- |
| 중요도 구분 | 직접 구현해야 함 | 표준 로그 수준 제공 |
| 출력 형식 | 호출마다 직접 작성 | 공통 형식 설정 가능 |
| 출력 범위 | 코드 수정이 필요할 수 있음 | 로그 수준으로 제어 |
| 주 용도 | 간단한 값 확인 | 실행 기록과 문제 추적 |

---

## 🟦 핵심 정리

### 💡 주요 개념

로그는 프로그램의 정상 진행, 주의 상황, 오류를 서로 다른 수준으로 기록하여 실행 흐름을 추적하게 한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `logging.basicConfig()` | 로그 수준과 형식 설정 |
| `logging.info()` | 정상 진행 정보 기록 |
| `logging.warning()` | 주의 상황 기록 |
| `logging.error()` | 오류 기록 |

### ⭐ 한 줄 정리

> **`logging`은 실행 메시지를 중요도별로 기록하고 설정에 따라 필요한 메시지만 보여 준다.**

### 🔖 복습할 내용

- [ ] 다섯 로그 수준의 순서와 용도 설명하기
- [ ] `INFO` 설정에서 출력되는 수준 구분하기
- [ ] `print()`와 `logging`의 차이 설명하기
