# Sharding (샤딩)

> 데이터를 N개 노드에 물리적으로 분할. 쓰기·저장 처리량 N배 확장.

---

## Partitioning vs Sharding — 헷갈리기 쉬움

```
Partitioning (논리 분할):
  같은 DB 인스턴스 안에서 테이블 내부 분할
  → MySQL PARTITION BY, PostgreSQL Table Partitioning
  → 쓰기 처리량 확장 X (같은 서버)

Sharding (물리 분할):
  N개의 다른 서버·DB 인스턴스에 데이터 분할
  → 쓰기 처리량 N배 확장 ✅
```

→ **다른 서버에 데이터 나누는 게 진짜 샤딩**.

### 비교 표

| | Partitioning | Sharding |
|---|---|---|
| 위치 | 한 인스턴스 안 | 여러 인스턴스 |
| 물리 서버 | 1대 | N대 |
| 처리량 확장 | X | ✅ |
| 디스크 분산 | ✅ (파일별) | ✅ |
| 트랜잭션 | 쉬움 | 어려움 (샤드 걸침) |

---

## 왜 샤딩? — Replication 한계

```
Read Replica 로 읽기는 무한 확장 가능
→ 근데 쓰기는 여전히 Primary 1대 한계

쓰기 확장 방법:
  ① Multi-Master  → 충돌 처리 어려움 (특수 케이스만)
  ② Sharding     → 데이터 분할로 충돌 없이 N배 (표준)
```

→ Replication = 읽기 확장 / Sharding = 쓰기 확장.

---

## 샤드 단위 3가지

### 1. 행 단위 (Horizontal Sharding) — 가장 흔함
```
같은 테이블의 행을 키 기준 분할:

Shard 1: user_id 1~1M       (Node 1)
Shard 2: user_id 1M~2M     (Node 2)
Shard 3: user_id 2M~3M     (Node 3)
```

### 2. 테이블 단위 (Vertical Sharding)
```
다른 테이블을 다른 노드에:

Node 1: users, profiles
Node 2: orders, payments
Node 3: products

→ 도메인 분리, 마이크로서비스 전 단계
```

### 3. 인스턴스 단위
```
DB 인스턴스 자체를 N개로:

Instance 1: 사용자 1번대 전체 (users, orders, ...)
Instance 2: 사용자 2번대 전체
```

→ 실무는 보통 **인스턴스 단위 + 인스턴스 안 행 단위** 조합.

---

## 도메인 단위 함께 분할 — 핵심 원칙

```
같은 도메인의 연관 테이블을 같은 샤드 키로 함께 샤딩

Server 1 (user_id 1~1M):
  ├── users     (user_id 1~1M)
  ├── orders    (user_id 1~1M)
  ├── carts     (user_id 1~1M)
  └── reviews   (user_id 1~1M)

Server 2 (user_id 1M~2M):
  ├── users
  ├── orders
  ├── ...
```

→ **한 사용자의 모든 데이터가 한 샤드에**. JOIN·트랜잭션 빠름.

---

## 샤드 키 선택

### 좋은 샤드 키
```
- 데이터 균등 분포
- 자주 함께 조회되는 데이터 묶음
- 변하지 않음

흔한 선택:
  user_id    : 사용자 중심 서비스
  tenant_id  : 멀티테넌시 SaaS
  hash(key)  : 균등 분포
  geo region : 지역 기반
```

### 나쁜 샤드 키
```
- 시간 (created_at): 최신 데이터 한 샤드에 몰림
- enum / status   : 분포 불균등
- 자주 바뀌는 값  : 이전 어려움
```

---

## 마스터 데이터 처리

```
products, categories 같은 글로벌 데이터:
  → user_id 같은 샤드 키 없음
  → 샤딩 불가

해결 2가지:

1. Reference Data Replication (모든 샤드에 복제)
   각 샤드가 products 사본 보관
   → 작고 자주 조회되는 데이터에 적합

2. 별도 글로벌 DB
   샤드와 분리된 인스턴스
   → 크고 자주 변경되는 데이터
```

---

## 한 사용자 = 한 샤드 원칙

```
"Single Shard per Tenant"

한 사용자의 모든 데이터 = 한 샤드
→ JOIN OK
→ 트랜잭션 OK
→ 일관성 보장 쉬움
→ 다른 사용자와 무관

→ 멀티테넌시 SaaS 의 황금 패턴
```

---

## 샤드 걸친 쿼리 — 최대 단점

```
"전체 사용자 통계":
  Shard 1: COUNT = 10만
  Shard 2: COUNT = 10만
  Shard 3: COUNT = 10만
  → 30만 (앱이 합산)

→ Scatter-Gather 패턴
→ 모든 샤드에 쿼리 → 느림

해결:
  - 분석 DB 분리 (OLAP — [olap_oltp.md](olap_oltp.md))
  - 캐시 / 사전 집계
```

---

## 흔한 구조 — Sharding + Replication 조합

```
[Shard 1 Primary]  ← 쓰기 user 1~1M
   ↓
[Shard 1 Replica × 3]  ← 읽기 분산

[Shard 2 Primary]  ← 쓰기 user 1M~2M
   ↓
[Shard 2 Replica × 3]

[Shard 3 Primary]
   ↓
[Shard 3 Replica × 3]
```

→ 샤딩(쓰기 확장) + Replica(읽기 확장) 둘 다 잡음.

---

## 단계별 확장 — 실무

```
1단계: 단일 DB
2단계: 읽기 부담 → Replica 추가
3단계: 쓰기 부담 → Vertical Sharding (도메인 분리)
4단계: 단일 도메인도 부담 → Horizontal Sharding
5단계: 글로벌 → 지역별 Sharding + Multi-Region
```

→ MVP 부터. **처음부터 샤딩 X**.

---

## 샤드 키 알고리즘

### 1. Range-based
```
user_id 1~1M    → Shard 1
user_id 1M~2M  → Shard 2

장점: 범위 쿼리 효율
단점: 불균등 가능 (신규 사용자가 한 샤드에)
```

### 2. Hash-based
```
hash(user_id) % N → Shard

장점: 균등 분포
단점: 범위 쿼리 어려움, 노드 추가 시 대량 재분배
```

### 3. Consistent Hashing
```
Hash Ring 위에 노드·키 배치.
노드 추가/삭제 시 1/N 키만 재분배.

→ Cassandra, DynamoDB
```

### 4. Directory-based
```
별도 매핑 테이블 (key → shard 위치)

장점: 유연
단점: Directory 가 SPOF
```

---

## 면접 단골 4개

### Q1. 어떤 테이블 샤딩?
```
한 도메인의 연관 테이블을 같은 샤드 키로 묶어서.
한 사용자 데이터는 한 샤드에.
글로벌 마스터 데이터(products)는 복제 또는 별도.
```

### Q2. 샤드 키 선택?
```
1. 데이터 균등 분포
2. 자주 함께 조회되는 데이터 묶음
3. 변하지 않음
→ user_id, tenant_id 가 흔함
```

### Q3. 샤드 걸친 트랜잭션?
```
2PC (Two-Phase Commit): 가능하지만 느림·복잡
Saga 패턴: 보상 트랜잭션으로 분산 트랜잭션 처리
→ 가급적 한 샤드 안에서 끝나도록 설계
```

### Q4. 리밸런싱?
```
노드 추가/삭제 시 키 재분배:
  - Hash modulo: 대부분 재분배 (비효율)
  - Consistent Hashing: 1/N 만 재분배 ✅
  - Pre-sharding: 처음부터 많은 논리 샤드 → 노드 매핑 변경만
```

---

## 한 줄 정리

```
"Sharding = 도메인 연관 테이블을 같은 샤드 키로 N개 노드 분할.
 한 사용자 데이터는 한 샤드에. 마스터 데이터는 복제 또는 글로벌.
 쓰기·저장 N배 확장. 단점은 샤드 걸친 쿼리 비효율."
```

---

## 관련

- [README.md](README.md)
- [replication.md](replication.md) - 샤드 안 Master-Slave 구조
- [cap_pacelc.md](cap_pacelc.md) - 샤드별 PACELC 트레이드오프
- [olap_oltp.md](olap_oltp.md) - 샤드 걸친 분석 → OLAP 분리
- 후속: Consistent Hashing 깊게
- 후속: Saga 패턴 (분산 트랜잭션)
