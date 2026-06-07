---
created: 2026-02-09
updated: 2026-02-10
version: 2
understanding: -
---

# Confluence REST API

## page vs folder 구분

Confluence에는 `page`와 `folder` 두 가지 content type이 존재한다.

| API | 반환 범위 |
|-----|----------|
| v2 `folders/{id}/pages` | 폴더 직속 페이지만 |
| v1 `content/{id}/child/page` | 하위 페이지만 (폴더 제외) |
| v1 `content/{id}/child/folder` | 하위 폴더만 (별도 API) |

완전한 children 목록을 구성하려면 **3개 API 결과를 ID 기준 dedup 후 병합**해야 한다.

## 첨부파일 API

- 업로드: `POST /wiki/rest/api/content/{pageId}/child/attachment`
- 동일 파일명 존재 시: 기존 attachment ID 조회 후 `POST /{id}/data`로 업데이트
- 필수 헤더: `X-Atlassian-Token: nocheck`

## Forge 매크로 (API 불가)

`/mermaid` 명령어가 생성하는 storage format:
1. `ac:adf-extension` — Forge 앱 렌더링 매크로
2. `ac:structured-macro ac:name="code"` + `language=mermaid` — 실제 소스 코드

Forge 매크로는 **에디터에서 생성할 때만** 내부 등록이 이루어져 렌더링됨.
REST API로 동일 구조를 삽입해도 렌더링 불가.
