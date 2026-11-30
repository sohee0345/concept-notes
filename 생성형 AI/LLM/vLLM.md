---
source:
  - "[[02 정리노트/week14/day59_11.03]]"
---

# vLLM

## 1. 개념

vLLM은 여러 LLM 추론 요청을 높은 처리량과 효율적인 Memory 사용으로 처리하기 위한 Serving Engine이다.

> **핵심:** Continuous Batching과 효율적인 KV Cache 관리로 동시 요청 처리에서 GPU 활용도를 높인다.

---

## 2. 쉽게 이해하기

여러 손님의 주문을 하나의 고정된 묶음으로 끝까지 처리하는 대신, 먼저 끝난 자리에 새 주문을 계속 넣어 조리 장비를 쉬지 않게 사용하는 방식과 비슷하다.

```text
여러 추론 요청
  ↓
Continuous Batching
  ↓
PagedAttention으로 KV Cache 관리
  ↓
GPU에서 Token 생성
  ↓
각 요청에 결과 반환
```

---

## 3. 사용 방법

vLLM은 학습된 Model을 추론 Server로 배포하고 여러 Client 요청을 동시에 처리해야 할 때 사용한다. Model이 지원되는지, 필요한 GPU Memory가 충분한지와 최대 Context 길이·동시 요청량을 먼저 확인한다.

- Continuous Batching → 처리 중인 Batch에 새 요청을 동적으로 추가
- KV Cache → 이전 Token의 Attention 계산 결과를 재사용
- PagedAttention → KV Cache를 Page 단위로 효율적으로 배치
- Throughput → 일정 시간 동안 처리하는 Token이나 요청 수

---

## 4. 예제

```text
요청 A·B·C를 함께 처리
  ↓
요청 B가 먼저 완료
  ↓
빈 자리에 요청 D를 즉시 추가
  ↓
A·C·D를 계속 처리
```

이러한 흐름은 고정 Batch가 모두 끝날 때까지 기다리는 것보다 GPU가 처리할 작업을 지속적으로 유지하는 데 도움이 된다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Ollama | vLLM |
| --- | --- | --- |
| 목적 | 간편한 Model 실행·관리 | 고성능 LLM Serving |
| 강점 | 설치와 Local 테스트가 쉬움 | 높은 처리량과 동시 요청 처리 |
| 주요 환경 | 개인 개발·간단한 서비스 | 다수 요청을 받는 추론 Server |
| 최적화 초점 | 편리한 Model 실행 | Batching과 KV Cache 효율 |

vLLM을 사용한다고 모든 상황에서 응답 시간이 짧아지는 것은 아니다. Model, GPU, 요청 길이, 동시성 설정과 Network 환경에 따라 성능이 달라진다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Continuous Batching은 완료된 요청 자리에 새 요청을 추가한다.
- KV Cache는 이전 Attention 계산 결과를 재사용한다.
- PagedAttention은 KV Cache Memory의 낭비를 줄인다.
- Throughput과 개별 요청 Latency는 함께 측정해야 한다.

### ⭐ 한 줄 정리

> **vLLM은 동적 Batching과 효율적인 KV Cache 관리로 여러 LLM 추론 요청의 처리량을 높이는 Serving Engine이다.**

### 🔖 복습할 내용

- [ ] Continuous Batching의 동작 설명하기
- [ ] KV Cache와 PagedAttention의 관계 설명하기
- [ ] Ollama와 vLLM의 사용 목적 비교하기
