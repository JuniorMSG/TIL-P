# 검색 인덱스 — B+Tree vs Inverted Index

> DB 와 검색 엔진의 인덱스 구조 비교.
> 시스템 디자인 + 인프라 선택 사고.

---

## 두 인덱스 본질

```
B+Tree (DB):
  키 기반 정렬 트리
  → "이 키 어디 있나?" 빠르게
  → MySQL·PostgreSQL·Oracle

Inverted Index (검색 엔진):
  단어 → 문서 ID 역방향
  → "이 단어 어떤 문서에 있나?" 빠르게
  → Elasticsearch·Lucene·Solr
```

→ **검색 방향이 다름**.

---

## B+Tree — DB 인덱스

### 구조
```
내부 노드: 키만 (데이터 X)
Leaf 노드: 실제 데이터 + 연결 리스트 (Range 효율)
```

### fanout (가지 수)
```
fanout = 페이지 크기 / (키 크기 + 포인터)

MySQL InnoDB:
  페이지 16KB, 키 8 byte → fanout ~1000

→ 한 노드에 1000개 자식
```

### 트리 깊이
```
fanout 1000, N row:
  log_1000(N)

10억 row → 3 단계
1조 row  → 4 단계
1000조  → 5 단계

→ N 이 1000배 되어도 깊이 +1
→ log 함수의 위력
```

### 시간복잡도
```
검색 / 삽입 / 삭제: O(log N)
Range: O(log N + K)
```

### 풀스캔 vs 인덱스
```
인덱스: O(log N) — 3~4 I/O
풀스캔: O(N) — 10억 I/O
→ 1억 배 차이

옵티마이저가 비용 추정 후 결정:
  카디널리티 높음·결과 적음 → 인덱스
  카디널리티 낮음·결과 많음 → 풀스캔
```

---

## Inverted Index — 검색 엔진

### 구조
```
원본 문서 → 토큰화 → 단어별 역방향 매핑

예:
  문서1: "맥북 프로 16인치 리뷰"
  문서2: "맥북 에어 비교"
  
역인덱스:
  "맥북"   → [1, 2]
  "프로"   → [1]
  "에어"   → [2]
  "16인치" → [1]
  "리뷰"   → [1]
  "비교"   → [2]
```

### 검색 동작
```
"맥북 프로" 검색:
  1. 토큰화: ["맥북", "프로"]
  2. 역인덱스:
     "맥북" → [1, 2]
     "프로" → [1]
  3. AND/OR 결합: [1]
  4. Score 계산 (TF-IDF, BM25)
  5. 정렬 + 반환

→ O(1) 단어 조회 + Score 계산
```

### 색인 (Indexing) 비용
```
DB INSERT 보다 5~10배 비쌈:
  1. 토큰화 (CPU)
  2. 정규화·어간 추출
  3. 역인덱스 multiple update
  4. segment 작성·병합
  5. 데이터 폭증 (2~5배)

→ Bulk + 주기적 색인 권장
```

### Near Real-Time
```
색인 후 검색 가능까지 약 1초
refresh_interval = 1s 디폴트

→ Eventual Consistency
→ 실시간 X
```

---

## 비교 표

| | B+Tree (DB) | Inverted Index (ES) |
|---|---|---|
| 검색 방향 | 키 → row | 단어 → 문서 |
| 강점 | 트랜잭션·정확 조회·Range | 전문 검색·분석·Score |
| 시간복잡도 | O(log N) | O(1) 단어 조회 |
| 일관성 | Strong | Eventual (1초+) |
| 색인 비용 | 적음 (1 row 갱신) | 큼 (5~10배) |
| LIKE 검색 | 풀스캔 (느림) | 즉시 (역인덱스) |

→ **각자 최적 분야**.

---

## 함께 사용 — Polyglot

```
일반 구조:
  MySQL (B+Tree):
    - 트랜잭션 데이터
    - PK·외래키 조회
    - 정확한 정렬·필터

  Elasticsearch (Inverted Index):
    - 검색·자동완성
    - 분석·집계
    - Score 기반 랭킹
  
연결:
  Outbox + Kafka → ES Bulk Consumer
  또는 CDC (Debezium) → ES
```

→ **각자 강점 활용**.

---

## 시스템 디자인 선택 — 사용처

### B+Tree (DB)
```
- 주문·결제·재고 (트랜잭션)
- PK 조회 (사용자 정보)
- Range 쿼리 (날짜별)
- 정확도 절대 필요
```

### Inverted Index (ES)
```
- 상품 검색 (이름·설명)
- 자동완성
- 로그·이벤트 분석 (Kibana)
- 추천·랭킹
- Geo 검색
- Fuzzy 검색 (오타 허용)
```

---

## DB 검색 시간복잡도 종합

```
인덱스 검색:
  PK 직접:        O(log N) ~ O(1) (캐시)
  인덱스 Range:   O(log N + K)
  인덱스 풀스캔:  O(N) (인덱스 자체 순회)

테이블 풀스캔:
  WHERE 인덱스 X: O(N)
  
JOIN:
  Nested Loop:    O(N × M)
  Hash JOIN:      O(N + M)
  Merge JOIN:     O(N + M) (정렬 필요)
```

---

## 핵심 통찰 — log 의 위력

```
log_1000(N):
  N 1000배 → 깊이 +1
  → "N 이 무한 커도 깊이 천천히"

이게 DB 가 10억 row 도 빠른 이유:
  fanout 한정 (1000) + log 함수 본질
  → 깊이 3~4 고정
  → 3~4 디스크 I/O

→ "log = 컴퓨터 과학의 효율 도구"
```

---

## 면접 단골

### Q. MySQL 인덱스 구조?
```
B+Tree
- 내부 노드 = 키만 (데이터 X) → fanout 큼
- Leaf 노드 = 데이터 + 연결 리스트 (Range 효율)
- 트리 깊이 3~4 (10억 row 도)
- O(log N) 검색
```

### Q. ES 와 차이?
```
DB: 키 → row (B+Tree, 트랜잭션·정확)
ES: 단어 → 문서 (Inverted Index, 검색·분석)

→ 함께 사용 (Polyglot)
→ Outbox·CDC 로 연결
```

### Q. ES 색인 비싼 이유?
```
1. 토큰화·정규화 (CPU)
2. 역인덱스 multiple update
3. segment 병합
4. 데이터 2~5배 폭증

→ Bulk + 주기적 (1~5초) 권장
→ refresh_interval 조정
```

### Q. 풀스캔 vs 인덱스?
```
인덱스: O(log N)
풀스캔: O(N)
→ 1억 배 차이 (10억 row)

옵티마이저가 비용 추정 후 결정
카디널리티 낮으면 풀스캔이 더 효율
```

### Q. fanout 일반 크기?
```
MySQL InnoDB: ~1000
페이지 16KB / 키 8 byte ≈ 1170

키 작을수록 fanout 큼
→ PK 작게 = 인덱스 효율 ↑
```

---

## 한 줄

```
"B+Tree (DB) = 키→row (트랜잭션·Range)
 Inverted Index (ES) = 단어→문서 (검색·분석)

 DB: fanout 1000, 깊이 3~4, O(log N)
 ES: 역인덱스 즉시, 색인 비쌈, Near Real-Time

 함께 사용 (Polyglot) — Outbox·CDC 로 연결"
```

---

## 관련

- [../../algorithms/algorithm_analysis/data_structure/14_hashmap_internals.md](../../algorithms/algorithm_analysis/data_structure/14_hashmap_internals.md) - HashMap 내부 (테이블·해시)
- [../../algorithms/database/Index/](../../algorithms/database/Index/) - DB 인덱스 깊이
- [olap_oltp.md](olap_oltp.md) - DB ↔ ES 동기화
- [outbox_pattern.md](outbox_pattern.md) - 색인 전송 패턴
- [caching_layers.md](caching_layers.md) - 검색 결과 캐싱
