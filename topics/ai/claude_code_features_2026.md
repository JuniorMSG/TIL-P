# Claude Code 주요 기능 정리 (2026년 1~2월)

> 작성일: 2026-02-03

## 개요

Claude Code는 Anthropic의 공식 CLI 도구로, 터미널에서 자연어로 코딩 작업을 수행할 수 있다. 2026년 1월에 대규모 업데이트(v2.1.0)가 있었고, 이후로도 지속적인 기능 추가가 이어지고 있다.

---

## 주요 버전별 업데이트

### v2.1.0 (2026-01-08) - 메이저 업데이트

1,096개 커밋이 포함된 대규모 릴리즈.

#### Skills 시스템 개편

| 기능 | 설명 |
|------|------|
| Slash Commands + Skills 통합 | `.claude/commands/`와 `.claude/skills/` 둘 다 동일하게 동작 |
| Hot Reload | 파일 저장 시 즉시 반영 |
| Fork Context | `context: fork`로 별도 서브에이전트에서 실행 |
| 에이전트 지정 | `agent: Explore` 등으로 실행 에이전트 타입 지정 |

#### 터미널 & 입력 개선

| 기능 | 설명 |
|------|------|
| Shift+Enter 개행 | iTerm2, WezTerm, Ghostty, Kitty에서 설정 없이 바로 동작 |
| Vim 모션 확장 | `;`, `,`, `y`, `p`, `P`, `>>`, `<<`, `J` 등 추가 |
| IME 지원 개선 | 한국어, 중국어, 일본어 입력 시 커서 위치 정상 처리 |

#### 권한 & 설정

| 기능 | 설명 |
|------|------|
| Wildcard 권한 | `Bash(npm *)`, `Bash(* install)` 형태로 패턴 허용 |
| 언어 설정 | `/config`에서 응답 언어 지정 가능 |
| Hooks in Frontmatter | Skills/Agents 파일에 직접 hooks 정의 |

#### 세션 & 연동

| 기능 | 설명 |
|------|------|
| `/teleport` | 터미널 세션을 claude.ai 웹으로 이동 |
| `/remote-env` | 원격 세션 환경 설정 |

---

### v2.1.3 ~ v2.1.6

| 버전 | 주요 기능 |
|------|----------|
| 2.1.3 | Slash commands와 Skills 완전 통합, release channel 토글 |
| 2.1.6 | `/config` 검색, `/stats` 날짜 필터, 중첩 Skills 자동 발견 |

---

### v2.1.10 ~ v2.1.14

| 버전 | 주요 기능 |
|------|----------|
| 2.1.10 | Setup Hook (`--init`, `--maintenance` 시 실행) |
| 2.1.14 | Bash 히스토리 자동완성 (`!` + Tab), 플러그인 git commit 고정 |

---

### v2.1.16 ~ v2.1.18

| 버전 | 주요 기능 |
|------|----------|
| 2.1.16 | Task 관리 시스템 (의존성 추적), LSP 도구 |
| 2.1.18 | `/keybindings` 커스터마이징, chord 시퀀스 지원 |

---

### v2.1.20 ~ v2.1.27

| 버전 | 주요 기능 |
|------|----------|
| 2.1.20 | PR 리뷰 상태 표시, `--add-dir` 플래그, Vim normal mode 화살표 |
| 2.1.21 | VSCode Python venv 자동 활성화 |
| 2.1.27 | `--from-pr` 플래그 (PR 번호로 세션 재개), PR 자동 연결 |

---

## Skills 상세 가이드

### 기본 구조

```
~/.claude/skills/skill-name/
├── SKILL.md           # 필수 - 메인 지침
├── template.md        # 선택 - 템플릿
├── examples/          # 선택 - 예시
└── scripts/           # 선택 - 실행 스크립트
```

### 저장 위치별 적용 범위

| 위치 | 경로 | 적용 범위 |
|------|------|----------|
| 개인 | `~/.claude/skills/` | 모든 프로젝트 |
| 프로젝트 | `.claude/skills/` | 해당 프로젝트만 |
| 플러그인 | `<plugin>/skills/` | 플러그인 활성화된 곳 |

### Frontmatter 옵션

```yaml
---
name: my-skill                    # /my-skill로 호출
description: 언제 쓰는지 설명      # Claude가 자동 판단에 사용
disable-model-invocation: true    # true면 사용자만 호출 가능
user-invocable: false             # false면 Claude만 호출 가능
allowed-tools: Read, Grep         # 허용 도구 제한
context: fork                     # 별도 서브에이전트에서 실행
agent: Explore                    # fork 시 사용할 에이전트 타입
model: sonnet                     # 사용할 모델 지정
hooks:                            # 스킬 전용 훅
  PreToolUse:
    - command: "echo hook executed"
---
```

### 호출 방식 조합

| 설정 | 사용자 호출 | Claude 호출 | 용도 |
|------|------------|------------|------|
| 기본값 | O | O | 일반적인 스킬 |
| `disable-model-invocation: true` | O | X | deploy, commit 등 부작용 있는 작업 |
| `user-invocable: false` | X | O | 백그라운드 지식, 컨텍스트 |

### 변수 치환

| 변수 | 설명 | 예시 |
|------|------|------|
| `$ARGUMENTS` | 전체 인자 | `/fix $ARGUMENTS` |
| `$ARGUMENTS[0]`, `$0` | 첫 번째 인자 | `/migrate $0 to $1` |
| `${CLAUDE_SESSION_ID}` | 현재 세션 ID | 로그 파일명 등 |
| `` !`command` `` | 쉘 명령 실행 결과 | `` !`gh pr diff` `` |

---

## 실용 예시

### 1. 코드리뷰 스킬

```yaml
---
name: review
description: PR 코드리뷰 시 체크리스트 확인
disable-model-invocation: true
---

코드리뷰 체크리스트:

1. **@Transactional 확인**
   - 읽기 전용 메서드에 `@Transactional(readOnly = true)` 있는지

2. **Swagger 일치**
   - API 스펙과 실제 코드가 일치하는지

3. **네이밍 컨벤션**
   - 변수명, 메서드명이 컨벤션을 따르는지

4. **상수화**
   - 매직 넘버가 상수로 정의되어 있는지

5. **도메인 확인**
   - 복붙으로 인한 도메인명 오류 없는지
```

### 2. 이슈 해결 스킬

```yaml
---
name: fix-issue
description: GitHub 이슈 자동 해결
context: fork
agent: general-purpose
disable-model-invocation: true
---

GitHub 이슈 #$0 해결하기:

1. 이슈 내용 확인: `gh issue view $0`
2. 관련 코드 탐색
3. 수정 구현
4. 테스트 작성
5. 커밋 생성
```

### 3. 코드 설명 스킬

```yaml
---
name: explain
description: 코드 동작 원리를 다이어그램과 함께 설명
---

코드 설명 시 포함할 내용:

1. **비유**: 일상적인 것에 비유해서 설명
2. **다이어그램**: ASCII art로 흐름/구조 시각화
3. **단계별 설명**: 코드가 어떻게 동작하는지
4. **주의점**: 흔한 실수나 오해하기 쉬운 부분
```

---

## 유용한 명령어

| 명령어 | 설명 |
|--------|------|
| `/config` | 설정 확인/변경 |
| `/stats` | 사용 통계 (r키로 기간 변경) |
| `/doctor` | 환경 진단 |
| `/keybindings` | 키보드 단축키 설정 |
| `/teleport` | 세션을 claude.ai로 이동 |
| `/compact` | 컨텍스트 압축 |
| `/context` | 현재 컨텍스트 확인 |

---

## 참고 자료

- [GitHub CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- [Skills 공식 문서](https://code.claude.com/docs/en/skills)
- [GitHub Releases](https://github.com/anthropics/claude-code/releases)
