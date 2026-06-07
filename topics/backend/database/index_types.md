---
created: 2026-02-27
updated: 2026-02-27
version: 1
understanding: 60%
---

# 인덱스 종류별 특성

B+Tree 외에 DB가 제공하는 인덱스 구조들.

## B+Tree (기본)

- 범용. 대부분의 DB에서 기본 인덱스
- 정렬·범위 검색·ORDER BY 모두 지원
- Leaf 노드가 연결리스트로 연결 → 범위 스캔에 유리
- MySQL InnoDB는 **B+Tree만 지원**

## Hash Index

- 해시맵과 같은 원리. 키 → 해시 → 버킷에서 바로 찾기
- `WHERE id = 123` 정확 매칭은 O(1)로 B+Tree보다 빠름
- `WHERE id > 100` 범위 검색은 **불가** (해시값에 순서 없음)
- MySQL InnoDB: 직접 생성 불가, Adaptive Hash Index로 내부 자동 관리

## GiST (Generalized Search Tree)

- PostgreSQL 전용
- **공간 검색**에 특화: "이 좌표에서 반경 1km 내 매장 찾기"
- B+Tree로는 비효율적인 다차원 데이터 검색용

## GiN (Generalized Inverted Index)

- PostgreSQL 전용
- **전문 검색(Full-Text)**에 특화: "이 문장에 특정 단어가 포함된 문서 찾기"
- 역인덱스 구조 (단어 → 문서 목록)

## Bitmap Index

- Oracle, DW 계열에서 사용
- 카디널리티 낮은 컬럼에 특화 (성별 M/F, 상태 Y/N)
- 각 값을 비트 배열로 저장
- `성별=M AND 등급=VIP` 같은 조합 필터를 **비트 AND 연산**으로 빠르게 처리
- OLAP(분석)에서 강력, OLTP(서비스)에선 안 씀

## 실무 기준

| DB | 사용 가능한 인덱스 |
|---|---|
| MySQL InnoDB | B+Tree만 (Hash는 내부 자동) |
| PostgreSQL | B+Tree, Hash, GiST, GiN, BRIN 등 |
| Oracle | B+Tree, Bitmap, Function-based 등 |

MySQL 쓰면 B+Tree만 알면 되고, 나머지는 "이런 게 있다" 수준.

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-02-27 | 60% | B+Tree는 확실히 이해, 나머지는 개념만 인지. GiST/GiN 실제 사용 경험 없음 |
