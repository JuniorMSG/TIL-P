# Replication (복제)

> 여러 노드에 같은 데이터 복사본. 가용성·확장성·재해복구의 기반.

---

## 왜 필요한가

```
단일 DB 위험:
  ❌ 서버 죽으면 전체 다운
  ❌ 백업 복구에 수 시간
  ❌ 읽기 트래픽 폭주 시 한계

복제 도입:
  ✅ Failover (1대 죽어도 다른 노드)
  ✅ Read Replica (읽기 분산)
  ✅ Geo-Replication (지역 분산)
  ✅ 백업·분석용 (→ OLAP 연계)
```

→ 운영 DB 는 거의 무조건 복제. 단일 인스턴스는 MVP·개발 환경만.

---

## 핵심 구조 — Single-Leader (= Master-Slave = Primary-Replica)

```
[Primary / Master / Leader]   ← 쓰기 전담
   ↓ 복제
[Replica × N]                  ← 읽기 분담, Failover 대기
```

### 이름 4가지 (다 같은 의미)

| 옛 표현 | 새 표현 (권장) | 사용 예 |
|---|---|---|
| Master-Slave | Primary-Replica | MySQL, Redis |
| Primary-Secondary | - | MongoDB |
| Leader-Follower | - | Kafka, etcd |

→ 면접에선 **Primary-Replica** 또는 **Leader-Follower** 권장.

---

## 복제 방식 3가지

### 1. 동기 (Synchronous)
```
Primary commit:
  ① Primary 디스크 기록
  ② 모든 Replica 에 전송
  ③ 전원 ack 받음
  ④ 클라이언트 응답

장점: 강한 일관성 (PC/EC)
단점: 매우 느림, 1대 Replica 죽으면 멈춤
사용: Spanner, MySQL Galera, PostgreSQL Sync
```

### 2. 비동기 (Asynchronous)
```
Primary commit:
  ① Primary 디스크 기록
  ② 즉시 응답
  ③ 나중에 Replica 전송

장점: 빠름 (PA/EL)
단점: Replication Lag, Primary 죽으면 손실 위험
사용: MySQL 기본, Redis 기본, Cassandra
```

### 3. 반동기 (Semi-Synchronous)
```
Primary commit:
  ① Primary 디스크 기록
  ② 1대 이상 Replica ack
  ③ 응답
  ④ 나머지는 비동기

장점: 적당한 균형 (PA/EC)
단점: 1대 ack 라 강한 보장 아님
사용: MySQL Semi-Sync, Kafka ISR (min.insync.replicas)
```

---

## 비교 표

| 방식 | 일관성 | latency | 손실 위험 | 가용성 |
|---|---|---|---|---|
| 동기 | Strong | 매우 큼 | 0 | 낮음 |
| 반동기 | Mostly Strong | 큼 | 매우 낮음 | 중간 |
| 비동기 | Eventual | 최소 | 낮음 (수 초) | 높음 |

---

## 토폴로지 3가지

### 1. Single-Leader (가장 흔함)
```
[Primary] → [Replica × N]

장점: 단순, 일관성 쉬움
단점: Primary SPOF, 쓰기 확장 못 함
```

### 2. Multi-Leader
```
[Leader 1] ←→ [Leader 2] ←→ [Leader 3]

장점: 쓰기 확장, 글로벌 분산
단점: 충돌 처리 어려움
사용: Cassandra, Riak, DynamoDB Global
```

### 3. Leaderless (Peer-to-Peer)
```
모든 노드 대등.
클라이언트가 N개 노드에 동시 쓰기.
W + R > N 으로 Quorum 보장.

사용: Cassandra, Dynamo
```

---

## Read Replica 활용

```
[Primary]  ← 쓰기 100 QPS
   ↓ 복제
[Replica × 10]  ← 읽기 10,000 QPS 분산
```

→ **읽기:쓰기 = 100:1** 같은 케이스에 최적.

### Replication Lag 문제
```
Primary → Replica 복제에 시간 (ms~수 초)
→ Replica 에서 옛 데이터 보일 수 있음

해결:
  - 본인 데이터는 Primary 에서 (Read-Your-Writes)
  - 비중요 읽기만 Replica
  - Lag 모니터링 + 임계 알림
```

→ [consistency_models.md](consistency_models.md) 의 Read-Your-Writes 가 여기서 등장.

---

## Failover

```
Primary 죽으면:
  1. 모니터링 감지 (ZooKeeper, Sentinel)
  2. Replica 중 하나 승격 (Promotion)
  3. 클라이언트 새 Primary 로 라우팅
  4. 옛 Primary 회복 시 Replica 로 강등
```

### Split Brain — 최악 시나리오
```
네트워크 분할 → 두 Primary 동시 동작
→ 양쪽에 다른 데이터 쌓임
→ 합칠 때 충돌

방지:
  - Quorum (과반수 합의)
  - Fencing (옛 Primary 강제 종료)
  - 단일 Coordinator (ZK/etcd)
```

→ 면접 단골 함정.

---

## 실제 시스템 매핑

| 시스템 | 토폴로지 | 방식 |
|---|---|---|
| MySQL (기본) | Single-Leader | 비동기 |
| MySQL Galera | Multi-Leader | 동기 |
| PostgreSQL | Single-Leader | 동기/비동기 선택 |
| Redis | Single-Leader | 비동기 |
| Redis Sentinel | + Failover | 비동기 |
| MongoDB Replica Set | Single-Leader | 비동기 + Quorum |
| Cassandra | Leaderless (Peer) | Tunable (W+R) |
| DynamoDB | Multi-Leader (글로벌) | Tunable |
| Spanner | Multi-Leader + TrueTime | 동기 (Paxos) |
| Kafka | Single-Leader per partition | ISR |
| Elasticsearch | Primary-Replica Shard | 동기 |

---

## 면접 단골 5개

### Q1. Master-Slave 와 Multi-Master 어떻게 선택?
```
Single-Leader:
  - 쓰기 적고 읽기 많을 때
  - 일관성 보장 쉬움
  - 90% 케이스

Multi-Leader:
  - 글로벌 지역별 쓰기
  - 쓰기 확장 필요 (충돌 OK 한 경우만)
```

### Q2. 비동기 복제 위험?
```
- 데이터 손실 (Primary 죽기 직전 쓰기)
- 일관성 약함 (Replica 옛 값)

대응: 반동기, 자주 백업, Lag 모니터링
```

### Q3. Split Brain 방지?
```
Quorum / Fencing / 단일 Coordinator (ZK/etcd)
```

### Q4. Replication Lag 줄이기?
```
- 네트워크 최적화 (같은 DC)
- 작은 트랜잭션
- 병렬 복제 (MySQL 8+)
```

### Q5. 읽기 분산 어떻게?
```
- App: 본인 데이터→Primary, 통계→Replica
- Proxy (ProxySQL, MaxScale): SELECT 자동 라우팅
```

---

## 한 줄 정리

```
"Replication = 같은 데이터 복사본 여러 노드.
 Single-Leader + 비동기 가 표준, 강한 일관성은 동기.
 핵심 함정: Split Brain, Replication Lag, 손실."
```

---

## 관련

- [README.md](README.md)
- [cap_pacelc.md](cap_pacelc.md) - 복제 방식과 PACELC
- [consistency_models.md](consistency_models.md) - Read-Your-Writes, Replica Lag
- [sharding.md](sharding.md) - 쓰기 확장 (다음 단계)
