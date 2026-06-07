# CAP 이론 & PACELC

> 시스템 디자인의 0번 질문 — "이 시스템은 정합성이 중요한가, 가용성이 중요한가?"
> 모든 후속 설계 결정의 기반.

---

## CAP 이론

### 정의

분산 시스템에서 다음 3가지를 동시에 만족할 수 없다 (Eric Brewer, 2000).

```
C  Consistency        일관성 — 모든 노드가 같은 시점에 같은 데이터
A  Availability       가용성 — 모든 요청에 응답 받음
P  Partition Tolerance 분할 허용성 — 노드 간 네트워크 단절에도 동작
```

### 핵심 통찰

```
P 는 선택이 아니라 현실 — 네트워크 장애는 언제든 발생
→ 실제 선택은 "C vs A" 둘 중 하나
```

### 파티션 발생 시 두 선택

```
선택 1: C 우선 (CP 시스템)
   → 동기화 안 된 노드는 응답 거부
   → 일관성 유지, 가용성 손실

선택 2: A 우선 (AP 시스템)
   → 각 노드 계속 응답 (잠시 다른 값 가능)
   → 가용성 유지, 일관성 손실
```

### 시스템 분류

```
CP : HBase, MongoDB(기본), ZooKeeper, etcd, Spanner
AP : Cassandra, DynamoDB, Riak, CouchDB
CA : 단일 DB (P 없음) — 분산 시스템엔 불가능
```

### CAP 의 C 와 ACID 의 C — 다른 의미

```
ACID C : 트랜잭션 후 제약조건 유지 (정합성)
CAP  C : 분산 노드 간 데이터 동기화 (일관성)
```

→ 면접 함정. 단어 같지만 의미 완전 다름.

---

## PACELC

### 왜 CAP 만으론 부족?

```
CAP 은 파티션 발생 시만 다룸.
근데 시스템은 99% 정상 동작 — 그 평소의 트레이드오프는?
→ Daniel Abadi (2010) PACELC 제안
```

### 분해

```
P  A  C  E  L  C
│  │  │  │  │  └─ Consistency
│  │  │  │  └──── Latency
│  │  │  └─────── Else (정상 시)
│  │  └────────── Consistency
│  └───────────── Availability
└──────────────── Partition (if)

If Partition : A or C
Else (정상) : L or C
```

### A vs L 차이

```
A (Availability)  : 응답을 받는가? (on/off, 이진)
L (Latency)       : 응답이 얼마나 빠른가? (스펙트럼)
                   → 정상에선 A 자동 만족, L 만 문제
```

### 4가지 분류

| 분류 | 의미 | 예시 | 평가 |
|---|---|---|---|
| **PA/EL** | 항상 속도·가용성 우선 | DynamoDB, Cassandra, Redis Cluster | ⭐⭐⭐⭐⭐ 흔함 |
| **PC/EC** | 항상 일관성 우선 | Spanner, MongoDB, HBase, ZooKeeper | ⭐⭐⭐⭐ 흔함 |
| PA/EC | 평소 일관성, 장애 시 가용성 | MySQL 반동기 | ⭐⭐ 드뭄, 어색 |
| PC/EL | 평소 속도, 장애 시 일관성 | (거의 없음) | ❌ 논리 모순 |

### PC/EL 의 모순

```
평소 비동기 복제로 노드 간 차이 누적 → 장애 시 갑자기 C 보장?
→ 이미 다른 값인데 어떻게 보장
→ 거의 존재하지 않는 분류

핵심 원칙: 일관성은 평소부터 비용 치러야 보장됨.
         장애 시에만 보장하는 건 불가능.
```

### PA/EC 의 한계

```
"평소 정확 → 장애 시 부정확 허용"
사용자: "어 평소엔 정확하던 게 갑자기 틀려?" → 신뢰 무너짐

→ 결제·재고에선 치명적
→ 실무에선 PA/EL 또는 PC/EC 둘 중 하나로 통일 권장
```

### Tunable Consistency

Cassandra·DynamoDB 는 요청별 일관성 선택 가능:

```
W + R > N → Strong Consistency 보장
  W : 쓰기 시 ack 받을 노드 수
  R : 읽기 시 응답 받을 노드 수
  N : 복제본 수

같은 시스템도 요청별로 PC/EC ↔ PA/EL 전환 가능.
```

---

## 역사적 흐름

```
1970~1990  단일 RDB 시대         → CA (P 없음)
1990s      인터넷 폭발            → 단일 서버 한계, 분산 필요
2000       Brewer 의 CAP         → C vs A 트레이드오프 명시
2000s      NoSQL 등장 (Dynamo, Bigtable) → AP 진영 탄생
2010       Abadi 의 PACELC       → 정상 시 L/C 트레이드오프 추가
2010s      RDB 의 분산 모드 본격  → MySQL Galera, Spanner 등
```

→ "분산이 추가되면서 P 등장, 기존 DB 는 그 위에 CP 모드 얹음.
   NoSQL 은 P 받아들이고 C 양보하는 새 진영."

---

## 현대 시스템 — Polyglot Persistence

### 두 가지 분리 차원

```
1. 도메인별 분리 (DDD / Microservices)
   결제 도메인 / 주문 도메인 / 재고 도메인 각자 DB
   → 팀·배포·장애 격리

2. 같은 도메인 안 데이터 성격별 분리 (PACELC)
   주문 DB + Redis 캐시 + ES 검색 + Kafka 이벤트
   → CAP/PACELC 트레이드오프
```

→ **둘은 다른 차원**. 둘 다 적용됨.

### 메인 + 보조 스토리지 구조

```
[메인 DBMS]                        ← Source of Truth
  MySQL / PostgreSQL                  PC/EC, 정확도 절대

[보조 스토리지]                     ← 파생 데이터
  Redis              PA/EL  캐시·세션·카운터·분산락
  Elasticsearch     PA/EL  검색·로그
  Kafka             PA/EL  이벤트·비동기
  ClickHouse        PA/EL  분석·집계
  S3                PA/EL  파일·블롭
  ZooKeeper/etcd    PC/EC  설정·락
```

### 흐름

```
사용자 → App
       ├→ Redis (1차 캐시)
       ├→ MySQL (원본)
       │   └─[Outbox + Kafka]→ Elasticsearch (검색)
       │                    → ClickHouse    (분석)
       │                    → 알림 큐
       └→ 응답
```

→ **원본 1개 + 파생 N개** 패턴.

### 같은 데이터, 여러 표현

```
"상품 데이터" 예:
  - 결제 시 단건 조회      → MySQL    (PC, 정확)
  - 상품 페이지 표시       → Redis    (PA, 속도)
  - 검색·필터             → ES        (PA, 전문검색)
  - 통계·랭킹             → ClickHouse (PA, 집계)
  - 추천                  → Cassandra (PA, eventual)
```

### 같은 DB 안에서도 일관성 분리

```
PACELC 자체는 인스턴스 단위 분류.
근데 effective consistency 는 테이블·쿼리 단위로 분리 가능:

1. Read Master vs Read Replica   (테이블별 어디서 읽을지)
2. 캐시 적용 여부                 (Redis 경유 = eventual)
3. 트랜잭션 격리 수준              (SELECT FOR UPDATE 등)
4. 비동기 처리 분리                (Kafka 경유 = eventual)
5. Tunable Consistency           (Cassandra ONE/QUORUM/ALL)
```

---

## 시스템 디자인 0번 질문

```
"이 시스템은 정합성이 중요한가, 가용성이 중요한가?"
                    ↓
              CAP 진영 선택
                    ↓
              모든 후속 결정 도출:
                - DB 선택 (CP/AP)
                - 복제 방식 (동기/비동기)
                - 캐시 전략
                - 트랜잭션 모델
                - 멀티 리전
                - 장애 정책
```

### 면접 답변 1번째 멘트

```
"먼저 이 시스템에서 정합성과 가용성 중 어느 쪽이 우선인지
 확인하고 싶습니다.

 결제·재고처럼 정확도 절대라면 CP 진영(PC/EC),
 SNS·피드처럼 응답성 절대라면 AP 진영(PA/EL),
 한 시스템 안에서 데이터별로 다를 수도 있습니다."
```

---

## 면접 단골 질문

### Q. CAP 이 시스템 디자인에 어떻게 영향?
```
1. DB 선택 : 요구사항이 CP/AP 중 어느 쪽?
2. 캐시 무효화 : strong vs eventual
3. 멀티 리전 : 리전 간 P 발생 시?
4. 분산 락 : ZK/etcd 가 CP 이유 = 락은 정확해야
```

### Q. RDB 는 CP 인가 AP 인가?
```
단일 RDB: CA (P 없음)
Master-Slave 비동기: PA/EL
Master-Slave 반동기: PA/EC
Galera/Group Replication: PC/EC
Spanner: PC/EC (전 세계 강한 일관성)

→ "같은 RDB 도 설정 따라 분류 달라짐" 한 마디 = 시니어 시그널
```

### Q. NoSQL = AP 가 정답?
```
절반만 맞음.
AP : DynamoDB, Cassandra, Riak
CP : MongoDB(기본), HBase, ZooKeeper, etcd

→ NoSQL 도 CP/AP 다 있음. 이름 아니라 설계 철학으로 분류.
```

### Q. PA/EL 과 PC/EC 가 왜 일반적?
```
시스템 철학이 한쪽으로 통일돼야 운영·디버깅 쉬움.
"평소 약속 → 장애 시 위반" (PA/EC) 은 신뢰 무너짐.
→ 둘 중 하나 고정.
```

### Q. Eventually Consistent 가 뭐?
```
AP 시스템이 분할 회복 후 결국 일관성 도달.
"잠시 다른 값 가능, 시간 지나면 통일"
→ DNS, S3, Cassandra 대표.
```

---

## 핵심 원칙들

```
1. P 는 현실, C·A 는 선택
2. 일관성은 평소부터 비용 치러야 보장 — 장애 시만 보장 불가능
3. SLA 일관성: 사용자와의 약속은 항상 같은 방향
4. Polyglot: 한 시스템 = 데이터별 PC/PA 조합
5. Source of Truth: 원본 1개 + 파생 N개 패턴
6. 분리는 두 차원: 도메인 × 데이터 성격
7. 조직·트래픽 보고 점진 분리 (Conway's Law)
```

---

## 한 줄 요약

```
"CAP = 분산의 본질적 트레이드오프, PACELC = 정상 시까지 정밀화.
 현대 시스템 = Polyglot Persistence (메인 PC + 보조 PA 조합).
 모든 설계는 첫 질문 '정합성 vs 가용성' 에서 출발."
```

---

## 관련

- [README.md](README.md) - 시스템 디자인 인덱스
- [playbook.md](playbook.md) - STEP 1 의 CAP 질문
- [capacity_estimation.md](capacity_estimation.md)
- [caching_layers.md](caching_layers.md)
- [async_counter.md](async_counter.md)
- 후속: 일관성 모델 (Strong/Eventual/Causal) — 예정
- 후속: Replication / Sharding — 예정
- 후속: Outbox 패턴 — 메인 ↔ 보조 동기화

---

## 참고

- Eric Brewer, "Towards Robust Distributed Systems" (2000) — CAP
- Daniel Abadi, "Consistency Tradeoffs in Modern Distributed Database System Design" (2010) — PACELC
- Amazon Dynamo Paper (2007)
- Google Bigtable Paper (2006)
- Google Spanner Paper (2012)
