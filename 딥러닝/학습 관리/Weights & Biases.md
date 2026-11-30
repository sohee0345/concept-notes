---
source:
  - "[[02 정리노트/week14/day60_11.04]]"
---

# Weights & Biases

## 1. 개념

Weights & Biases(W&B)는 머신러닝 실험의 Hyperparameter, Loss, GPU 사용량과 실행 정보를 기록하고 비교하는 실험 관리 Platform이다.

> **핵심:** 학습 과정과 설정을 함께 기록해 실험을 재현하고 여러 Run의 성능을 비교한다.

---

## 2. 쉽게 이해하기

실험 조건과 결과 그래프를 자동으로 모아 주는 온라인 연구 기록장과 같다.

```text
학습 설정·지표
  ↓ W&B Logging
Project의 Run으로 저장
  ↓
Loss·GPU·시간 확인
  ↓
실험 비교와 최적 Model 선택
```

---

## 3. 사용 방법

```text
WANDB_API_KEY=""
WANDB_PROJECT="unsloth_fine_tuning"
```

```python
sft_args = SFTConfig(
    output_dir="outputs",
    report_to="wandb",
    run_name="small-data-finetuning",
)
```

- `WANDB_API_KEY` → W&B 인증 Key
- `WANDB_PROJECT` → 여러 실험 Run을 묶을 Project
- `report_to="wandb"` → Trainer 지표를 W&B에 전달
- `run_name` → 개별 실험을 구분하는 이름

API Key는 Notebook이나 저장소에 직접 기록하지 않고 환경변수로 관리한다.

---

## 4. 예제

```python
sft_args = SFTConfig(
    num_train_epochs=50,
    eval_strategy="epoch",
    save_strategy="epoch",
    load_best_model_at_end=True,
    metric_for_best_model="loss",
    greater_is_better=False,
    logging_steps=1,
    report_to="wandb",
    run_name="small-data-finetuning",
)
```

Epoch별 Train·Validation Loss를 기록하면 학습이 진행되는 동안 두 지표의 차이가 커지는지 확인할 수 있다. 검증 Loss가 악화되면 Overfitting 가능성을 점검한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | TensorBoard | Weights & Biases |
| --- | --- | --- |
| 중심 역할 | Local Log 시각화 | 실험 추적·비교·공유 Platform |
| 저장 | Local Event File 중심 | W&B Project와 Run |
| 협업 | Log File 공유 필요 | Web Dashboard에서 공유 가능 |
| 인증 | 일반적으로 불필요 | API Key 필요 |

W&B는 지표를 자동으로 올바르게 계산하지 않는다. Trainer가 기록하는 값과 평가 Dataset이 적절한지 먼저 확인해야 한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Project는 관련 Run을 묶고 Run은 한 번의 실험을 나타낸다.
- Hyperparameter와 Metric을 함께 기록한다.
- Train Loss와 Validation Loss를 함께 확인한다.
- API Key는 환경변수로 안전하게 관리한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `report_to="wandb"` | W&B Logging 활성화 |
| `run_name=...` | 실험 Run 이름 지정 |
| `WANDB_PROJECT` | 기록할 Project 지정 |
| `WANDB_API_KEY` | W&B 인증 Key |

### ⭐ 한 줄 정리

> **Weights & Biases는 학습 설정과 지표를 Run 단위로 기록하여 실험을 재현하고 비교하게 한다.**

### 🔖 복습할 내용

- [ ] Project와 Run의 역할 구분하기
- [ ] Train·Validation Loss 함께 확인하기
- [ ] API Key를 환경변수로 관리하기
