---
source:
  - "[[02 정리노트/week15/day67_11.13]]"
---

# AWS VPC

## 1. 개념

AWS VPC(Virtual Private Cloud)는 AWS 계정 안에서 IP 주소 범위, Subnet과 Routing을 구성할 수 있는 논리적으로 격리된 가상 네트워크다.

> **핵심:** VPC는 클라우드 자원이 통신할 네트워크 범위를 만들고, Subnet과 Route Table로 외부·내부 통신 경로를 나눈다.

---

## 2. 쉽게 이해하기

VPC를 하나의 회사 건물로 보면 Subnet은 용도별로 나눈 구역이고, Route Table은 각 구역에서 어느 출입구와 경로를 사용할지 정한 안내판과 같다.

```text
AWS VPC
 ├── Public Subnet
 │    └── 외부 요청을 받는 자원
 └── Private Subnet
      └── 내부 서비스와 데이터 자원
```

---

## 3. 사용 방법

1. VPC의 CIDR 주소 범위를 정한다.
2. 가용 영역과 역할에 따라 Subnet을 나눈다.
3. Public Subnet의 Route Table에 Internet Gateway 경로를 구성한다.
4. 외부에 공개하지 않을 자원은 Private Subnet에 배치한다.
5. Security Group과 접근 권한을 최소 범위로 설정한다.
6. Tag로 환경, 역할, 소유 팀과 비용 분류를 관리한다.

---

## 4. 예제

외부 요청을 받아야 하는 자원은 Public Subnet에, 내부 통신만 필요한 서비스와 데이터 자원은 Private Subnet에 배치할 수 있다. 외부 접근이 필요한 범위와 내부에서만 사용할 범위를 나누는 구조다.

| 자원 성격 | 배치 예시 | 이유 |
| --- | --- | --- |
| 외부 접근이 필요한 자원 | Public Subnet | 인터넷 요청을 받을 경로 필요 |
| 내부 서비스 자원 | Private Subnet | 직접 외부 노출 제한 |
| 내부 데이터 자원 | Private Subnet | 내부 통신과 접근 권한 중심으로 관리 |

---

## 5. 헷갈리는 개념 비교

| 구분 | Public Subnet | Private Subnet |
| --- | --- | --- |
| Internet Gateway 경로 | Route Table에 구성 | 직접 경로 없음 |
| 주요 역할 | 외부 요청을 받는 자원 | 내부 서비스와 데이터 자원 |
| 외부 통신 | 공개 주소와 보안 설정에 따라 가능 | 필요 시 별도 Outbound 경로 설계 |

Public Subnet과 Private Subnet은 단순히 Instance에 Public IP가 있는지로 결정되지 않는다. 핵심은 해당 Subnet의 Route Table이 Internet Gateway로 향하는 경로를 가지는지다.

---

## 🟦 핵심 정리

### 💡 주요 개념

VPC는 AWS 자원의 네트워크 경계를 만들고, Subnet과 Routing으로 외부에 공개할 자원과 내부에서만 사용할 자원을 분리한다.

### ⭐ 한 줄 정리

> **AWS VPC는 클라우드 자원의 주소 범위와 통신 경로를 분리·통제하는 가상 네트워크다.**

### 🔖 복습할 내용

- [ ] VPC와 Subnet의 관계 설명하기
- [ ] Public·Private Subnet의 Routing 차이 비교하기
- [ ] Public IP만으로 Public Subnet 여부를 판단할 수 없는 이유 설명하기
