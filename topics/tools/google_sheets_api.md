---
created: 2026-02-09
updated: 2026-02-09
version: 1
understanding: -
---

# Google Sheets API (gspread)

## 인증

서비스 계정(Service Account) 기반 인증으로 스프레드시트 읽기/쓰기.

## 주요 메서드

```python
import gspread

gc = gspread.service_account(filename='credentials.json')
sh = gc.open("시트 이름")
worksheet = sh.sheet1

# 전체 데이터 조회 (헤더 기반 dict 리스트)
records = worksheet.get_all_records()

# 개별 셀 업데이트
worksheet.update_cell(row, col, value)
```

## 실무 활용

- Jira API 결과와 시트 데이터를 매칭하여 상태 자동 동기화
- 포트폴리오 데이터 읽기 (서비스 계정으로 접근)
