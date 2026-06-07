---
created: 2026-02-10
updated: 2026-02-10
version: 1
understanding: -
---

# Mermaid CLI 렌더링

## 기본 명령어

```bash
npx -y @mermaid-js/mermaid-cli -i input.mmd -o output.png -b white -s 3
```

| 옵션 | 설명 |
|------|------|
| `-b white` | 배경색. `transparent`는 다크모드에서 텍스트 안 보임 |
| `-s 3` | 3배 스케일. 기본 1x는 확대 시 흐림 |

## Confluence에서 mermaid 표시 방법

1. **에디터에서 `/mermaid`** — Forge 앱이 렌더링 (수동만 가능)
2. **이미지 변환 후 첨부** — mmdc로 PNG 생성 후 첨부파일 업로드 (API 가능)

API push 시에는 **이미지 방식이 유일한 방법**.

Confluence에서 이미지 크기 제어: `ac:width="800"`
