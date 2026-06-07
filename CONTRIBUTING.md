# 커밋 컨벤션

## 커밋 메시지 형식

```
<type>: <subject>

[body]
```

## Type

| Type | 설명 |
|------|------|
| `docs` | 문서 추가/수정 |
| `refactor` | 구조 변경, 리팩토링 |
| `feat` | 새로운 주제/카테고리 추가 |
| `fix` | 오타, 잘못된 정보 수정 |
| `chore` | 기타 (설정 파일 등) |

## 예시

```bash
# 새 TIL 추가
docs: add docker compose 학습 내용

# 구조 변경
refactor: reorganize algorithms folder structure

# 오타 수정
fix: correct typo in kubernetes.md

# AI 도움 받은 경우
docs: add spring batch 정리

Co-Authored-By: Claude <noreply@anthropic.com>
```

## Daily TIL 커밋

```bash
docs: 2026-01-30 TIL
```