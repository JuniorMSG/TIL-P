# Claude Code 버전별 변경사항

## 2.1.49 (2026-02-20)

### 새 기능
- **`--worktree` (`-w`) 플래그**: 격리된 git worktree에서 Claude 시작 가능. subagent도 `isolation: "worktree"` 지원
- **Ctrl+F로 백그라운드 에이전트 kill**: 2번 눌러서 확인 후 종료
- **`ConfigChange` 훅 이벤트**: 세션 중 설정 파일 변경 감지 (보안 감사용)
- **플러그인 `settings.json`**: 기본 설정 배포 가능
- **Simple 모드 파일 편집 도구 추가**: `CLAUDE_CODE_SIMPLE` 모드에서 Bash + 파일 편집 도구 사용 가능

### 성능 개선
- **비대화형 모드(`-p`) 시작 최적화**: 불필요한 API 호출 스킵
- **MCP 인증 실패 캐싱**: 반복 연결 시도 감소로 시작 속도 향상
- **MCP 도구 토큰 카운팅 배치 처리**: 여러 도구를 한 번의 API 호출로 처리

### 버그 수정
- **WASM 메모리 누수 수정**: 긴 세션에서 tree-sitter 파서 메모리 무한 증가 문제 해결 (주기적 파서 리셋)
- **Yoga WASM 선형 메모리**: shrink 안 되던 문제 수정
- **파일 경로 자동 보정**: 모델이 레포 폴더를 빠뜨렸을 때 올바른 경로 제안
- **프롬프트 캐시 히트율 회귀 수정**

### 기타
- **Max 플랜 모델 교체**: Sonnet 4.5 → Sonnet 4.6
- **1M 컨텍스트는 별도 설정 필요**: `/model sonnet[1m]` 또는 `/model opus[1m]`으로 명시적 활성화
  - 기본값은 200K, `[1m]` 접미사 붙여야 1M 활성화 (beta)
  - 200K 초과분부터 프리미엄 요금 (입력 2배, 출력 1.5배)
  - Max 플랜은 초과분이 extra usage로 청구
  - v2.1.45~2.1.49에서 Max 플랜 `sonnet[1m]` 회귀 버그 (GitHub #26428, 미해결)
  - 우회: `/model claude-sonnet-4-5-20250929[1m]` 또는 `CLAUDE_CODE_VERSION=2.1.44 claude`
  - **extra usage 활성화 필수**: 200K 초과분은 구독이 아닌 extra usage로 청구되므로 설정 필요

---

## 2.1.47

### 새 기능
- **`last_assistant_message` 필드**: Stop/SubagentStop 훅 입력에 추가
- **`chat:newline` 키바인딩**: 멀티라인 입력 커스터마이즈
- **`/rename` 터미널 탭 제목 업데이트**: 기본 동작으로 변경
- **resume 피커 초기 세션 수**: 10개 → 50개로 증가

### 버그 수정 (주요)
- **Edit 도구 유니코드 따옴표 깨짐 수정**: curly quotes → straight quotes 치환되던 문제
- **compaction PDF 실패 수정**: 다수 PDF 문서가 있을 때 compaction 실패하던 문제
- **Windows 렌더링 버그**: `\r\n` 라인 엔딩으로 인한 줄 수 표시 오류
- **세션명 유실 수정**: `/rename`으로 설정한 세션명이 resume 후 사라지던 문제
- **git worktree에서 커스텀 에이전트/스킬 미발견 수정**
- **16KB 초과 첫 메시지 세션 resume 목록 누락 수정**

### 성능 개선
- **`@` 파일 멘션 속도 향상**: pre-warmed 인덱스 + 세션 캐싱
- **메모리 사용량 개선**: 에이전트 태스크 완료 후 메시지 히스토리 트리밍, O(n²) 메시지 축적 제거
- **SessionStart 훅 지연 실행**: 시작 시 ~500ms 절약
