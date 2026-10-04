---
source:
  - "[[02 정리노트/week09/day38_10.01]]"
---

# Ray Tune

## 1. 개념

Ray Tune은 서로 다른 하이퍼파라미터 설정의 학습 작업을 여러 trial로 실행하고 결과를 비교하는 실험 관리 도구다. 스케줄러와 체크포인트를 함께 사용해 계산 자원을 효율적으로 배분하고 중단된 학습을 이어갈 수 있다.

> **핵심:** Ray Tune은 탐색 공간에서 여러 trial을 실행하고 검증 지표를 기준으로 좋은 설정을 선택한다.

---

## 2. 쉽게 이해하기

여러 연구자가 서로 다른 설정으로 동시에 실험하고, 중간 성적이 낮은 실험은 일찍 멈춘 뒤 유망한 실험에 자원을 집중하는 것과 같다.

```text
탐색 공간 정의
  ↓
여러 trial 실행·지표 보고
  ↓ ASHA가 성능 낮은 trial 중단
최적 trial과 체크포인트 선택
```

---

## 3. 사용 방법

```python
config = {
    "embedding_dim": tune.choice([64, 128, 256, 512]),
    "lr": tune.loguniform(1e-4, 1e-1),
    "batch_size": tune.choice([16, 32, 64, 128]),
}

scheduler = ASHAScheduler(
    metric="loss",
    mode="min",
    max_t=5,
    grace_period=1,
    reduction_factor=2,
)
```

- `tune.choice()` → 후보 값 중 하나를 선택한다.
- `tune.loguniform()` → 로그 스케일의 연속 범위에서 값을 선택한다.
- `metric`, `mode` → 비교할 지표와 좋은 방향을 지정한다.

---

## 4. 예제

```python
result = tune.run(
    train_by_ray,
    config=config,
    num_samples=12,
    scheduler=scheduler,
    resources_per_trial={"cpu": 6, "gpu": 0},
)

best_trial = result.get_best_trial("loss", "min", "last")
print(best_trial.config)
```

실습 실행에서 선택된 설정:

```text
{'embedding_dim': 64,
 'lr': 0.0006844129600502225,
 'batch_size': 64}
```

이 결과는 해당 데이터와 실행에서 얻은 값이며 다른 실행의 최적값을 보장하지 않는다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 탐색 알고리즘 | 스케줄러 |
| --- | --- | --- |
| 역할 | 시험할 설정을 선택 | 실행 중인 trial의 지속·중단 결정 |
| 실습 예 | `choice`, `loguniform`로 설정 샘플링 | ASHA |
| 판단 시점 | trial 시작 전 | 중간 결과 보고 후 |

---

## 🟦 핵심 정리

### 💡 주요 개념

Ray Tune은 trial 단위로 설정, 지표, 자원, 체크포인트를 관리하며 ASHA는 중간 검증 결과가 낮은 trial을 조기에 중단한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `tune.choice(...)` | 범주형 후보 정의 |
| `tune.loguniform(...)` | 로그 균등 범위 정의 |
| `ASHAScheduler(...)` | 조기 중단 스케줄러 생성 |
| `tune.report(...)` | 지표와 체크포인트 보고 |
| `get_best_trial(...)` | 최적 trial 선택 |

### ⭐ 한 줄 정리

> **Ray Tune은 여러 하이퍼파라미터 trial을 관리하고 검증 성능에 따라 효율적으로 비교한다.**

### 🔖 복습할 내용

- [ ] trial과 탐색 공간의 의미 설명하기
- [ ] ASHA가 trial을 중단하는 이유 설명하기
- [ ] 검증 지표와 테스트 지표의 역할 구분하기
