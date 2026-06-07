# System Design

대규모 시스템 설계 케이스 스터디 + 공통 패턴.

## 학습 목적
- 면접용 시스템 디자인 라이브 답변 능력
- 실무 아키텍처 결정 시 트레이드오프 감각

## 면접 시 평가 항목 (1시간 코스)

```
1. 요구사항 정리              ← 질문하는 능력 (가장 중요)
2. 용량 추정 (QPS, 저장)       ← 숫자 감각
3. API 설계                  ← 인터페이스 감각
4. 데이터 모델                ← DB 이해
5. 컴포넌트 분리·박스 그리기    ← 아키텍처 감각
6. 병목 → 해결책              ← 트레이드오프
7. 확장·장애 시나리오          ← 운영 감각
```

→ **코드 한 줄 안 짬**. 말과 다이어그램으로 1시간.

---

## 케이스 스터디

| 시스템 | 핵심 키워드 | 파일 |
|---|---|---|
| URL Shortener (bit.ly) | Snowflake + Base62, CDN, 비동기 카운터 | [url_shortener.md](url_shortener.md) |
| 검색 자동완성 | Trie + 캐시 + 인기도 | _(예정)_ |
| 채팅 시스템 | WebSocket + MQ + 영구저장 | _(예정)_ |
| 뉴스피드 | Fan-out + Top-K + 캐시 | _(예정)_ |
| 결제 시스템 | 멱등성 + Saga + Outbox | _(예정)_ |
| 알림 시스템 | Push/Pull + Queue | _(예정)_ |

---

## 플레이북 (가장 먼저 읽을 것)

- [**playbook.md**](playbook.md) — 모든 시스템 디자인에 적용하는 7-STEP 순서

## 기반 이론 (0번 질문)

- [**cap_pacelc.md**](cap_pacelc.md) — CAP / PACELC + Polyglot Persistence
- [**consistency_models.md**](consistency_models.md) — 일관성 7가지 강도 (Strong/Eventual/Causal/RYW)

## 데이터 분산 (OLTP)

- [**replication.md**](replication.md) — Master-Slave, 동기/비동기, Read Replica, Failover
- [**sharding.md**](sharding.md) — Partitioning vs Sharding, 도메인·키, 마스터 데이터

## 데이터 분리 (운영 vs 분석)

- [**olap_oltp.md**](olap_oltp.md) — OLTP vs OLAP, Outbox/CDC/ETL, CQRS, Star Schema

## 분산 트랜잭션 3종 세트

- [**outbox_pattern.md**](outbox_pattern.md) — DB↔Kafka 원자성, Dual Write Problem
- [**idempotency.md**](idempotency.md) — 멱등성, Idempotency Key
- [**saga.md**](saga.md) — 분산 트랜잭션 보상, Orchestration/Choreography

## ID 생성·분산 알고리즘

- [**snowflake_id.md**](snowflake_id.md) — 64bit 분산 ID (Twitter)
- [**consistent_hashing.md**](consistent_hashing.md) — Hash Ring, vnode

## 트래픽 분산

- [**load_balancer.md**](load_balancer.md) — L4/L7, 알고리즘, Health Check

## 안정성 (Resilience)

- [**resilience_patterns.md**](resilience_patterns.md) — Retry/Timeout/Backoff/Bulkhead/Fallback 전체
- [**circuit_breaker.md**](circuit_breaker.md) — 외부 호출 차단, 3 상태
- [**failover.md**](failover.md) — Failover/Failback + RTO/RPO
- [**rate_limiter.md**](rate_limiter.md) — Token Bucket, 분산 카운터

## 메시지·데이터 운영

- [**fan_out.md**](fan_out.md) — Fan-out on Write/Read, Pub/Sub
- [**backfill.md**](backfill.md) — 과거 데이터 채우기

## 다이어그램 표기

- [**c4_model.md**](c4_model.md) — Container Diagram (Level 2) 표준

## 공통 패턴 (모든 시스템 디자인의 기본)

| 패턴 | 한 줄 요약 | 파일 |
|---|---|---|
| 용량 추정 | QPS·저장량 계산 공식 | [capacity_estimation.md](capacity_estimation.md) |
| 캐시 계층 | CDN → Redis → DB 우선순위 | [caching_layers.md](caching_layers.md) |
| 확장성 | "10배" 분기, scale-up/out, replica/shard | [scalability.md](scalability.md) |
| 비동기 카운터 | 동기 처리 회피의 절대 표준 | [async_counter.md](async_counter.md) |

→ 이 3개는 **거의 모든 케이스에서 등장**. 외워둘 것.

---

## 핵심 인용

> "There are only two hard things in CS: cache invalidation and naming things."
> — Phil Karlton

> "It depends." — 시스템 디자인 면접의 정답 시작

---

## 참고

- *System Design Interview* (Alex Xu) Vol.1·2
- ByteByteGo 유튜브
- github.com/donnemartin/system-design-primer
- 면접 8주 커리큘럼: `msg-ai-context/plans/interview/면접_8주_커리큘럼.md`
