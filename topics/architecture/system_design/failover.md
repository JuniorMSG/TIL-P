# Failover & RTO/RPO

> 장애 시 대체 노드 자동 전환 (Failover) + 재해 복구 정량 지표 (RTO/RPO).
> 가용성 보장의 핵심.

---

## Failover — 죽은 노드 → 대체 노드 전환

```
Fail (실패) + Over (넘어감) = "장애 전환"

Primary 죽음 → Replica 자동 승격 → 서비스 계속
```

### 동작 흐름 (Single-Leader)
```
정상: [Primary] (쓰기) → 복제 → [Replica × 3]

Primary 죽음:
  1. 모니터링이 heartbeat 끊김 감지 (수 초)
  2. 가장 최신 Replica 선택
  3. 새 Primary 로 승격 (Promotion)
  4. 클라이언트 재라우팅
  5. 옛 Primary 회복 → Replica 로 강등
```

---

## Coordinator — 누가 결정하나

```
옵션 1: 외부 Coordinator
  ZooKeeper / etcd / Sentinel (Redis)

옵션 2: DB 내장
  MongoDB Replica Set, MySQL Group Replication

옵션 3: 클라우드 매니지드
  AWS RDS Multi-AZ, GCP Cloud SQL HA
```

→ **외부 Coordinator 가 가장 안전** (단독 의사결정 위험 X).

---

## Split Brain — 최악 시나리오

```
네트워크 분할 시:
  서울: "Primary 죽음" → Replica 승격
  미국: "Primary 살아있음" → 옛 Primary 유지

→ 두 Primary 동시 동작 → 양쪽 다른 데이터 → 충돌
```

### 방지
```
Quorum: 3대 중 2대 합의해야 Failover (한쪽 분할은 의사결정 못 함)
Fencing: 옛 Primary 디스크/네트워크 차단
STONITH: 강제 전원 차단
```

→ **Split Brain = 분산 시스템 최악**. 항상 대비.

---

## Failover 종류 (Standby)

```
Hot Standby:
  Replica 실시간 복제, 즉시 승격
  RTO 수 초~수십 초, 비용 큼

Warm Standby:
  주기 백업 (1분마다), 약간 옛 데이터
  RTO 수 분, 중간 비용

Cold Standby:
  백업만 보관, 평소 안 띄움
  RTO 수십 분~몇 시간, 비용 적음
```

---

## Failover vs Failback

```
Failover: 정상 → 장애 → 대체 노드 전환
Failback: 복구 후 → 원래 노드로 복귀

→ Failback 도 데이터 동기화·다운타임 주의
```

---

## RTO / RPO — DR 정량 지표

### 정의
```
RTO (Recovery Time Objective):
  "장애 → 복구까지 허용 시간" = 다운타임

RPO (Recovery Point Objective):
  "손실해도 OK 한 데이터 시간" = 백업 주기
```

### 시간축 그림
```
   [백업]      [장애]              [복구]
     │           │                   │
     │← RPO →│   │←      RTO       →│
     │ 손실    │  │   복구 작업      │
─────●────────●──●───────────────────●────→

RPO: 백업~장애 = 손실 데이터양
RTO: 장애~복구 = 다운타임
```

→ **RPO = 데이터 손실, RTO = 다운타임**. 별개.

---

## RTO/RPO 비교

| | RTO | RPO |
|---|---|---|
| 의미 | 다운타임 허용 | 데이터 손실 허용 |
| 관점 | 가용성 | 데이터 무결성 |
| 개선 | 빠른 Failover (Hot) | 동기 복제 |
| 비용 | Hot Standby | 동기 복제 인프라 |

---

## 비즈니스별 SLA 예시

```
결제·은행:
  RTO 30초 / RPO 0초
  → 동기 복제 + Hot Standby (비용 큼)

일반 SaaS:
  RTO 5분 / RPO 1분
  → 반동기 + Auto Failover

사내 도구:
  RTO 1시간 / RPO 1일
  → 야간 백업

분석:
  RTO 1일 / RPO 1시간
  → 백업 + 재실행
```

---

## RPO 0 / RTO 0 — 극한

```
RPO 0 (손실 0):
  동기 복제 (모든 Replica ack)
  → Spanner, RDS Multi-AZ, Galera
  → latency 비용 큼

RTO 0 (다운타임 0):
  Active-Active (여러 노드 항상 트래픽)
  → DynamoDB Global, Spanner
  → 가장 비싼 구성
```

---

## SLI / SLO / SLA 관계

```
SLI (Indicator): 실제 측정값 (uptime, latency)
SLO (Objective): 목표 (99.99%, RTO 1분)
SLA (Agreement): 사용자와 계약 (위반 시 환불)

RTO·RPO = SLO 의 일부
```

---

## 어디서 쓰이나

```
DB: MySQL Primary-Replica, RDS Multi-AZ, MongoDB Replica Set
캐시: Redis Sentinel, Redis Cluster
MQ: Kafka (파티션 Leader 선출), RabbitMQ Mirrored
LB: AWS ELB, Nginx + Keepalived
리전: Multi-Region Active-Standby, Route53 Failover
```

---

## 면접 단골

### Q1. Failover 동작?
```
Primary 죽음 감지 → 최신 Replica 승격 → 재라우팅
```

### Q2. Split Brain 방지?
```
Quorum / Fencing / STONITH / 외부 Coordinator
```

### Q3. RTO vs RPO?
```
RTO = 복구 시간 (다운타임)
RPO = 손실 시간 (데이터)
별개. 비즈니스 가치 따라 차등.
```

### Q4. RPO 0 달성?
```
동기 복제 (모든 Replica ack)
→ Spanner, RDS Multi-AZ
→ latency 비용 큼
```

### Q5. Hot/Warm/Cold Standby?
```
Hot: 즉시 승격, 비싸지만 빠름
Warm: 주기 백업, 중간
Cold: 백업만, 새로 띄움, 저렴
```

---

## 한 줄 정리

```
"Failover = 장애 시 대체 노드 자동 전환 (Coordinator 결정, Split Brain 방지).
 RTO = 다운타임 허용, RPO = 데이터 손실 허용.
 RPO 0 = 동기 복제, RTO 0 = Active-Active.
 비즈니스 도메인별 SLO 차등."
```

---

## 관련

- [README.md](README.md)
- [replication.md](replication.md) - Failover 의 기반 (복제)
- [resilience_patterns.md](resilience_patterns.md) - 노드 수준 안정성
- [circuit_breaker.md](circuit_breaker.md) - 시간 스케일 보완
