---
source:
  - "[[02 정리노트/week11/day43_10.12]]"
---

# Diffusion Model

## 1. 개념

Diffusion Model은 랜덤 노이즈에서 시작해 여러 단계에 걸쳐 노이즈를 제거하면서 데이터를 생성하는 모델이다. 이미지 생성에서는 신경망이 제거할 노이즈를 예측하고 Scheduler가 다음 샘플을 계산한다.

> **핵심:** 생성 과정은 현재 샘플의 노이즈 예측과 Scheduler의 샘플 갱신을 반복한다.

---

## 2. 쉽게 이해하기

화면 전체가 잡음인 상태에서 모델이 불필요한 잡음을 조금씩 지워 최종 그림을 드러내는 과정과 같다.

```text
랜덤 노이즈
  ↓ 노이즈 예측
조금 덜 noisy한 샘플
  ↓ 반복
생성 이미지
```

---

## 3. 사용 방법

```python
from diffusers import DiffusionPipeline

pipe = DiffusionPipeline.from_pretrained(
    "runwayml/stable-diffusion-v1-5"
).to("cuda")

image = pipe(
    "An image of a squirrel in Picasso style"
).images[0]
```

- Text Encoder → 프롬프트를 조건 벡터로 만든다.
- UNet → 현재 샘플에서 제거할 노이즈를 예측한다.
- Scheduler → 타임스텝과 다음 샘플 계산을 관리한다.
- VAE Decoder → 잠재 표현을 이미지로 복원한다.

---

## 4. 예제

```python
import torch
from diffusers import DDPMScheduler, UNet2DModel

repo_id = "google/ddpm-cat-256"
model = UNet2DModel.from_pretrained(repo_id).to("cuda")
scheduler = DDPMScheduler.from_pretrained(repo_id)
scheduler.set_timesteps(50)

sample = torch.randn(
    1,
    model.config.in_channels,
    model.config.sample_size,
    model.config.sample_size,
    device="cuda",
)

for timestep in scheduler.timesteps:
    with torch.no_grad():
        residual = model(sample, timestep).sample
    sample = scheduler.step(
        residual,
        timestep,
        sample,
    ).prev_sample
```

모든 타임스텝을 순회한 `sample`은 이미지 범위로 후처리한 뒤 PIL 이미지로 변환한다.

---

## 5. 헷갈리는 개념 비교

| 구분 | UNet | Scheduler |
| --- | --- | --- |
| 역할 | 제거할 노이즈 예측 | 타임스텝과 샘플 갱신 계산 |
| 학습 파라미터 | 있음 | 일반적으로 정해진 계산 규칙 |
| 입력 | 현재 샘플과 timestep | 모델 출력·timestep·현재 샘플 |

훈련 타임스텝 수와 추론 단계 수는 같은 의미가 아니다. 추론 단계 수를 줄이면 생성은 빨라지지만 결과 품질에 영향을 줄 수 있다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| denoising | 샘플에서 노이즈를 단계적으로 제거하는 과정 |
| residual | 모델이 예측한 제거 대상 노이즈 |
| timestep | 현재 노이즈 단계 |
| Pipeline | 모델·Scheduler·전후처리의 묶음 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `DiffusionPipeline.from_pretrained(...)` | 생성 파이프라인 로드 |
| `UNet2DModel.from_pretrained(...)` | 노이즈 예측 모델 로드 |
| `scheduler.set_timesteps(...)` | 추론 단계 설정 |
| `scheduler.step(...)` | 한 단계 이전 샘플 계산 |

### ⭐ 한 줄 정리

> **Diffusion Model은 신경망의 노이즈 예측과 Scheduler의 갱신을 반복해 랜덤 노이즈를 데이터로 변환한다.**

### 🔖 복습할 내용

- [ ] UNet과 Scheduler의 역할 비교하기
- [ ] 노이즈 제거 루프의 실행 순서 설명하기
- [ ] Pipeline 사용과 구성 요소 직접 사용 비교하기
