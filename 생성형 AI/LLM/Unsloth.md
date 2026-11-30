---
source:
  - "[[02 정리노트/week14/day60_11.04]]"
---

# Unsloth

## 1. 개념

Unsloth는 LLM Fine-Tuning의 GPU Memory 사용량과 연산 효율을 개선하고 Hugging Face·TRL·PEFT 기반 학습 흐름을 쉽게 구성하도록 돕는 Library이다.

> **핵심:** Quantized Model Load, LoRA Adapter 적용과 SFT 흐름을 연결해 제한된 GPU에서도 Fine-Tuning 실험을 수행한다.

---

## 2. 쉽게 이해하기

기존 Fine-Tuning 부품을 호환되는 형태로 묶고 GPU 계산을 최적화한 작업 도구와 비슷하다.

```text
Model 4bit Load
  ↓
LoRA Adapter 적용
  ↓
Dataset Prompt 변환
  ↓
SFTTrainer 학습
  ↓
Adapter Merge·저장
```

---

## 3. 사용 방법

```python
from unsloth import FastModel

model, tokenizer = FastModel.from_pretrained(
    model_name="unsloth/gemma-3-1b-it",
    max_seq_length=8184,
    load_in_4bit=True,
    load_in_8bit=False,
    full_finetuning=False,
)
```

- `model_name` → Load할 Base Model
- `max_seq_length` → 최대 입력 길이
- `load_in_4bit` → QLoRA용 4bit Load
- `full_finetuning` → 전체 Weight 학습 여부

---

## 4. 예제

```python
from trl import SFTTrainer
from transformers import EarlyStoppingCallback

trainer = SFTTrainer(
    model=qlora_model,
    tokenizer=tokenizer,
    train_dataset=train_dataset,
    eval_dataset=eval_dataset,
    dataset_text_field="text",
    dataset_num_proc=2,
    packing=False,
    args=sft_args,
    callbacks=[
        EarlyStoppingCallback(
            early_stopping_patience=5
        )
    ],
)

trainer_stats = trainer.train()
```

실습에서는 NVIDIA L4 GPU에서 178개 학습 예제를 50 Epoch 설정으로 학습했고 약 5.65분이 걸렸다. Early Stopping 설정에 따라 개선이 없으면 최대 Epoch 전에 중단될 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Unsloth | QLoRA | SFTTrainer |
| --- | --- | --- | --- |
| 의미 | Fine-Tuning 최적화 Library | 저메모리 학습 방법 | 지도 Fine-Tuning Trainer |
| 역할 | Model Load·계산 최적화 | Quantized Base + LoRA | Dataset·학습 Loop 관리 |
| 관계 | QLoRA와 Trainer를 연결해 사용 가능 | Unsloth에서 설정 | TRL에서 제공 |

Unsloth 자체가 Fine-Tuning Dataset이나 Model은 아니다. 기존 Model과 학습 방식을 더 효율적으로 실행하도록 돕는 도구이다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- `FastModel.from_pretrained()`로 Model과 Tokenizer를 Load한다.
- `get_peft_model()`로 Adapter 대상 Layer를 설정한다.
- SFTTrainer에 Train·Validation Dataset을 전달한다.
- 학습 후 Adapter를 저장하거나 Base Model과 Merge할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `FastModel.from_pretrained()` | 최적화된 Model Load |
| `FastModel.get_peft_model()` | LoRA Adapter 적용 |
| `SFTTrainer(...)` | SFT 학습 구성 |
| `save_pretrained_merged()` | Adapter와 Base Model Merge 저장 |

### ⭐ 한 줄 정리

> **Unsloth는 Quantized Model과 LoRA·SFT 학습을 GPU Memory와 속도 측면에서 효율적으로 실행하도록 돕는다.**

### 🔖 복습할 내용

- [ ] Unsloth와 QLoRA의 역할 구분하기
- [ ] Model Load와 Adapter 적용 순서 설명하기
- [ ] 학습 후 Adapter 저장과 Merge 비교하기
