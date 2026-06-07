# TIL (Today I Learned) - 프로젝트 컨텍스트

## 목적
배운 내용의 **영구 저장소**. 학습 후 정제된 지식을 기록한다.

## 디렉토리 구조
```
TIL/
├── README.md       ← 인덱스
├── topics/         ← 주제별 정리 (정제된 문서, frontmatter 포함)
│   ├── algorithms/
│   ├── architecture/
│   ├── backend/
│   ├── devops/
│   ├── languages/
│   └── tools/
└── archive/        ← 오래된 자료
```

## 기록 원칙
- **daily 폴더 없음** — 날짜별 기록은 하지 않는다
- 배운 내용은 `topics/` 하위에 주제별로 정리한다
- 커밋 메시지로 언제 뭘 했는지 충분히 추적 가능

## 작성 규칙
- 제목은 명확하게 (검색 가능하도록)
- 코드 예시 포함
- 실무 활용 포인트 명시
- 참고 자료 링크

## Frontmatter 컨벤션
모든 topics 파일 상단에 아래 포맷을 포함한다.

```markdown
---
created: 2026-02-11
updated: 2026-02-11
version: 1
understanding: -
---
```

| 필드 | 설명 |
|------|------|
| created | 최초 작성일 |
| updated | 마지막 수정일 |
| version | 수정 횟수 (수정할 때마다 +1) |
| understanding | 최신 이해도 (0~100%, `-`는 미평가) |

- 수정 시: `updated` 갱신 + `version` +1
- 오래된 파일은 점진적으로 추가

### 이해도 기록 (로드가 관리)
- 대화 중 MSG의 답변을 보고 로드가 판단하여 기록
- 파일 하단에 `## 이해도 기록` 섹션으로 이력 추적

```markdown
## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-02-11 | 70% | 핵심 개념은 잡았으나 세부 API 활용 경험 없음 |
```

- 복습/대화 시마다 행 추가 → 성장 추이 확인 가능
- frontmatter의 `understanding`은 항상 최신 값으로 갱신

## 연동
- 학습 실습 → `../dev-practice`에서 코드 작성
- 정리 완료 → 여기에 문서화
- 활동 기록 → `../msg-ai-context/memory/daily/`에 반영