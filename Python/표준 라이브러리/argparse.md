---
source:
  - "[[02 정리노트/week09/day35_09.28]]"
---

# argparse

## 1. 개념

`argparse`는 Python 프로그램이 명령행에서 받은 옵션을 해석하도록 돕는 표준 라이브러리 모듈이다. 학습률, 배치 크기, 에포크 수처럼 실행마다 달라지는 설정을 코드에서 분리할 수 있다.

> **핵심:** `argparse`를 사용하면 같은 코드를 유지하면서 실행할 때 설정만 바꿀 수 있다.

---

## 2. 쉽게 이해하기

프로그램을 실행하기 전에 설정 화면에서 원하는 값을 고르는 것과 같다. 코드에 값을 고정하지 않고 터미널 명령에 옵션을 적으면 프로그램이 이를 읽어 알맞은 자료형으로 변환한다.

```text
python train.py --batch_size 4 --epochs 8
  ↓ 옵션 해석
args.batch_size == 4
args.epochs == 8
```

---

## 3. 사용 방법

```python
import argparse

parser = argparse.ArgumentParser(description="Train a model")
parser.add_argument("--batch_size", type=int, default=8)
parser.add_argument("--learning_rate", type=float, default=0.001)
parser.add_argument("--epochs", type=int, default=5)
args = parser.parse_args()
```

- `ArgumentParser()` → 옵션 정의와 해석을 담당하는 파서를 만든다.
- `add_argument()` → 옵션 이름, 자료형, 기본값 등을 등록한다.
- `parse_args()` → 실제 명령행 인자를 해석한 결과를 반환한다.

---

## 4. 예제

```python
import argparse

parser = argparse.ArgumentParser(description="학습 설정 확인")
parser.add_argument("--batch_size", type=int, default=8)
parser.add_argument("--epochs", type=int, default=5)
args = parser.parse_args()

print(f"batch_size={args.batch_size}, epochs={args.epochs}")
```

실행 명령:

```shell
python train.py --batch_size 4 --epochs 8
```

실행 결과:

```text
batch_size=4, epochs=8
```

옵션을 생략하면 각 `default` 값이 사용된다. `type=int`를 지정했기 때문에 입력 문자열은 정수로 변환된다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 코드에 값 고정 | `argparse` 사용 |
| --- | --- | --- |
| 설정 변경 | 소스 코드를 수정 | 실행 명령만 변경 |
| 반복 실험 | 설정마다 코드 수정 필요 | 같은 코드로 여러 설정 실행 |
| 자료형 | 코드에서 직접 지정 | `type`으로 변환 규칙 지정 |

---

## 🟦 핵심 정리

### 💡 주요 개념

`argparse`는 프로그램 코드와 실행 설정을 분리하고, 옵션의 이름·자료형·기본값을 명확히 관리한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `ArgumentParser()` | 명령행 파서 생성 |
| `add_argument()` | 옵션 정의 |
| `parse_args()` | 옵션 해석 |

### ⭐ 한 줄 정리

> **`argparse`는 명령행 옵션을 Python 값으로 바꾸어 같은 프로그램을 여러 설정으로 실행하게 한다.**

### 🔖 복습할 내용

- [ ] 옵션의 `type`과 `default` 역할 설명하기
- [ ] `parse_args()` 결과에 접근하는 방법 설명하기
- [ ] 배치 크기와 에포크 수를 명령행에서 바꾸어 보기
