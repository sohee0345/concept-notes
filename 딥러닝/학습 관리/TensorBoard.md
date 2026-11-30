---
source:
  - "[[02 정리노트/week09/day35_09.28]]"
---

# TensorBoard

## 1. 개념

TensorBoard는 머신러닝 실험에서 기록한 손실, 정확도 등의 지표를 그래프로 확인하는 시각화 도구다. 학습 과정의 변화를 시간 순서로 살펴보고 서로 다른 실험 결과를 비교할 수 있다.

> **핵심:** TensorBoard는 에포크별 지표 변화를 보여 주어 학습 정체와 과적합 같은 상태를 판단하도록 돕는다.

---

## 2. 쉽게 이해하기

학습 과정의 숫자를 계속 적어 두고 이를 자동으로 선 그래프로 바꾸는 실험 기록장과 같다.

```text
에포크별 손실·정확도
  ↓ SummaryWriter로 기록
이벤트 로그 파일
  ↓ TensorBoard로 읽기
변화 그래프와 실험 비교
```

---

## 3. 사용 방법

```python
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter(log_dir="runs/experiment_01")
writer.add_scalar("Loss/train", train_loss, epoch)
writer.add_scalar("Loss/valid", valid_loss, epoch)
writer.close()
```

- `SummaryWriter()` → TensorBoard 이벤트 로그를 기록할 writer를 만든다.
- `add_scalar(tag, value, step)` → 그래프 이름, 값, 학습 단계를 기록한다.
- `close()` → 남은 기록을 저장하고 writer를 닫는다.

---

## 4. 예제

```python
from torch.utils.tensorboard import SummaryWriter

writer = SummaryWriter(log_dir="runs/loss_example")

train_losses = [0.9, 0.6, 0.4]
valid_losses = [1.0, 0.7, 0.5]

for epoch, (train_loss, valid_loss) in enumerate(
    zip(train_losses, valid_losses)
):
    writer.add_scalar("Loss/train", train_loss, epoch)
    writer.add_scalar("Loss/valid", valid_loss, epoch)

writer.close()
```

Jupyter Notebook에서 로그를 확인하는 명령:

```python
%load_ext tensorboard
%tensorboard --logdir=runs
```

두 손실을 같은 단계 기준으로 기록하면 학습 손실과 검증 손실의 간격이 어떻게 변하는지 비교할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 학습 로그 기록 | TensorBoard 시각화 |
| --- | --- | --- |
| 역할 | 지표를 이벤트 파일에 저장 | 저장된 지표를 그래프로 표시 |
| 대표 도구 | `SummaryWriter` | TensorBoard UI |
| 실행 시점 | 학습 코드 실행 중 | 기록 후 또는 기록과 동시에 확인 |

TensorBoard는 지표를 자동으로 계산하지 않는다. 학습 코드에서 올바르게 계산한 손실과 정확도를 writer에 전달해야 한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

TensorBoard는 학습 지표의 추세와 실험 간 차이를 시각적으로 비교하는 도구이며, 지표 자체는 학습 코드에서 계산해 기록한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `SummaryWriter(log_dir=...)` | 로그 기록기 생성 |
| `writer.add_scalar(...)` | 스칼라 지표 기록 |
| `writer.close()` | 기록 저장 후 종료 |
| `%tensorboard --logdir=runs` | Notebook에서 로그 시각화 |

### ⭐ 한 줄 정리

> **TensorBoard는 학습 코드가 기록한 지표를 그래프로 보여 주어 학습 상태와 실험 차이를 판단하게 한다.**

### 🔖 복습할 내용

- [ ] `add_scalar()`의 세 인자 설명하기
- [ ] 학습 손실과 검증 손실을 함께 기록하기
- [ ] 실험별 로그 폴더를 나누는 이유 설명하기
