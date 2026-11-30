---
source:
  - "[[02 정리노트/week14/day59_11.03]]"
---

# RunPod Storage

## 1. 개념

RunPod Storage는 Pod의 실행 환경, 개발 파일, Dataset과 Model을 저장하는 공간이다. Storage 종류마다 Pod를 Stop하거나 Terminate했을 때 데이터가 유지되는 범위가 다르다.

> **핵심:** 중요한 데이터는 Compute와 수명이 분리된 Storage에 저장하고 Pod 삭제 후 남는 Storage 비용도 확인한다.

---

## 2. 쉽게 이해하기

Pod가 작업자라면 Storage는 작업 결과를 보관하는 공간이다. 작업자를 교체해도 독립된 창고에 저장한 데이터는 새 작업자가 다시 사용할 수 있다.

```text
GPU Pod에서 Model 생성
  ↓
Network Volume에 저장
  ↓
기존 Pod 삭제
  ↓
새 Pod에 Volume 연결
  ↓
기존 Model 재사용
```

---

## 3. 사용 방법

- Container Disk → Container 실행 중 필요한 임시 파일에 사용
- Volume Disk → Pod의 `/workspace` 같은 개발 경로에 사용
- Network Volume → Pod와 별도로 보존할 Model·Dataset에 사용
- Global Volume → 여러 위치의 Pod에서 재사용할 데이터에 사용

데이터를 저장하기 전에 Pod의 Stop·Terminate 동작과 Storage 삭제 정책을 확인한다. 독립 Volume은 Pod가 없어져도 남을 수 있으므로 별도로 정리한다.

---

## 4. 예제

```text
학습 Dataset과 Model Weight 준비
  ↓
Container 임시 영역이 아닌 Volume에 저장
  ↓
Pod Stop 후 파일 유지 확인
  ↓
Pod 교체가 필요하면 Network Volume 재연결
  ↓
실습 종료 후 남은 Volume과 비용 확인
```

실습에서는 Container 영역의 파일은 유지되지 않을 수 있고 `/workspace`에 연결된 Volume의 파일은 Pod Stop 후 다시 사용할 수 있음을 확인했다.

---

## 5. 헷갈리는 개념 비교

| 구분 | Container Disk | Volume Disk | Network·Global Volume |
| --- | --- | --- | --- |
| 수명 | Container에 강하게 의존 | Pod와 연결 | Pod와 별도로 관리 가능 |
| 활용 | 임시 실행 파일 | 개발 파일·학습 데이터 | 장기 Model·Dataset |
| Pod 교체 | 데이터 손실 가능 | 연결 정책 확인 필요 | 새 Pod에 다시 연결 가능 |
| 비용 | Pod 구성에 포함 | Pod 설정에 영향 | 별도 비용이 남을 수 있음 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Compute와 Storage는 서로 다른 수명을 가질 수 있다.
- `/workspace`가 어떤 Volume에 연결됐는지 확인한다.
- Pod Stop과 Terminate가 Storage에 미치는 영향은 다르다.
- 독립 Volume은 Pod 삭제 후에도 비용이 발생할 수 있다.

### ⭐ 한 줄 정리

> **RunPod Storage는 데이터의 중요도와 재사용 기간에 맞춰 Pod 종속 영역과 독립 Volume을 구분해 사용한다.**

### 🔖 복습할 내용

- [ ] Storage 종류별 데이터 수명 비교하기
- [ ] Compute와 Storage를 분리하는 이유 설명하기
- [ ] 실습 종료 후 남은 Volume과 비용 확인하기
