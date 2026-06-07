# Git 기초 가이드

Git은 소스 코드 관리를 위한 분산 버전 관리 시스템입니다. 여러 명의 개발자가 특정 프로젝트를 협업하여 개발하면서 버전을 관리할 수 있습니다.

---

## 왜 Git을 사용하는가?

- 작업한 코드를 기록, 보관 가능
- 과거로 되돌리기 가능
- 히스토리 보기 가능
- 범인 찾기 가능 (git blame)

---

## 초기 설정

### 설치
[https://git-scm.com/](https://git-scm.com/)

### 이메일 및 이름 등록
```bash
git config --global user.email myEmail@example.com
git config --global user.name UserName
```

### 메인 브랜치 설정
```bash
git branch -M main
```

---

## 기본 명령어

### 작업 흐름
```
git add → staging area → git commit → push → repository
```

### 상태 확인
```bash
git status
```

### Add (스테이징)

| 기능 | 명령어 |
|------|--------|
| 전체 추가 | `git add .` |
| 파일 추가 | `git add app.txt` |
| 복수 파일 추가 | `git add app.txt txt.txt` |

### Commit
```bash
git commit -m '커밋 메시지'
git commit -a -m '메시지'  # add + commit
```

### Push
```bash
git push -u origin 브랜치명
```
> 여러 명이 작업할 경우 남이 먼저 push했으면 push 불가 (pull 필요)

### Pull
```bash
git pull
# git fetch + git merge 와 동일
```

### 로그 보기
```bash
git log --all --oneline
```

### 차이점 보기
```bash
git diff
git difftool
```
> 실제로는 IDE나 GUI 툴 사용 권장

---

## 되돌리기

| 기능 | 명령어 | 주의사항 |
|------|--------|----------|
| 최근 커밋시점으로 이동 | `git restore` | |
| 특정 커밋시점으로 이동 | `git restore --source commitID` | |
| 스테이징 취소 | `git restore --staged aaa.py` | |
| 커밋 취소 | `git revert commitID1 commitID2` | |
| 방금 커밋 취소 | `git revert HEAD` | |
| 특정 시점으로 돌아가며 초기화 | `git reset --hard commitID` | **협업시 사용금지** |
| 리셋 (스테이징 유지) | `git reset --soft commitID` | |
| 리셋 (언스테이징 상태) | `git reset --mixed commitID` | |

---

## Branch

기존 코드를 변경하지 않고 복사본을 만들고 작업한다고 생각하면 됩니다.

### 브랜치 명령어

| 기능 | 명령어 |
|------|--------|
| 추가 | `git branch feature-#2` |
| 이동 | `git switch feature-#2` |
| 삭제 | `git branch -d feature-#2` |

### Switch 명령어

| 기능 | 명령어 |
|------|--------|
| 브랜치 변경 | `git switch <브랜치 이름>` |
| 새 브랜치 생성 | `git switch -c <새 브랜치> <기준 브랜치>` |
| 브랜치 삭제 | `git switch -D <브랜치 이름>` |
| 특정 커밋으로 이동 | `git switch <커밋 해시>` |

**Switch 옵션:**
- `-c`: 새로운 브랜치 생성 시 기준 브랜치 지정
- `-D`: 브랜치 삭제
- `-f`: 기존 브랜치 강제 변경
- `--create-branch`: 존재하지 않으면 새 브랜치 생성
- `--no-create-branch`: 기존 브랜치만 변경

---

## Merge

```bash
git switch main
git merge feature-#2
```

- 다른 파일 수정 시 → 정상 병합
- 같은 파일의 같은 줄 수정 시 → 충돌 (수동 해결 필요)

### Merge 종류

#### 1. 3-way merge
두 브랜치와 공통 조상을 비교하여 병합

#### 2. Fast-forward merge
브랜치가 분기 후 main에 새 커밋이 없을 때 단순히 HEAD 이동

#### 3. Rebase & Fast-forward merge
```bash
git switch feature-#2
git rebase main
```
- 로그가 깔끔해짐
- 간단하고 짧은 브랜치에 적합
- Conflict가 자주 발생할 수 있음

#### 4. Squash and merge
```bash
git merge --squash 새브랜치
```
여러 커밋을 하나로 합쳐서 병합

### 언제 사용?
- 안중요한 브랜치: squash
- feature / develop 브랜치: 3-way merge
- 프로젝트 가이드에 따라 사용

---

## Stash

```bash
git stash           # 변경 사항 스태싱
git rebase branch   # 리베이스 수행
git stash pop       # 스태싱 복원
```

---

## Pull Request

```bash
git push origin pullRequest
```

GitHub에서 PR 생성 후 리뷰 및 병합

---

## Remote 명령어

```bash
git remote add origin https://github.com/username/repo
```

---

## 협업

GitHub Settings → Collaborators에 등록 필요

---

## 편리한 GUI 도구

- Source Tree
- GitKraken
- Fork