---
source:
  - "[[02 정리노트/week14/day58_11.02]]"
---

# RunPod

## 1. 개념

RunPod은 GPU와 CPU 자원을 필요한 시간만큼 임대하여 Model 실행, 학습과 데이터 처리를 수행할 수 있는 Cloud Computing 서비스이다.

> **핵심:** GPU 성능뿐 아니라 VRAM, Storage, Region과 실행 후 남는 비용까지 함께 확인한다.

---

## 2. 쉽게 이해하기

고성능 GPU가 장착된 원격 컴퓨터를 필요한 기간 동안 빌려 사용하는 방식이다.

```text
GPU·VRAM·Template 선택
  ↓
Pod 생성
  ↓
JupyterLab / Web Terminal / SSH 접속
  ↓
Model 실행
  ↓
Pod와 Storage 정리
```

---

## 3. 사용 방법

Pod를 만들 때 실행할 Model과 작업에 맞는 GPU, VRAM, CPU, RAM과 Storage를 선택한다. 생성된 Pod에는 Browser 기반 JupyterLab이나 Web Terminal로 접속하거나 SSH Key를 등록해 원격 Terminal에서 접속할 수 있다.

- GPU·VRAM → Model Weight와 계산에 필요한 자원
- CPU·RAM → 전처리와 일반 프로그램 실행 자원
- Storage → Model, Dataset와 결과 파일 보관
- Region → Network 지연과 자원 가용성
- Template → 미리 구성된 Container 실행 환경

Pod에 접속한 뒤 PyTorch에서 CUDA 사용 가능 여부를 확인해 GPU가 정상적으로 연결됐는지 점검한다.

---

## 4. 예제

```text
Embedding Model을 로컬에서 실행하기 어려움
  ↓
필요한 VRAM을 기준으로 RunPod GPU 선택
  ↓
Pod와 Storage 생성
  ↓
JupyterLab 또는 SSH로 접속
  ↓
Model과 Dataset 준비 후 실행
  ↓
결과 저장 후 Pod·Storage 비용 확인
```

Cloud GPU를 선택할 때 Model Parameter 수와 VRAM 요구량을 혼동하지 않는다. 정밀도, Batch Size와 실행 방식에 따라 실제 Memory 사용량이 달라질 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Local GPU | RunPod Cloud GPU |
| --- | --- | --- |
| 자원 확보 | GPU 직접 구매 | 필요한 시간만 임대 |
| 초기 비용 | Hardware 구매 비용 | 초기 Hardware 구매 불필요 |
| 운영 | 직접 환경과 장비 관리 | 원격 Pod와 Storage 관리 |
| 비용 | 전기·유지보수 | 실행 시간·Storage 비용 |

| 상태 | 의미 |
| --- | --- |
| Running | Compute 자원이 실행 중이며 비용 발생 |
| Stop | Compute는 중지하지만 Storage 비용이 남을 수 있음 |
| Terminate | Pod를 삭제하고 관련 자원을 정리 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Pod는 GPU·CPU가 포함된 원격 실행 환경이다.
- VRAM은 GPU에서 Model과 연산 데이터를 처리하는 Memory다.
- SSH Key를 사용하면 외부 Terminal에서 Pod에 접속할 수 있다.
- Stop 후에도 별도 Storage 비용이 남을 수 있다.

### ⭐ 한 줄 정리

> **RunPod은 필요한 GPU 자원을 원격으로 임대해 Model을 실행하고 사용 후 Compute와 Storage 비용을 관리하는 서비스이다.**

### 🔖 복습할 내용

- [ ] GPU와 VRAM의 역할 구분하기
- [ ] Pod 접속 방식 비교하기
- [ ] Stop과 Terminate 이후 남는 비용 확인하기
