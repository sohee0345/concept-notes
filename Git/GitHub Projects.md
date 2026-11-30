---
source: []
---

# GitHub Projects

## 1. 개념

GitHub **Projects**는 Issue, Pull Request, 초안 작업을 한곳에 모아 진행 상태와 우선순위, 일정 등을 관리하는 도구다. 하나의 저장소뿐 아니라 여러 저장소의 작업을 같은 Project에서 관리할 수 있다.

Project의 핵심 구성 요소는 작업을 뜻하는 `Item`, 정보를 담는 `Field`, 같은 데이터를 표현하는 `View`, 필요한 항목을 고르는 `Filter`, 반복 작업을 자동화하는 `Workflow`다.

> **핵심:** Project는 작업 자체를 대신 만드는 것이 아니라 여러 작업의 상태와 계획을 한 화면에서 관리한다.

---

## 2. 쉽게 이해하기

Project는 팀의 작업 현황판과 같다. 여러 저장소의 Issue와 Pull Request를 모은 뒤 같은 데이터를 표, 칸반보드, 일정표 형태로 바꾸어 볼 수 있다.

```text
Repository A의 Issue ─┐
Repository B의 Issue ─┼─ Project
Pull Request ─────────┘
                         ├── Table
                         ├── Board
                         └── Roadmap
```

Table, Board, Roadmap은 서로 다른 데이터를 복사한 것이 아니다. 같은 Item을 다른 방식으로 보여 주므로 Board에서 상태를 변경하면 Table에도 같은 변경이 반영된다.

---

## 3. 사용 방법

```text
1. Issue와 Pull Request를 Project Item으로 등록
2. Status, Priority, 일정 등의 Field 설정
3. 목적에 맞는 View 구성
4. Filter로 필요한 작업만 조회
5. Workflow로 반복되는 상태 변경 자동화
```

- 기본 Status는 `Todo → In Progress → Done`처럼 단순하게 시작한다.
- 필요하면 `Backlog`, `Ready`, `In Review` 등을 추가하되 상태 관리 자체가 부담이 되지 않도록 한다.
- `Priority`, `Size`, `Estimate`, `Start date`, `Target date`, `Iteration`, `Sub-issues progress` 등의 Field를 사용할 수 있다.
- `Size`와 `Estimate`는 모두 작업량을 나타내므로 팀의 기준에 따라 하나만 선택할 수 있다.
- `Iteration`은 일정한 기간에 수행할 작업을 묶어 Sprint를 운영할 때 사용한다.

---

## 4. 예제

다음과 같이 로그인 기능 Issue의 계획 정보를 관리할 수 있다.

```text
Status    : In Progress
Priority  : High
Iteration : Sprint 1
Size      : M
Start date: 작업 시작일
Target date: 목표 완료일
```

필요한 Item만 확인할 때는 Filter를 사용한다.

```text
assignee:@me
status:"In Progress"
label:bug
iteration:@current
repo:example-org/team-project
assignee:@me status:"In Progress"
```

반복되는 상태 변경은 Workflow로 자동화할 수 있다.

```text
새 Issue 생성
  ↓ Auto-add to project
Project에 등록되고 Todo로 시작
  ↓ 개발 및 Pull Request
Pull Request Merge
  ↓ Pull request merged / Item closed
Status가 Done으로 변경
  ↓ 일정 기간 경과
완료 Item 자동 Archive
```

---

## 5. 헷갈리는 개념 비교

| 구분 | 용도 | 적합한 상황 |
| --- | --- | --- |
| Table | Item과 여러 Field를 한꺼번에 확인 | 계획 수립, 담당자·우선순위 점검 |
| Board | Status별로 카드를 나누어 확인 | 현재 진행 단계 추적 |
| Roadmap | 날짜 축에서 작업 기간 확인 | 일정 겹침과 장기 계획 확인 |

| 구성 요소 | 의미 |
| --- | --- |
| Item | Issue, Pull Request, Draft Issue |
| Field | 상태, 우선순위, 날짜, 작업량 등의 정보 |
| View | 같은 데이터를 보여 주는 방식 |
| Filter | 조건에 맞는 Item만 표시하는 기능 |
| Workflow | 등록과 상태 변경을 자동화하는 규칙 |

---

## 🟦 핵심 정리

### 💡 주요 개념

- Projects는 여러 Issue와 Pull Request의 진행 상태를 통합 관리한다.
- Table, Board, Roadmap은 같은 데이터를 서로 다른 관점으로 보여 준다.
- Field는 우선순위와 일정 같은 정보를 추가하고, Filter는 필요한 작업만 골라 보여 준다.
- Workflow를 설정하면 Item 등록, 완료 처리, 보관 같은 반복 작업을 자동화할 수 있다.

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `assignee:@me` | 나에게 배정된 Item 조회 |
| `status:"In Progress"` | 진행 중인 Item 조회 |
| `label:bug` | 버그 Label이 있는 Item 조회 |
| `iteration:@current` | 현재 Iteration의 Item 조회 |
| `repo:example-org/team-project` | 특정 저장소의 Item 조회 |

### ⭐ 한 줄 정리

> GitHub Projects는 여러 작업을 같은 데이터로 관리하면서 표, 보드, 일정표와 자동화로 진행 상황을 보여 주는 도구다.

### 🔖 복습할 내용

- [ ] Item, Field, View, Filter, Workflow의 역할을 구분할 수 있는가?
- [ ] Table, Board, Roadmap이 같은 데이터를 공유한다는 점을 설명할 수 있는가?
- [ ] Iteration과 Workflow를 어떤 상황에 사용하는지 설명할 수 있는가?

