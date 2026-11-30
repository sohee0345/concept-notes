---
source:
  - "[[02 정리노트/week14/day61_11.05]]"
---

# LLaMA-Factory

## 1. 개념

LLaMA-Factory는 여러 LLM과 Fine-Tuning 방식을 WebUI, CLI와 설정 파일로 구성할 수 있는 Fine-Tuning Framework이다.

> **핵심:** Model·Dataset·학습 방식을 설정으로 관리하고 반복 가능한 Fine-Tuning 실험을 구성한다.

---

## 2. 쉽게 이해하기

Fine-Tuning에 필요한 Model, Dataset과 Hyperparameter를 한 화면과 설정 파일에서 조립하는 실험 관리 도구와 같다.

```text
Model과 Dataset 등록
  ↓
YAML 설정 Load
  ↓
WebUI에서 Parameter 확인
  ↓
Fine-Tuning 실행
  ↓
Adapter 저장·Merge·배포
```

---

## 3. 사용 방법

```dockerfile
FROM hiyouga/llamafactory:0.9.4

WORKDIR /app/LLaMA-Factory

COPY dataset_info.json \
    /app/LLaMA-Factory/data/dataset_info.json
COPY training_args.yaml \
    /app/LLaMA-Factory/llamaboard_config/training_args.yaml

EXPOSE 7860

COPY start.sh /app/start.sh
ENTRYPOINT ["/app/start.sh"]
```

- `dataset_info.json` → 외부 Dataset과 Prompt·Response Column 등록
- `training_args.yaml` → Model과 학습 Hyperparameter 기록
- WebUI → 설정 Load·검토와 학습 실행
- Output Directory → Adapter와 Checkpoint 저장

---

## 4. 예제

```yaml
top.model_path: Qwen/Qwen2.5-3B
top.finetuning_type: lora
top.template: qwen

train.training_stage: Supervised Fine-Tuning
train.dataset:
  - illnesses_dataset
train.learning_rate: "5e-5"
train.num_train_epochs: "3.0"
train.batch_size: 2
train.gradient_accumulation_steps: 8
train.val_size: 0.1
train.lora_rank: 16
train.lora_alpha: 32
train.use_dora: true
```

실습에서는 Qwen2.5 3B와 질병 질문·답변 Dataset을 사용하고 LoRA Fine-Tuning에 DoRA를 활성화했다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Unsloth | LLaMA-Factory |
| --- | --- | --- |
| 중심 | Memory·속도 최적화 | 다양한 Fine-Tuning Workflow 통합 |
| 인터페이스 | Python·Notebook | WebUI·CLI·YAML |
| 설정 | 코드 중심 | 설정 파일과 GUI 중심 |
| 공통점 | PEFT·SFT 생태계 활용 | PEFT·SFT 생태계 활용 |

어떤 도구를 사용하더라도 Model, Dataset과 실제 Hyperparameter를 기록하고 동일 평가 기준으로 결과를 검증해야 한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Dataset Column을 LLaMA-Factory 형식에 연결한다.
- YAML로 학습 설정을 저장해 실험을 재현한다.
- GUI에서 Load한 값과 실제 실행 설정이 같은지 확인한다.
- Adapter와 Base Model Merge·배포 과정을 분리한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `llamafactory-cli webui` | LLaMA-Factory WebUI 실행 |
| `top.model_path` | Hugging Face Base Model 지정 |
| `train.dataset` | 학습 Dataset 지정 |
| `train.use_dora` | DoRA 활성화 여부 |

### ⭐ 한 줄 정리

> **LLaMA-Factory는 다양한 LLM Fine-Tuning을 WebUI와 재사용 가능한 설정 파일로 구성한다.**

### 🔖 복습할 내용

- [ ] Dataset 등록 파일의 역할 설명하기
- [ ] YAML 설정을 WebUI에 불러오는 흐름 정리하기
- [ ] Unsloth과 LLaMA-Factory 비교하기
