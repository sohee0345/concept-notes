---
source:
  - "[[02 정리노트/week14/day61_11.05]]"
---

# LLM 평가

## 1. 개념

LLM 평가는 Model이 생성한 답변의 정확성, 관련성, 근거 충실성, 자연스러움과 서비스 적합성을 여러 방법으로 측정하는 과정이다.

> **핵심:** Training Loss나 하나의 자동 지표만으로 결론 내리지 않고 Base Model과 동일 조건에서 정량·LLM Judge·Human 평가를 함께 수행한다.

---

## 2. 쉽게 이해하기

시험 점수, 전문가 채점과 실제 사용자 평가를 함께 사용해 Model의 품질을 여러 각도에서 확인하는 것과 같다.

```text
동일한 평가 질문
  ├─ Base Model 답변
  └─ Fine-Tuned Model 답변
           ↓
정량 지표 + LLM Judge + Human Blind Test
           ↓
품질·지연·비용 비교
```

---

## 3. 사용 방법

평가 Dataset과 생성 조건을 고정한 뒤 두 Model의 답변을 수집한다. Reference Answer와 Context가 필요한 지표에는 해당 정보를 함께 제공한다.

- BLEU·ROUGE → Reference와 표현 중복 비교
- Perplexity → 평가 Text에 대한 예측 난이도 측정
- LLM-as-a-Judge → Criteria에 따라 의미적 품질 평가
- Human Evaluation → 자연스러움과 실질적 유용성 판단
- Benchmark → 표준화된 Dataset과 절차로 비교

---

## 4. 예제

```text
평가 질문과 Reference 준비
  ↓
Base Model과 Fine-Tuned Model에서 답변 생성
  ↓
Model 이름을 숨기고 답변 순서 무작위화
  ↓
관련성·정확성·유용성을 같은 기준으로 채점
  ↓
자동 지표와 Human 결과 함께 분석
```

실습에서는 Base Model의 PPL이 약 23, Fine-Tuned Model의 PPL이 약 6으로 감소했다. 이는 해당 평가 Text 예측이 개선됐다는 의미이지만 모든 답변 품질이 향상됐다는 증거는 아니다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 정량 지표 | LLM-as-a-Judge | Human Evaluation |
| --- | --- | --- | --- |
| 장점 | 빠르고 반복 가능 | 의미 기준 자동화 | 실제 유용성과 자연스러움 판단 |
| 한계 | 의미를 놓칠 수 있음 | Judge 편향·Prompt 영향 | 시간·비용과 평가자 편향 |
| 활용 | 대량 비교 | Domain Criteria 평가 | 최종 품질 검증 |

LLM Judge의 점수도 Ground Truth가 아니다. 평가 Prompt, Judge Model과 입력 순서에 따른 변화를 확인한다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Base와 Fine-Tuned Model을 동일 조건에서 비교한다.
- 답변 품질과 함께 지연 시간·비용도 측정할 수 있다.
- Blind Test로 Model 이름에 따른 기대 편향을 줄인다.
- Domain마다 좋은 답변의 Criteria를 명확히 정의한다.

### ⭐ 한 줄 정리

> **LLM 평가는 여러 정량·정성 방법을 조합해 Model 변화가 실제 서비스 품질을 개선했는지 검증한다.**

### 🔖 복습할 내용

- [ ] BLEU·ROUGE와 의미 평가의 차이 설명하기
- [ ] LLM Judge의 한계 정리하기
- [ ] Base와 Fine-Tuned Model A/B Test 설계하기
