---
source:
  - "[[02 정리노트/week14/day60_11.04]]"
---

# PEFT

## 1. 개념

PEFT(Parameter-Efficient Fine-Tuning)는 사전학습 Model의 전체 Weight를 업데이트하지 않고 일부 Parameter나 작은 Adapter만 학습하여 Memory와 연산 비용을 줄이는 Fine-Tuning 방식이다.

> **핵심:** Base Model의 지식을 유지하면서 적은 수의 추가 Parameter를 학습해 특정 작업에 적응시킨다.

---

## 2. 쉽게 이해하기

큰 교과서 전체를 다시 쓰는 대신 필요한 분야의 작은 보충 자료만 추가하는 방식과 비슷하다.

```text
Pre-trained Base Model
  ↓ Weight Freeze
작은 Adapter 추가
  ↓ Adapter만 학습
Domain Fine-Tuned Model
```

---

## 3. 사용 방법

```python
qlora_model = FastModel.get_peft_model(
    model,
    finetune_vision_layers=False,
    finetune_language_layers=True,
    finetune_attention_modules=True,
    finetune_mlp_modules=True,
    r=16,
    lora_alpha=16,
    lora_dropout=0,
    bias="none",
    random_state=3407,
)
```

- `r` → Adapter의 Low Rank 크기
- `lora_alpha` → Adapter Update의 Scale 조절
- `lora_dropout` → Adapter 경로에 적용하는 Dropout
- Target Module → Adapter를 적용할 Attention·MLP Layer

---

## 4. 예제

LoRA는 Base Weight $W$를 고정하고 Low-Rank Matrix의 곱 $BA$를 학습한다.

$$
W' = W + BA
$$

QLoRA는 Base Model을 4bit로 Load하고 Freeze한 뒤 LoRA Adapter만 학습한다.

```python
model, tokenizer = FastModel.from_pretrained(
    model_name="unsloth/gemma-3-1b-it",
    max_seq_length=8184,
    load_in_4bit=True,
    full_finetuning=False,
)
```

실습에서는 전체 약 10.13억 Parameter 중 약 1,304만 개, 즉 1.29%만 학습했다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Full Fine-Tuning | LoRA | QLoRA |
| --- | --- | --- | --- |
| 학습 대상 | 전체 Weight | LoRA Adapter | LoRA Adapter |
| Base Model | Update | Freeze | 4bit Quantize 후 Freeze |
| Memory 요구량 | 큼 | 감소 | 더 크게 감소 가능 |
| 배포 | 전체 Model | Base + Adapter | Quantized Base + Adapter |

Quantization은 Memory를 줄이지만 수치 정밀도에 영향을 줄 수 있다. 같은 Dataset과 평가 기준으로 품질을 비교해야 한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- LoRA는 Low-Rank Adapter만 학습한다.
- Rank가 커지면 표현력과 학습 Parameter가 함께 증가한다.
- QLoRA는 Quantized Base Model과 LoRA를 결합한다.
- NF4와 Double Quantization으로 Base Model Memory를 줄일 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `load_in_4bit=True` | Base Model을 4bit로 Load |
| `full_finetuning=False` | 전체 Weight 학습 비활성화 |
| `get_peft_model(...)` | LoRA Adapter 적용 |
| `r` | LoRA Rank 지정 |

### ⭐ 한 줄 정리

> **PEFT는 Base Model 전체 대신 작은 Adapter를 학습하고 QLoRA는 Quantization을 결합해 Memory를 더 절약한다.**

### 🔖 복습할 내용

- [ ] Full Fine-Tuning과 LoRA 비교하기
- [ ] QLoRA에서 학습되는 Parameter 설명하기
- [ ] Rank와 Memory·표현력 관계 설명하기
