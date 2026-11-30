---
source: []
---

# GitHub Organization과 Team

## 1. 개념

GitHub **Organization**은 여러 사용자가 저장소, 팀, 프로젝트를 공동으로 관리하는 공유 작업 공간이다. 개인 계정으로 참여하지만 저장소와 프로젝트 같은 자산은 특정 개인이 아니라 조직에 귀속된다.

**Team**은 Organization 구성원을 역할이나 업무 영역에 따라 묶은 그룹이다. 사람마다 저장소 권한을 반복해서 설정하는 대신 Team 단위로 권한을 부여하면 구성원 변경과 권한 관리가 쉬워진다.

> **핵심:** Organization은 팀의 자산을 소유하고, Team은 구성원과 저장소 권한을 묶어서 관리한다.

---

## 2. 쉽게 이해하기

Organization을 회사나 동아리의 공동 작업실이라고 생각하면 이해하기 쉽다. 작업실 안에는 여러 저장소와 프로젝트가 있고, Team은 프런트엔드·백엔드·문서처럼 역할별로 사람을 묶은 작업반에 해당한다.

```text
Organization
├── Team
│   ├── frontend
│   ├── backend
│   └── docs
├── Repository
└── Project
```

개인 저장소에서도 Collaborator를 초대해 협업할 수 있지만, 저장소가 많아지면 초대와 권한 설정을 저장소마다 반복해야 한다. Organization에서는 조직 구성원과 Team을 중심으로 여러 저장소의 권한을 일관되게 관리할 수 있다.

---

## 3. 사용 방법

```text
1. Organization 생성
2. 구성원 초대
3. 역할별 Team 생성
4. Team에 구성원 추가
5. Organization 소유 Repository 생성
6. Team에 필요한 Repository 권한 부여
```

- Organization 범위에서는 `Owner`와 `Member`를 구분한다.
- Team 범위에서는 `Maintainer`와 `Member`를 구분한다.
- Repository 범위에서는 `Read`, `Triage`, `Write`, `Maintain`, `Admin` 권한을 사용한다.
- 저장소를 만들 때 소유자가 개인 계정이 아니라 올바른 Organization인지 확인한다.
- 필요한 작업만 수행할 수 있도록 최소 권한을 부여하고, 가능하면 개인보다 Team 단위로 관리한다.

---

## 4. 예제

웹 프로젝트를 운영하는 조직은 다음과 같이 구성할 수 있다.

```text
Organization : example-org
Team         : web-team
Repository   : team-project

일반 개발자       → Organization Member + Repository Write
프로젝트 책임자   → Repository Maintain
저장소 관리자     → Repository Admin
조직 관리자       → Organization Owner
```

`web-team`에 `team-project`의 `Write` 권한을 부여하면 Team 구성원은 브랜치를 만들고 Push하거나 Pull Request를 검토할 수 있다. 조직 전체 설정이 필요하지 않은 개발자에게 `Owner`나 `Admin` 권한까지 줄 필요는 없다.

---

## 5. 헷갈리는 개념 비교

| 구분 | 개인 계정 | Organization |
| --- | --- | --- |
| 자산 소유 | 개인 | 팀 또는 조직 |
| 구성원 관리 | 저장소별 Collaborator | Organization Member와 Team |
| 권한 관리 | 저장소마다 개별 설정 | Team 단위로 여러 저장소에 설정 가능 |
| 적합한 상황 | 개인 학습, 소규모 실험 | 지속적인 팀 프로젝트 |

| 권한 범위 | 대표 역할 | 의미 |
| --- | --- | --- |
| Organization | Owner, Member | 조직 전체 관리 권한과 일반 구성원을 구분 |
| Team | Maintainer, Member | Team 관리 권한과 일반 소속 구성원을 구분 |
| Repository | Read, Triage, Write, Maintain, Admin | 저장소에서 수행할 수 있는 작업 범위를 구분 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Organization은 저장소와 프로젝트를 팀 자산으로 관리하는 공유 작업 공간이다.
- Team은 구성원을 역할별로 묶고 저장소 권한을 한 번에 부여하는 단위다.
- 권한은 Organization, Team, Repository 범위를 구분해서 이해해야 한다.
- 관리 부담과 보안 위험을 줄이려면 Team 단위 관리와 최소 권한 원칙을 적용한다.

### 💻 주요 코드

| 설정 | 의미 |
| --- | --- |
| `Read` | 코드와 저장소 내용 열람 |
| `Triage` | Issue와 Pull Request 분류·관리 |
| `Write` | Push, 브랜치 작업, 일반적인 개발 협업 |
| `Maintain` | 저장소 운영과 관리 |
| `Admin` | 저장소의 전체 설정 관리 |

### ⭐ 한 줄 정리

> Organization이 팀의 공동 자산을 담는 공간이라면, Team은 사람과 권한을 효율적으로 연결하는 관리 단위다.

### 🔖 복습할 내용

- [ ] Organization, Team, Repository 권한의 범위를 구분할 수 있는가?
- [ ] 개인 저장소 협업과 Organization 협업의 차이를 설명할 수 있는가?
- [ ] 최소 권한 원칙이 필요한 이유를 설명할 수 있는가?

