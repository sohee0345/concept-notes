---
source: []
---

# GitHub 협업과 Pull Request

## 1. 개념

Pull Request(PR)는 작업 브랜치의 변경 내용을 다른 사람이 검토한 뒤 대상 브랜치에 병합해 달라고 요청하는 GitHub 협업 기능이다. 브랜치에서 작업을 분리하고 PR에 변경 이유와 검증 결과를 남긴 뒤 리뷰·승인·병합 절차를 거친다.

> **핵심:** PR은 단순한 병합 버튼이 아니라 변경 내용, 리뷰와 승인 기록을 하나의 협업 단위로 관리하는 과정이다.

PR을 사용하면 각자 별도 브랜치에서 작업하여 충돌 가능성을 줄이고, 병합 전에 코드 리뷰를 수행할 수 있다. 또한 변경 목적과 논의 이력이 남으며 테스트·CI/CD 같은 자동화도 연결할 수 있다.

---

## 2. 쉽게 이해하기

여러 사람이 공동 문서를 작성할 때 각자 사본에서 수정한 뒤, 바로 원본에 덮어쓰지 않고 변경 내용을 검토받는 과정과 비슷하다.

```text
Repository 준비
  ↓
기준 브랜치에서 작업 브랜치 생성
  ↓
코드 작성 → Commit → Push
  ↓
Pull Request 생성
  ↓
Review → Approve 또는 Request changes
  ↓
Merge
  ↓
대상 브랜치 반영 확인
```

`main`은 안정된 최종 코드를 관리하고, `dev` 또는 `develop`은 기능 개발 결과를 통합하는 기준 브랜치로 사용할 수 있다. 실제 브랜치 이름과 병합 흐름은 팀 규칙에 맞게 정한다.

---

## 3. 사용 방법

### 협업 환경 준비

```bash
git clone git@github.com-mrcho593:mrcho593/project-toturial.git
```

- Repository를 생성하고 로컬에 Clone한다.
- 개발 통합용 `dev` 브랜치를 만들고 GitHub에 Push한다.
- 팀 정책에 따라 Default branch와 Branch Protection을 설정한다.
- 팀원을 Collaborator로 초대하고 초대받은 사용자는 invitation을 수락한다.

VSCode에서는 다음 순서로 Clone할 수 있다.

```text
Ctrl + Shift + P
  ↓
Git: Clone
  ↓
Clone from GitHub
```

SSH 주소에서 Host Alias와 Profile을 사용하는 경우 실제 SSH 설정과 일치하는 주소를 사용한다.

### 작업과 PR

```text
기준 브랜치 최신화
  ↓
작업 브랜치 생성
  ↓
코드 수정 → Commit → Push
  ↓
Base와 Compare 브랜치를 확인하여 PR 생성
  ↓
Review → Approve 또는 Request changes
  ↓
Merge 후 대상 브랜치 반영 확인
```

- `Base branch` → 변경을 받아들일 대상 브랜치다.
- `Compare branch` → 작업한 변경이 들어 있는 브랜치다.
- `Review` → 변경 코드와 테스트 결과를 검토한다.
- `Merge` → 승인된 변경을 대상 브랜치에 반영한다.

---

## 4. 예제

### PR 설명 예시

```markdown
## 개요
로그인 페이지 UI를 구현했습니다.

## 변경 사항
- 로그인 입력창 구현
- 로그인 버튼 추가
- API 요청 함수 연결

## 테스트
- 로그인 성공 확인
- 잘못된 비밀번호 입력 시 오류 메시지 확인

## 관련 Issue
Closes #12
```

좋은 PR은 리뷰어가 무엇을 왜 바꿨고 어떻게 확인했는지 빠르게 파악할 수 있도록 작성한다.

- 개요 → 변경 목적과 배경
- 변경 사항 → 주요 구현 내용
- 테스트 → 실행 방법과 확인 결과
- 스크린샷·로그 → UI나 실행 결과의 근거
- 관련 Issue → 연결된 작업 번호

### 리뷰 결과

| 리뷰 | 의미 | 다음 처리 |
| --- | --- | --- |
| Comment | 의견 작성 | 필요한 논의 진행 |
| Approve | 변경 승인 | 병합 조건을 충족하면 Merge |
| Request changes | 수정 요청 | 작성자가 수정 후 다시 Push |

수정 커밋을 같은 원격 브랜치에 Push하면 기존 PR에 변경 내용이 추가된다.

---

## 5. 헷갈리는 개념 비교

### Merge 방식

| 방식 | 커밋 기록 | 특징 |
| --- | --- | --- |
| Merge commit | 기존 커밋과 병합 커밋 유지 | 작업 흐름과 개별 기록을 보존 |
| Squash and merge | 여러 커밋을 하나로 합침 | 대상 브랜치 이력을 간결하게 관리 |
| Rebase and merge | 대상 브랜치 위에 커밋 재배치 | 선형적인 이력 구성 |

어떤 방식을 사용할지는 팀의 커밋 이력 관리 규칙에 따라 정한다.

### Fork와 Collaborator 방식

| 구분 | Fork 기반 PR | Collaborator 기반 PR |
| --- | --- | --- |
| 저장소 권한 | 원본 저장소 쓰기 권한이 없는 경우 | 같은 저장소에 작업 권한 보유 |
| 작업 위치 | 개인 Fork의 브랜치 | 원본 Repository의 작업 브랜치 |
| 대표 활용 | 오픈소스 외부 기여 | 조직·팀 프로젝트 |
| PR 대상 | Fork → 원본 Repository | 작업 브랜치 → 기준 브랜치 |

### 브랜치 보호와 권한

Branch Protection 또는 Ruleset에서 다음 조건을 적용할 수 있다.

- 병합 전에 Pull Request 요구
- 필요한 승인 수 지정
- 직접 Push와 규칙 우회 제한
- 테스트·상태 검사 통과 요구

PR 승인과 Merge 가능 여부는 Repository 역할뿐 아니라 실제 Ruleset과 Branch Protection 설정에 따라 달라진다. Collaborator라고 해서 모든 저장소 설정 권한을 가지는 것은 아니다.

---

## 🟦 핵심 정리

### 💡 주요 개념

| 개념 | 의미 |
| --- | --- |
| Branch | 독립된 작업 흐름 |
| Commit | 변경 내용을 로컬 이력으로 저장하는 단위 |
| Push | 로컬 커밋을 원격 저장소에 전송하는 작업 |
| Pull Request | 변경 검토와 병합을 요청하는 협업 단위 |
| Review | 코드와 테스트 결과를 검토하는 과정 |
| Approve | 변경을 병합해도 된다는 승인 |
| Branch Protection | 중요 브랜치의 직접 변경과 병합 조건을 통제하는 설정 |

### 💻 주요 코드

| 코드 | 의미 |
| --- | --- |
| `git clone <SSH URL>` | 원격 Repository를 로컬로 복제 |
| `Closes #12` | PR과 관련 Issue를 연결하는 종료 키워드 예시 |
| `feature/* → dev` | 기능 브랜치의 변경을 개발 통합 브랜치로 요청 |
| `dev → main` | 검증된 개발 변경을 안정 브랜치로 요청 |

### ⭐ 한 줄 정리

> **GitHub 협업에서는 브랜치에서 변경을 분리하고 PR의 설명·리뷰·승인·병합 절차로 중요한 브랜치의 품질과 변경 이력을 관리한다.**

### 🔖 복습할 내용

- [ ] Base branch와 Compare branch 구분하기
- [ ] 좋은 PR에 포함할 내용을 작성하기
- [ ] Comment·Approve·Request changes 비교하기
- [ ] 세 가지 Merge 방식 비교하기
- [ ] Fork 기반과 Collaborator 기반 PR 구분하기
- [ ] Branch Protection과 권한 설정 확인하기

