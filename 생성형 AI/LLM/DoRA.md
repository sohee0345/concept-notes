---
source:
  - "[[02 정리노트/week14/day61_11.05]]"
---

# DoRA

## 1. 개념

DoRA(Weight-Decomposed Low-Rank Adaptation)는 Weight의 Magnitude와 Direction을 분리하여 조정하는 Parameter-Efficient Fine-Tuning 방식이다.

> **핵심:** LoRA의 Low-Rank Direction Update에 Magnitude 학습을 분리해 추가한다.

---

## 2. 쉽게 이해하기

화살표를 바꿀 때 길이와 방향을 한꺼번에 다루지 않고 각각 나누어 조정하는 방식과 비슷하다.

```text
Weight
  ├─ Magnitude: 크기
  └─ Direction: 방향

Direction → Low-Rank Adapter로 조정
Magnitude → 별도 Parameter로 학습
```

---

## 3. 사용 방법

```yaml
top.finetuning_type: lora

train.lora_rank: 16
train.lora_alpha: 32
train.lora_dropout: 0.05
train.use_dora: true
```

- `finetuning_type: lora` → LoRA 계열 Adapter 학습 사용
- `lora_rank` → Low-Rank Adapter 크기
- `lora_alpha` → Adapter Update Scale
- `use_dora: true` → Magnitude·Direction 분해 활성화

---

## 4. 예제

```text
Base Model: Qwen/Qwen2.5-3B
Dataset: illnesses_dataset
Fine-Tuning: LoRA + DoRA
Rank: 16
Alpha: 32
Dropout: 0.05
Epoch: 3
```

같은 Base Model과 Dataset으로 LoRA와 DoRA를 각각 학습하고 동일 평가 질문과 지표를 사용해 비교해야 DoRA의 효과를 판단할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | LoRA | QLoRA | DoRA |
| --- | --- | --- | --- |
| 핵심 | Low-Rank Adapter | Quantized Base + LoRA | Magnitude·Direction 분리 |
| Base Model | Freeze | Quantize 후 Freeze | 일반적으로 Freeze |
| 목적 | Parameter 절감 | Memory 추가 절감 | Weight Update 표현 확장 |
| 추가 비용 | 상대적으로 적음 | Quantization 처리 | Magnitude 학습 추가 |

QLoRA와 DoRA는 서로 완전히 배타적인 개념이 아니다. QLoRA는 Base Model의 Quantization에, DoRA는 Adapter Update 구조에 초점을 둔다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Weight를 Magnitude와 Direction으로 분해한다.
- Direction은 Low-Rank Adapter로 조정한다.
- Magnitude Parameter가 추가로 학습된다.
- 실제 효과는 LoRA와 같은 조건에서 평가한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `train.use_dora: true` | DoRA 활성화 |
| `train.lora_rank` | Adapter Rank 설정 |
| `train.lora_alpha` | Adapter Scale 설정 |
| `train.lora_dropout` | Adapter Dropout 설정 |

### ⭐ 한 줄 정리

> **DoRA는 Weight의 크기와 방향을 분리해 LoRA보다 Weight 변화를 세분화하여 학습한다.**

### 🔖 복습할 내용

- [ ] Magnitude와 Direction 설명하기
- [ ] LoRA와 DoRA의 학습 구조 비교하기
- [ ] QLoRA와 DoRA가 다루는 축 구분하기
