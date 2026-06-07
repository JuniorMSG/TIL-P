---
created: 2026-05-27
updated: 2026-06-04
version: 2
understanding: 85
---

# Saga 패턴

> 분산 트랜잭션을 로컬 단계 N개 + 보상 트랜잭션으로 분해.
> 2PC 대신 사실상 표준.

---

## 왜 필요한가

### 분산 트랜잭션 문제

```
주문 처리:
  1. 주문 생성     (Order DB)
  2. 재고 차감     (Inventory DB)
  3. 결제 처리     (Payment DB)
  4. 배송 등록     (Shipping DB)
  5. 알림 발송     (Notification)

→ 5개 다른 시스템
→ 단일 DB 트랜잭션 불가
→ 중간 실패 시 일부 단계만 적용 → 데이터 불일치
```

### 2PC 한계
```
이론: Two-Phase Commit
실제:
  - 매우 느림 (모든 노드 ack)
  - 한 노드 죽으면 영원히 락
  - Kafka·NoSQL 미지원
→ 사실상 못 씀
```

→ **Saga 가 현실적 대안**.

---

## 핵심 아이디어

```
"분산 트랜잭션을 작은 로컬 트랜잭션 N개로 분해.
 실패 시 이미 성공한 단계를 보상 트랜잭션으로 되돌림."
```

### 비유 — 여행 예약
```
1. 비행기 예약 ✅
2. 호텔 예약   ✅
3. 렌터카     ❌ 실패

보상:
  → 호텔 취소
  → 비행기 취소
```

→ ACID 의 Atomicity 를 보상으로 시뮬레이션.

---

## 흐름

### 정상
```
T1 → T2 → T3 → T4 → T5  (전부 성공)
```

### 실패 시 보상 (역순)
```
T1 → T2 → T3 ❌
              ↓
C2 ← C1   (이전 단계 되돌리기)
```

### 보상 매핑

| 정상 T | 보상 C |
|---|---|
| 재고 차감 | 재고 복구 |
| 결제 승인 | 결제 환불 |
| 배송 등록 | 배송 취소 |
| 알림 발송 | 정정 알림 (불가 → 의미적 취소) |

---

## 두 방식

### 1. Choreography (안무)
```
각 서비스가 이벤트 발행, 다른 서비스가 듣고 반응

[Order] OrderCreated →
  [Inventory] InventoryReserved →
    [Payment] PaymentApproved →
      [Shipping] ShippingArranged
```

장점: 결합 약함, 분산
단점: 흐름 파악·디버깅 어려움

→ 단순한 2~3 단계 Saga.

### 2. Orchestration (지휘)
```
중앙 Orchestrator 가 각 단계 명령

[Saga Orchestrator]
  ├→ Order Service: 주문 생성
  ├→ Inventory: 재고 차감
  ├→ Payment: 결제
  └→ Shipping: 배송

실패 시 Orchestrator 가 보상 단계 실행
```

장점: 흐름 한눈에, 디버깅 쉬움
단점: Orchestrator SPOF 가능

→ **복잡한 Saga 의 표준**.

---

## 구현 예시 (Orchestration)

```java
class OrderSagaOrchestrator {
    
    void executeOrder(OrderRequest req) {
        SagaState state = new SagaState();
        
        try {
            Order order = orderService.create(req);
            state.markCompleted("ORDER_CREATED", order.getId());
            
            inventoryService.reserve(order);
            state.markCompleted("INVENTORY_RESERVED");
            
            paymentService.charge(order);
            state.markCompleted("PAYMENT_CHARGED");
            
            shippingService.arrange(order);
            state.markCompleted("SHIPPING_ARRANGED");
            
            order.complete();
            
        } catch (SagaException e) {
            compensate(state);  // 역순 보상
        }
    }
    
    void compensate(SagaState state) {
        if (state.has("SHIPPING_ARRANGED")) shippingService.cancel();
        if (state.has("PAYMENT_CHARGED")) paymentService.refund();
        if (state.has("INVENTORY_RESERVED")) inventoryService.release();
        if (state.has("ORDER_CREATED")) orderService.cancel();
    }
}
```

---

## Choreography vs Orchestration

| | Choreography | Orchestration |
|---|---|---|
| 결합 | 약함 | 중앙 집중 |
| 흐름 파악 | 어려움 | 쉬움 |
| 디버깅 | 지옥 | 가능 |
| SPOF | 없음 | Orchestrator |
| 복잡한 Saga | ❌ | ✅ |
| 추천 | 2~3단계 | 4단계+ |

→ **실무는 보통 Orchestration**.

---

## Saga + Outbox + Idempotency = 표준 조합

```
Outbox: DB 변경 + 메시지 원자성
Idempotency: 재시도 안전
Saga: 분산 단계 + 보상

→ 세 가지 = 분산 트랜잭션 정합성 황금 조합
```

---

## 함정

### 1. Isolation 없음 — Dirty Read / Lost Update

```
Saga ACID 성적표:
  A 원자성  ✅  보상 트랜잭션
  C 일관성  △   최종적(eventual)
  I 격리성  ❌  ← 구멍. 동시 사가가 서로 중간 상태 봄
  D 지속성  ✅  각 로컬 트랜잭션 커밋
```

격리성이 없어서 **dirty read, lost update, fuzzy read** 다 터질 수 있음.

```
Dirty read:
  T1 (주문 생성) ✅ → 다른 서비스가 봄 → T3 (결제) ❌ 보상
  → "취소 가능" 상태 표시 (Pending → Confirmed → Cancelled)

Lost update:
  두 사가가 동시에 같은 레코드 수정 → 한 명 게 덮여 사라짐
  → 사가는 "서비스 간 원자성"을 풀지 "동시 writer 격리"를 안 풂. 칼이 다름.
```

**대책 (Chris Richardson) — 결국 "원자 or 락":**
```
원자(레이스 회피):
  - Commutative update : SET(잔액=100) 대신 증감(잔액-=10) → 순서 무관, 덮어쓸 게 없음
락(줄세우기):
  - Semantic lock      : status=PENDING 플래그로 앱 레벨 락
  - Reread value(낙관락): 쓰기 전 version 재확인, 바뀌었으면 abort/재시도 (lost update 직격)
```
→ 사가 = 원자성 도구. lost update(격리 문제)는 **밖에서 따로** 챙겨야 함.

### 2. 보상 불가능한 작업
```
이미 발송된 이메일·SMS → 취소 불가
→ 정정 알림 ("죄송합니다, 주문 취소됨")
→ "의미적 취소"
```

### 3. 영구 실패
```
보상도 실패하면?
→ DLQ (데드 레터 큐)
→ 운영자 수동 처리
→ 알람
```

### 4. 순서 의존성
```
T1 → T2 순서 보장
→ Kafka 파티션 키 = aggregate_id
```

### 5. 멱등성 필수
```
재시도 시 중복 실행 가능
→ 모든 단계 멱등 (event_id dedup)
```

---

## 도구·프레임워크

```
Java   : Axon Framework, Eventuate Tram, Camunda
Python : Temporal
Go     : Cadence / Temporal
무관   : Temporal (Uber 발)
         AWS Step Functions
         Apache Airflow
```

→ **Temporal 이 요즘 시니어 답안 단골**.

---

## 면접 단골

### Q1. 2PC 와 차이?
```
2PC: Strong, 락, 모든 노드 ack, 느림, Kafka 미지원
Saga: Eventual, 로컬 + 보상, 빠름, 표준
```

### Q2. Choreography vs Orchestration?
```
단순(2~3단계): Choreography
복잡(4+): Orchestration
디버깅 중요: Orchestration
```

### Q3. 보상 불가 작업?
```
"의미적 취소" — 정정 메시지, 환불 API
"기술적 취소" 아님
```

### Q4. Isolation 문제?
```
Pending 상태 표시
Versioning (낙관적 락)
Saga 완료 후만 외부 노출
```

### Q5. Saga + Outbox + Idempotency 조합 이유?
```
Outbox: DB 변경 + 메시지 원자성
Idempotency: 재시도 안전
Saga: 분산 단계 + 보상
→ 분산 트랜잭션 정합성 완성
```

---

## 한 줄 정리

```
"Saga = 분산 트랜잭션을 로컬 단계 N개 + 보상으로 분해.
 2PC 대신 사실상 표준.
 Orchestration 이 복잡 케이스 일반.
 Outbox + Idempotency 결합 필수."
```

---

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-06-04 | 85% | 사가가 lost update에 부적합함을 스스로 짚음(원자성 도구 ≠ 격리 도구). 대책이 결국 "원자적 업데이트 or 락"으로 수렴함을 직접 도출. 캐시 무효화/스탬피드와 같은 뼈대로 연결 |

---

## 관련

- [README.md](README.md)
- [outbox_pattern.md](outbox_pattern.md) - 단계 간 메시지 원자성
- [idempotency.md](idempotency.md) - 각 단계 멱등 필수
- [consistency_models.md](consistency_models.md) - Eventual Consistency
- [caching_layers.md](caching_layers.md) - 무효화/스탬피드도 '원자 or 락'으로 수렴
- TIL `architecture/temporal_workflow.md`
- TIL `backend/database/concurrency_control.md` - 낙관/비관락 상세
