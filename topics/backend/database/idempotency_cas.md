## **멱등성과 CAS (Idempotency & Compare-And-Set)**

### **정의**
멱등성은 같은 요청을 여러 번 실행해도 결과가 동일한 성질. CAS는 "현재 값이 예상과 같으면 변경"하는 동시성 제어 패턴.

---

### **왜 필요한가?**
분산 시스템에서는 네트워크 장애, 재시도, 중복 요청이 일상적으로 발생한다.
- 결제 API가 타임아웃 → 클라이언트 재시도 → 2번 결제?
- 재고 차감 요청 2번 도달 → 2번 차감?
- 100명이 동시에 마지막 1개 재고 차감 → 재고 -99?

멱등성과 CAS는 이런 문제를 방지하는 핵심 도구.

---

### **핵심 개념**

#### 멱등 vs 비멱등

```
✅ 멱등 — 몇 번 해도 결과 동일
SET status = 'CONFIRMED'        // 10번 실행해도 CONFIRMED
SET address = '서울시 강남구'     // 10번 실행해도 같은 주소

❌ 비멱등 — 할 때마다 결과 달라짐
SET quantity = quantity - 1      // 10번 실행하면 10 차감
SET count = count + 1            // 10번 실행하면 10 증가
```

**핵심: 절대값으로 쓰면 멱등, 상대값(+1, -1)으로 쓰면 비멱등**

#### 멱등성 보장 방법 (비용순)

```
비용 낮음                                          비용 높음
안전성 낮음                                        안전성 높음
────────────────────────────────────────────────────────→

절대값      UPSERT     토큰/시퀀스    멱등키      CAS     CAS+트랜잭션
덮어쓰기                                                     
```

#### 범용 패턴

| 순위 | 방법 | 원리 | 적합한 상황 |
|---|---|---|---|
| 1 | **절대값 덮어쓰기** | 같은 값 몇 번 써도 같음 | 상태 변경, 메타데이터 |
| 2 | **UPSERT** | 있으면 업데이트, 없으면 삽입 | 데이터 동기화 |
| 3 | **토큰/시퀀스** | 이미 처리된 번호면 skip | Kafka offset, 이벤트 처리 |
| 4 | **멱등키** | 요청 ID 저장, 중복이면 거부 | API 중복 호출 방지 |
| 5 | **CAS** | 현재 값 확인 후 변경 | 동시 수정 방지 |
| 6 | **CAS + 트랜잭션** | CAS + 여러 연산 원자성 | 재고 차감 + 원장 기록 |

#### 특정 기술/레이어 특화 패턴

| 방법 | 원리 | 적합한 상황 |
|---|---|---|
| **DB 유니크 제약** | 중복 INSERT 자체를 DB가 거부 | `UNIQUE(order_id, event_type)` — 이벤트 중복 적재 방지 |
| **분산 락** | 처리 중 다른 요청 진입 차단 | Redis Lock — 배치 중복 실행 방지 |
| **ETag / If-Match** | HTTP 헤더로 버전 체크 후 수정 | REST API 조건부 업데이트 |
| **Content Hash** | 요청 본문 해시로 중복 감지 | 같은 내용의 요청이면 skip |
| **Kafka Exactly-Once** | 프로듀서 레벨에서 중복 발행 방지 | `enable.idempotence=true` — 이벤트 중복 발행 방지 |

**범용 패턴은 어디서든 적용 가능, 특화 패턴은 특정 기술 스택에서 제공하는 기능을 활용.** 본질은 모두 "이미 했으면 다시 안 한다"로 같다.

**선택 기준: "동시에 같은 데이터를 건드리냐?"**

| 상황 | 적합한 방법 |
|---|---|
| 동시성 없음, 단순 저장 | 절대값 덮어쓰기 |
| 중복 요청만 막으면 됨 | 멱등키 / UPSERT |
| 동시에 같은 값을 수정 | CAS |
| 동시 수정 + 여러 테이블 원자성 | CAS + 트랜잭션 |

#### CAS (Compare-And-Set) 상세

```
요청 A: "재고 10이면 9로 바꿔"  ──→ 성공 ✅ (10 → 9)
요청 B: "재고 10이면 9로 바꿔"  ──→ 실패 ❌ (이미 9임)

┌──────────────────────────────────────┐
│  현재 값 = 10                        │
│                                      │
│  요청 A: Compare(10) → Match!        │
│          Set(9) → 성공               │
│                                      │
│  현재 값 = 9                         │
│                                      │
│  요청 B: Compare(10) → Mismatch!     │
│          → 실패 (재시도 필요)         │
└──────────────────────────────────────┘
```

---

### **코드 예시**

```kotlin
// 1. 절대값 덮어쓰기 (가장 단순)
fun updateStatus(orderId: Long) {
    orderRepository.updateStatus(orderId, "CONFIRMED")
    // 10번 호출해도 결과 동일
}

// 2. 멱등키 (API 중복 방지)
fun processPayment(requestId: String, amount: Long) {
    if (idempotencyKeyRepository.exists(requestId)) {
        return  // 이미 처리된 요청
    }
    paymentService.charge(amount)
    idempotencyKeyRepository.save(requestId)
}

// 3. CAS (동시성 제어 — JPA 낙관적 락)
@Entity
class Stock(
    @Version
    var version: Long = 0,
    var quantity: Int
)

@Transactional
fun decreaseStock(skuId: Long) {
    val stock = stockRepository.findById(skuId)
    stock.quantity -= 1
    stockRepository.save(stock)  // version 불일치 시 OptimisticLockException
}

// 4. DynamoDB CAS (ConditionExpression)
dynamoDbClient.updateItem(
    UpdateItemRequest.builder()
        .tableName("stock_ledger")
        .key(mapOf("skuId" to attr(skuId)))
        .updateExpression("SET quantity = quantity - :dec")
        .conditionExpression("quantity >= :dec")  // Compare
        .expressionAttributeValues(mapOf(":dec" to attr(1)))
        .build()
)
// 조건 불일치 → ConditionalCheckFailedException
```

---

### **실무에서는**

#### 물류 시스템 멱등성 적용 맵

```
[주문 수집]
  └─ UPSERT — 같은 주문 2번 수신돼도 1건만 생성

[재고 차감]
  └─ CAS + 트랜잭션 — 동시 주문 100건이 같은 SKU 차감해도 안전

[출고확정]
  └─ 멱등키 — 같은 컷오프 2번 실행돼도 중복 출고 안 됨

[배송사 API 호출]
  └─ 멱등키 — 송장 발급 재시도해도 2장 안 나옴

[Kafka 이벤트 처리]
  └─ 토큰/시퀀스 — offset 기반으로 이미 처리된 이벤트 skip

[상태 업데이트]
  └─ 절대값 덮어쓰기 — SET status = '출고완료' (몇 번이든 같음)
```

#### DynamoDB WCU 비용 고려

| 연산 | 방식 | WCU | 물류 예시 |
|---|---|---|---|
| 상태 변경 | 일반 쓰기 | 1 | 배송 상태 업데이트 |
| 재고 차감 | CAS | 1 (성공 시) | 단건 차감 |
| 재고 차감 + 원장 | CAS + 트랜잭션 | 2 | 차감 + 이력 원자적 기록 |

**주의: CAS 실패해도 WCU 소모됨** — 동시성 높으면 실패 비용도 고려해야 함

---

### **주의사항**
- CAS 실패 시 **재시도 로직 필수** — 실패하면 최신 값 다시 읽고 재시도
- 멱등키는 **만료 관리 필요** — 영원히 쌓이면 저장소 부담
- `quantity = quantity - 1`은 비멱등이지만 CAS로 감싸면 **안전한 비멱등** 가능
- DynamoDB 트랜잭션은 **최대 100개 항목** 제한 — 대량 처리 시 청크 분할

---

### **정리**
```
- 절대값으로 쓰면 멱등, 상대값이면 비멱등. 비멱등은 CAS로 보호
- 동시성 없으면 싼 방법, 동시에 같은 데이터 건드리면 비싼 방법 필요
- 물류에서는 연산별로 다른 전략 적용 — 재고는 CAS, 상태는 덮어쓰기, API는 멱등키
```

---

### **더 알아보기**
- 낙관적 락 vs 비관적 락 — CAS(낙관적) vs SELECT FOR UPDATE(비관적)
- Kafka Exactly-Once Semantics — 프로듀서/컨슈머 레벨 멱등성
- Saga 패턴의 보상 트랜잭션 — 분산 환경에서 롤백 대신 보상
- DynamoDB Single Table Design — 트랜잭션 범위 최소화 전략
