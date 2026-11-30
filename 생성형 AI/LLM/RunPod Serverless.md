---
source:
  - "[[02 정리노트/week14/day59_11.03]]"
---

# RunPod Serverless

## 1. 개념

RunPod Serverless는 요청량에 따라 Worker를 실행해 Model 추론 Endpoint를 제공하는 방식이다. 사용자가 Pod를 계속 직접 관리하는 대신 Platform이 요청 처리에 필요한 실행 자원을 관리한다.

> **핵심:** Serverless는 요청이 있을 때 Worker를 사용해 추론하고, 응답 지연과 유휴 비용 사이의 균형을 조절한다.

---

## 2. 쉽게 이해하기

항상 켜 둔 전용 GPU Computer 대신 요청이 들어올 때 준비되는 추론 작업자를 사용하는 방식이다.

```text
Client 요청
  ↓
Serverless Endpoint
  ↓
Worker 준비
  ↓
Model 추론
  ↓
결과 반환
```

---

## 3. 사용 방법

Serverless 환경에는 Model과 추론 프로그램이 포함된 Docker Image를 배포한다. Endpoint가 요청을 받으면 Worker가 Image를 실행하고 Model을 Memory에 올린 뒤 결과를 반환한다.

- Endpoint → 외부 요청을 받는 주소
- Worker → 실제 추론 요청을 처리하는 실행 단위
- Docker Image → Worker의 Model과 실행 환경
- Worker 수 → 동시 처리량과 비용에 영향

---

## 4. 예제

```text
Ollama와 Model을 포함한 Docker Image 준비
  ↓
RunPod Serverless Endpoint 생성
  ↓
요청이 들어오면 Worker 시작
  ↓
Ollama에서 LLM 추론
  ↓
Endpoint가 답변 반환
```

실습에서는 준비된 Image를 이용해 Serverless 환경을 구성하고 간단한 질문에 대한 Model 응답이 반환되는 것을 확인했다.

---

## 5. 헷갈리는 개념 비교

| 구분 | RunPod Pod | RunPod Serverless |
| --- | --- | --- |
| 관리 | 사용자가 Instance를 직접 관리 | Platform이 Worker 실행 관리 |
| 적합한 작업 | 개발·학습·지속적 작업 | 요청 기반 추론 API |
| 비용 기준 | Pod 실행 시간 중심 | Worker 실행과 요청 처리 중심 |
| 초기 지연 | 실행 중이면 적음 | Worker가 없으면 Cold Start 가능 |

Cold Start는 Worker와 Container를 시작하고 Model을 Memory에 올리면서 발생하는 첫 요청 지연이다. 최소 Worker를 유지하면 지연을 줄일 수 있지만 유휴 비용이 늘 수 있다.

---

## 🟦 핵심 정리

### 💡 주요 개념

- Endpoint는 외부 추론 요청을 받는다.
- Worker는 Docker Image를 실행해 실제 요청을 처리한다.
- Model Load 시간이 Cold Start에 포함될 수 있다.
- 최소 Worker와 확장 설정은 지연 시간과 비용에 영향을 준다.

### ⭐ 한 줄 정리

> **RunPod Serverless는 요청에 따라 Worker를 실행해 Containerized Model의 추론 Endpoint를 제공한다.**

### 🔖 복습할 내용

- [ ] Pod와 Serverless의 사용 목적 비교하기
- [ ] Worker와 Endpoint의 역할 설명하기
- [ ] Cold Start와 유휴 비용의 Trade-off 설명하기
