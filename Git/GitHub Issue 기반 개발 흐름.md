---
source: []
---

# GitHub Issue 기반 개발 흐름

## 1. 개념

**Issue 기반 개발**은 해야 할 작업을 Issue로 먼저 정의하고, 해당 Issue에서 브랜치와 Pull Request를 연결해 개발 과정 전체를 추적하는 협업 방식이다. 작업 계획과 코드 변경이 하나의 흐름으로 이어지므로 누가 어떤 이유로 무엇을 변경했는지 확인하기 쉽다.

Organization과 Team은 사람과 권한을 관리하고, Milestone과 Project는 목표·일정·진행 상태를 관리한다. Branch와 Pull Request는 실제 코드를 독립적으로 작성하고 검토하여 병합하는 역할을 맡는다.

> **핵심:** Issue 기반 개발은 작업 정의, 코드 변경, 검토, 병합, 완료 처리를 하나의 추적 가능한 흐름으로 연결한다.

---

## 2. 쉽게 이해하기

해야 할 일을 곧바로 코딩하기보다 먼저 작업 카드를 만들고, 그 카드 번호를 브랜치와 Pull Request에 연결한다고 생각하면 된다.

```text
Organization과 Team 구성
        ↓
Issue 생성
        ↓
Assignee · Label · Milestone 지정
        ↓
Project 등록 및 일정 설정
        ↓
Issue 기반 Branch 생성
        ↓
개발 → Commit → Push
        ↓
Pull Request → Review → Approve
        ↓
Default Branch에 Merge
        ↓
Issue Close · Project Done · Milestone 진행률 갱신
        ↓
원격과 로컬 Branch 정리
```

코드 병합 과정의 자세한 내용은 [[GitHub 협업과 Pull Request]]에서 함께 확인할 수 있다.

---

## 3. 사용 방법

```text
1. 하나의 완료 목표를 가진 Issue 생성
2. Assignee, Label, Milestone 지정
3. Project에 등록하고 Priority, Iteration, 일정 설정
4. Issue 번호를 포함한 feature Branch 생성
5. 개발 후 Commit과 Push
6. Issue 종료 키워드를 포함한 Pull Request 생성
7. Review와 Approve 후 Default Branch에 Merge
8. Issue와 Project 상태 확인
9. 원격 및 로컬 feature Branch 정리
10. 다음 Issue 작업 시작
```

- Project Status는 작업을 시작할 때 `Todo`에서 `In Progress`로 변경한다.
- Pull Request 본문에 `Closes #번호`를 넣으면 Merge 후 Issue 종료를 자동화할 수 있다.
- 자동 종료는 Pull Request가 저장소의 **Default Branch**에 병합될 때 동작한다.
- Default Branch가 `develop`이라면 `feature → develop` 병합 시 Issue가 종료된다.
- Merge 후 원격 feature 브랜치를 삭제하고 로컬 브랜치와 원격 추적 정보도 정리한다.

---

## 4. 예제

Issue `#12 로그인 기능 구현`을 개발하는 흐름은 다음과 같다.

```text
Issue #12 생성
├── Label: feature, frontend
├── Milestone: MVP 개발
└── Project: Priority High, Sprint 1, Status Todo

feature/12-login Branch 생성
        ↓
Status를 In Progress로 변경
        ↓
개발 → Commit → Push
        ↓
feature/12-login → develop Pull Request
        ↓
Review → Approve → Merge
        ↓
Issue #12 Close → Project Done → Milestone 진행률 증가
```

Pull Request 본문에는 다음처럼 Issue를 연결한다.

```markdown
## 관련 Issue
Closes #12
```

Merge 후 로컬 브랜치와 원격 추적 정보를 정리한다.

```bash
git switch develop
git pull origin develop
git branch -D feature/12-login
git remote prune origin
git branch -a
```

- `git switch develop`은 기준 브랜치로 이동한다.
- `git pull origin develop`은 로컬 `develop`을 최신 상태로 만든다.
- `git branch -D feature/12-login`은 로컬 작업 브랜치를 삭제한다.
- `git remote prune origin`은 원격에서 삭제된 브랜치의 추적 정보를 정리한다.
- `git branch -a`는 로컬과 원격 브랜치를 함께 확인한다.

---

## 5. 헷갈리는 개념 비교

| 단계 | 관리 대상 | 대표 기능 |
| --- | --- | --- |
| 조직 구성 | 사람과 권한 | Organization, Team, Repository 권한 |
| 작업 정의 | 하나의 할 일 | Issue, Assignee, Label |
| 목표 관리 | 기한과 완료 목표 | Milestone |
| 진행 관리 | 상태, 우선순위, Sprint | Project |
| 코드 작업 | 독립적인 변경 공간 | Branch, Commit, Push |
| 변경 검토 | 코드 품질과 병합 승인 | Pull Request, Review, Approve |
| 완료 처리 | 작업 종료와 현황 반영 | Merge, Issue Close, Project Done |

| 연결 방식 | 결과 |
| --- | --- |
| 커밋이나 PR에서 `#12` 사용 | Issue 참조 |
| PR에서 `Closes #12` 사용 | Default Branch 병합 시 Issue 종료 |
| feature 브랜치만 원격에 Push | Issue는 종료되지 않음 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Issue를 먼저 정의하고 Branch, Commit, Pull Request에 연결하면 작업 전 과정을 추적할 수 있다.
- Milestone은 목표와 기한, Project는 진행 상태와 계획을 관리한다.
- Pull Request는 Review와 Approve를 거쳐 Default Branch에 병합한다.
- 종료 키워드를 사용하면 Issue Close와 Project 상태 변경을 자동화할 수 있다.
- Merge가 끝난 뒤에는 기준 브랜치를 최신화하고 작업 브랜치를 정리한다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `feature/12-login` | Issue 번호를 포함한 작업 브랜치 |
| `Closes #12` | Default Branch 병합 시 Issue 종료 |
| `git switch develop` | 로컬 기준 브랜치로 이동 |
| `git pull origin develop` | 로컬 기준 브랜치 최신화 |
| `git branch -D feature/12-login` | 로컬 작업 브랜치 삭제 |
| `git remote prune origin` | 삭제된 원격 브랜치 추적 정보 정리 |
| `git branch -a` | 전체 브랜치 확인 |

### ⭐ 한 줄 정리

> Issue 기반 개발은 할 일의 정의부터 코드 병합과 완료 처리까지 모든 협업 단계를 하나의 이력으로 연결한다.

### 🔖 복습할 내용

- [ ] Issue부터 Merge 후 브랜치 정리까지의 순서를 설명할 수 있는가?
- [ ] Milestone과 Project가 개발 흐름에서 맡는 역할을 구분할 수 있는가?
- [ ] Issue가 자동 종료되는 조건을 설명할 수 있는가?
- [ ] Merge 후 로컬 브랜치를 정리하는 명령을 사용할 수 있는가?

