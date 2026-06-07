# Outbox 패턴

> DB 변경 + 메시지 발행을 원자적으로 묶는 패턴.
> 분산 시스템 도메인 간 데이터 동기화의 표준.

---

## 왜 필요한가 — Dual Write Problem

```
주문 생성 시:
  1. orders 테이블 INSERT
  2. Kafka "OrderCreated" 이벤트 발행

이 둘이 원자적이지 않으면?
```

### 실패 시나리오

```
시나리오 A: DB ✅ + Kafka ❌
  → 주문은 있는데 알림·재고·OLAP 동기화 안 됨

시나리오 B: DB ❌ + Kafka ✅
  → 존재하지 않는 주문 알림 ("유령 주문")

시나리오 C: 둘 다 ✅ 인데 timeout → 재시도
  → 중복 처리
```

→ **두 시스템 간 원자성 불가능** → Outbox 가 해결.

---

## 핵심 아이디어

```
"메시지를 DB 안에 같이 저장하자"

같은 DB 트랜잭션 안에서:
  1. 비즈니스 데이터 INSERT (orders)
  2. 발행할 이벤트도 outbox 테이블 INSERT

→ DB 트랜잭션 ACID 보장
→ 둘 다 성공 또는 둘 다 실패
```

### Relay 가 Kafka 로 발행

```
[App] 트랜잭션:
  INSERT orders + INSERT outbox

[Outbox Relay] - 폴링 또는 CDC
  → Kafka publish
  → outbox 의 published_at 갱신 (또는 삭제)
```

---

## 테이블 설계

```sql
CREATE TABLE outbox (
  id              BIGINT AUTO_INCREMENT PRIMARY KEY,
  aggregate_type  VARCHAR(100) NOT NULL,   -- "Order", "Payment"
  aggregate_id    BIGINT       NOT NULL,
  event_type      VARCHAR(100) NOT NULL,   -- "OrderCreated"
  payload         JSON         NOT NULL,
  created_at      DATETIME     DEFAULT CURRENT_TIMESTAMP,
  published_at    DATETIME     NULL,

  INDEX idx_unpublished (published_at, created_at)
);
```

---

## 비즈니스 코드 (Spring)

```java
@Transactional
public void createOrder(OrderRequest req) {
    // 1. 비즈니스 저장
    Order order = orderRepository.save(new Order(req));
    
    // 2. 같은 트랜잭션에서 outbox 저장
    outboxRepository.save(new OutboxEvent(
        "Order",
        order.getId(),
        "OrderCreated",
        toJson(order)
    ));
    // → 한 트랜잭션 commit, 둘 다 성공
}
```

→ **한 트랜잭션, 한 DB**. ACID 자동 보장.

---

## Relay 방식

### 1. Polling (단순)
```java
@Scheduled(fixedDelay = 1000)  // 1초마다
public void publishOutbox() {
    List<OutboxEvent> events = outboxRepo
        .findByPublishedAtIsNull(100);
    
    for (OutboxEvent e : events) {
        kafkaTemplate.send(e.getEventType(), e.getPayload());
        e.setPublishedAt(LocalDateTime.now());
        outboxRepo.save(e);
    }
}
```

장점: 단순, 인프라 추가 없음
단점: 폴링 비용, 1초 지연

### 2. CDC (Debezium)
```
MySQL binlog → Debezium → Kafka Connect → 토픽
```

장점: 거의 실시간 (ms)
단점: Debezium 인프라 운영

→ **실무 표준**.

### 3. Trigger 기반
```
DB Trigger → App 알림
```
거의 안 씀 (DB 부담).

---

## 동작 흐름

```
1. 클라이언트 요청
2. App 트랜잭션:
   INSERT orders + INSERT outbox → Commit
3. Relay (Polling or CDC):
   outbox → Kafka publish
   outbox.published_at 갱신
4. Consumer 처리:
   알림 / 재고 / OLAP 동기화
```

→ **2 와 4 비동기**. 클라이언트는 2단계까지만 기다림.

---

## 장점

```
✅ 원자성 보장 (DB 트랜잭션)
✅ Dual Write Problem 해결
✅ 재시도 안전 (published_at 으로 dedup)
✅ Audit 로그 (outbox 자체가 이력)
✅ CDC 호환 (Debezium)
✅ 인프라 추가 최소
```

---

## 단점·함정

### 1. Eventual Consistency
```
Polling 1초 지연 또는 CDC 수 ms
→ "즉시 알림" 보장 X
```

### 2. Outbox 테이블 부피
```
이벤트 누적 → 테이블 큼
→ 정기 삭제 (cron) 또는 파티셔닝
```

### 3. Duplicate Events
```
Relay 가 Kafka publish 후 published_at 갱신 직전 죽으면
→ 재시작 시 같은 이벤트 다시 publish
→ Consumer 멱등성 필수
```

### 4. 순서 보장
```
multi-aggregate 순서 어려움
→ Kafka 파티션 키 = aggregate_id
→ 같은 도메인은 같은 파티션 → 순서 보장
```

---

## Consumer 멱등성 (필수)

```
[OrderCreated event_id=123]

Consumer:
  if processedEvents.contains(123):
    return  // 이미 처리

  processOrder(event)
  processedEvents.add(123)
```

→ event_id 기반 dedup. [idempotency.md](idempotency.md) 참고.

---

## 비교 — 다른 패턴

| 패턴 | 원자성 | 복잡도 | 사용처 |
|---|---|---|---|
| Dual Write 직접 | ❌ | 낮음 | 안 좋은 패턴 |
| 2PC | ✅ | 매우 높음 | 거의 안 씀 (Kafka 미지원) |
| **Outbox** | **✅** | **중간** | **표준** |
| Saga | ✅ (보상) | 높음 | 멀티 도메인 |
| Event Sourcing | ✅ | 매우 높음 | 특수 |

→ **Outbox = 가장 균형**.

---

## 실무 사례

```
LinkedIn  : Kafka + Outbox 기반
Netflix   : Outbox + Kafka Connect
```

---

## 면접 단골

### Q1. 왜 그냥 Kafka publish 안 하고?
```
Dual Write Problem.
DB INSERT 와 Kafka publish 분리 시 한쪽 실패 → 불일치.
Outbox 는 DB 트랜잭션 안에서 원자성 보장.
```

### Q2. 2PC 와 차이?
```
2PC: 강한 일관성, 매우 느림, Kafka 미지원
Outbox: Eventual Consistency 양보, 단순, 표준
```

### Q3. Relay 방식 선택?
```
Polling: 단순, 1초 지연 OK
CDC: 실시간 필요
```

### Q4. Consumer 멱등성?
```
event_id 기반 dedup (Redis SET, DB 테이블)
또는 비즈니스 로직 멱등 (UPSERT 등)
```

### Q5. outbox 테이블 부피?
```
published_at NOT NULL 인 것 정기 삭제
파티셔닝 (시간 단위)
아카이브 후 삭제
```

---

## 한 줄 정리

```
"Outbox = DB 변경 + 이벤트를 한 트랜잭션에 묶어 원자성 보장.
 Dual Write Problem 표준 해법.
 Polling 또는 CDC 로 Kafka 발행. Consumer 멱등."
```

---

## 관련

- [README.md](README.md)
- [idempotency.md](idempotency.md) - Consumer 멱등성
- [saga.md](saga.md) - Outbox + Saga 결합
- [olap_oltp.md](olap_oltp.md) - OLTP → OLAP 연결
- [consistency_models.md](consistency_models.md) - Eventual Consistency
