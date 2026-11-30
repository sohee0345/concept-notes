---
source:
  - "[[02 정리노트/week16/day70_11.18]]"
---

# EC2와 Lambda

## 1. 개념

EC2는 AWS에서 Virtual Server Instance를 실행하는 Service이고, Lambda는 Event가 발생했을 때 Function을 실행하는 Serverless Computing Service다. 지속적으로 실행되는 Application과 Event 중심 작업을 분리할 때 두 Service의 차이를 이해해야 한다.

> **핵심:** 계속 실행되어야 하는 Service는 EC2, Event에 따라 짧게 수행하는 작업은 Lambda가 적합할 수 있다.

---

## 2. 쉽게 이해하기

EC2는 항상 사용할 수 있도록 마련한 작업실, Lambda는 호출이나 Event가 있을 때 필요한 작업만 수행하는 담당자에 비유할 수 있다.

```text
사용자 Request
  ↓
EC2 Web Application
  ↓ Event 발생
Lambda Function
  ↓
수집·변환·알림 등 후속 처리
```

Serverless는 Server가 없다는 뜻이 아니라 실행 기반의 준비와 관리를 Cloud Service에 맡기고 Function Code와 설정에 집중하는 방식이다.

---

## 3. 사용 방법

- `EC2` → Web Application처럼 지속적으로 실행되는 Program 배치
- `Lambda` → 파일 저장, 일정, Message 등 Event에 따른 작업 처리
- `Trigger` → Event와 Lambda Function 연결
- `Lambda Layer` → 여러 Function에서 사용하는 공통 Library와 Code 공유

Service를 선택할 때는 실행 시간, 호출 빈도, 필요한 자원, 운영 책임과 비용을 함께 비교한다.

---

## 4. 예제

```text
Web Application은 EC2에서 계속 실행
  ↓ 사용자가 파일 업로드
S3 Object 생성 Event
  ↓ Trigger
Lambda가 파일 검증·변환
  ↓
결과 저장 또는 알림 전송
```

공통 검증 Library를 여러 Lambda가 사용한다면 Function별 처리 Logic과 분리하여 Lambda Layer로 관리할 수 있다.

---

## 5. 헷갈리는 개념 비교

| 구분 | EC2 | Lambda |
| --- | --- | --- |
| 실행 형태 | Virtual Server Instance | Event 기반 Function |
| 적합한 작업 | 지속 실행 Service | Event 중심 후속 작업 |
| 관리 초점 | OS와 실행 환경 포함 | Function Code와 설정 중심 |

| 구분 | Trigger | Lambda Layer |
| --- | --- | --- |
| 역할 | Function 실행 조건 연결 | 공통 Library·Code 공유 |
| 대상 | Event와 Function | 여러 Function의 공통 의존성 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- EC2는 지속 실행 Program을 배치할 수 있는 Virtual Server다.
- Lambda는 Event에 따라 Function을 실행한다.
- Trigger는 Event와 Lambda를 연결한다.
- Lambda Layer는 공통 의존성을 Function Logic과 분리한다.

### ⭐ 한 줄 정리

> **EC2는 지속 실행 환경을 제공하고 Lambda는 Trigger에 따라 후속 작업을 수행하도록 역할을 나눌 수 있다.**

### 🔖 복습할 내용

- [ ] EC2와 Lambda의 실행 방식 비교하기
- [ ] Trigger의 역할 설명하기
- [ ] Lambda Layer로 공통 Code를 분리하는 이유 설명하기
