## **ACID vs BASE & NoSQL 분류 (Database Consistency Models & NoSQL)**

### **정의**
ACID는 정확성 우선의 트랜잭션 모델, BASE는 가용성·속도 우선의 일관성 모델. NoSQL은 BASE를 기반으로 특정 목적에 특화된 비관계형 데이터베이스 통칭.

---

### **왜 필요한가?**
모든 데이터가 같은 수준의 정확성을 필요로 하지 않는다.
- 재고 차감 → 정확해야 함 (ACID)
- 검색 결과 → 1초 전 데이터여도 괜찮음 (BASE)

**비용과 정확성은 트레이드오프** — 전부 ACID로 하면 비싸고 느리고, 전부 BASE로 하면 데이터가 깨진다. 용도에 따라 골라 쓰는 게 핵심.

---

### **핵심 개념**

#### ACID ("느려도 정확하게")

| 속성 | 의미 | 물류 예시 |
|---|---|---|
| **A**tomicity (원자성) | 전부 성공하거나 전부 실패 | 재고 차감 + 출고 지시가 한 묶음. 하나만 되면 안 됨 |
| **C**onsistency (일관성) | 트랜잭션 전후로 데이터 규칙 유지 | 재고가 음수가 되면 안 됨 |
| **I**solation (격리성) | 동시 트랜잭션이 서로 간섭 안 함 | 두 주문이 동시에 마지막 1개 재고를 차감 못 함 |
| **D**urability (지속성) | 커밋된 데이터는 영구 보존 | 서버 죽어도 출고 기록 안 날아감 |

#### BASE ("일시적으로 틀려도 빠르게, 결국엔 맞아짐")

| 속성 | 의미 | 물류 예시 |
|---|---|---|
| **B**asically **A**vailable | 기본적으로 응답은 함 | 일부 노드 죽어도 주문 조회 가능 |
| **S**oft state | 상태가 일시적으로 불일치할 수 있음 | 주문 상태가 잠깐 이전 값으로 보임 |
| **E**ventually consistent | 시간이 지나면 결국 일관성 맞아짐 | 잠시 후 최신 상태로 보정 |

```
ACID                              BASE
┌─────────────────┐              ┌─────────────────┐
│  정확성 100%     │              │  가용성 우선      │
│  속도 ↓         │              │  속도 ↑          │
│  비용 ↑         │              │  비용 ↓          │
│                 │              │                 │
│  재고, 결제,     │              │  검색, 로그,      │
│  출고확정        │              │  주문 조회        │
└─────────────────┘              └─────────────────┘
```

#### NoSQL 분류

"Not Only SQL" — SQL(관계형)의 제약을 벗어난 DB 전부를 통칭.

**공통 특징:**
- 스키마 유연 (테이블 구조 고정 안 해도 됨)
- 수평 확장 (서버 추가로 스케일 아웃)
- JOIN 없음/약함 (관계 대신 비정규화)

| DB | 분류 | 특화 | 포기한 것 | 물류 도메인 용도 |
|---|---|---|---|---|
| DynamoDB | Key-Value | 빠른 읽기/쓰기 | 복잡한 쿼리 | 재고 원장 (SLS) |
| MongoDB | Document | 유연한 스키마 | 관계/JOIN | 주문 원본 데이터 |
| Elasticsearch | 검색 엔진 | 전문 검색, 역인덱스 | 트랜잭션 | 주문/상품 통합 검색 |
| Redis | In-Memory | 속도 | 영속성 (기본) | 캐시, 분산 락, 배송사 배정 캐시 |
| Cassandra | Wide Column | 대용량 쓰기 | 읽기 유연성 | 배송 추적 이력 |

#### 비정규화와 RDB 뷰의 관계

NoSQL의 비정규화 = RDB의 뷰가 하는 역할을 "미리 합쳐서 저장"하는 것.

```
[RDB — 뷰]
주문 테이블 ──┐
고객 테이블 ──┼── JOIN ──→ VIEW (매번 조회 시 합침)
상품 테이블 ──┘

[NoSQL — 비정규화]
주문 테이블 ──┐
고객 테이블 ──┼── 미리 합침 ──→ Document (조회 시 바로 읽음)
상품 테이블 ──┘
```

- 뷰: 조회 시 매번 JOIN → 정확하지만 느릴 수 있음
- NoSQL: 저장 시 미리 합침 → 빠르지만 데이터 중복 발생

---

### **코드 예시**

```kotlin
// RDB (ACID) — 재고 차감 + 출고 기록을 하나의 트랜잭션으로
@Transactional
fun confirmOutbound(orderId: Long, quantity: Int) {
    val stock = stockRepository.findByIdForUpdate(orderId)  // 비관적 락
    require(stock.quantity >= quantity) { "재고 부족" }
    stock.quantity -= quantity
    outboundRepository.save(OutboundRecord(orderId, quantity))
}

// DynamoDB (BASE + 부분 ACID) — 재고 차감만 트랜잭션
val transactItems = listOf(
    TransactWriteItem.builder()
        .update(Update.builder()
            .tableName("stock_ledger")
            .key(mapOf("skuId" to AttributeValue.builder().s(skuId).build()))
            .updateExpression("SET quantity = quantity - :dec")
            .conditionExpression("quantity >= :dec")  // CAS
            .build())
        .build()
)
dynamoDbClient.transactWriteItems(transactItems)  // 2 WCU 소모
```

---

### **실무에서는**

#### 물류 시스템에서의 ACID/BASE 혼합 사용

```
[주문 수집]  ─── BASE (Eventually Consistent) ─── 빠르게 수집
     │
[재고 차감]  ─── ACID (트랜잭션 + CAS) ─── 정확하게 차감
     │
[출고 지시]  ─── ACID (트랜잭션) ─── 원자성 보장
     │
[배송 추적]  ─── BASE (Eventually Consistent) ─── 약간 지연 허용
     │
[검색/조회]  ─── BASE (ES 비정규화) ─── 속도 우선
```

- **재고/결제/출고확정** → RDB + ACID (정확성 필수)
- **주문 조회/검색** → ES/NoSQL + BASE (속도 우선)
- **배송 추적** → Eventually Consistent 허용 (1~2초 지연 OK)
- **재고 원장** → DynamoDB + 트랜잭션 (대규모 동시 차감 처리)

---

### **주의사항**
- NoSQL을 쓴다고 무조건 빠른 게 아님 — 쿼리 패턴에 안 맞으면 RDB보다 느림
- DynamoDB 트랜잭션은 WCU 2배 — 전부 트랜잭션으로 하면 비용 폭증
- ES를 주 저장소로 쓰면 안 됨 — 데이터 유실 가능, 반드시 원본 DB 필요
- BASE가 "정확하지 않아도 된다"는 뜻이 아님 — "결국 맞아진다"는 것. 영원히 틀리면 버그

---

### **정리**
```
- ACID = 정확성 우선 (재고, 결제), BASE = 속도/가용성 우선 (검색, 조회)
- NoSQL은 "뭘 잘할지"에 따라 종류가 갈림 (Key-Value, Document, 검색엔진 등)
- 실무에서는 ACID/BASE를 혼합 — 연산별로 필요한 수준만 적용하는 게 핵심
```

---

### **더 알아보기**
- CAP Theorem — Consistency, Availability, Partition tolerance 중 2개만 선택
- 트랜잭션 격리 수준 — READ COMMITTED, REPEATABLE READ, SERIALIZABLE
- Event Sourcing — 상태 대신 이벤트를 저장하는 패턴 (CQRS와 함께)
- DynamoDB Single Table Design — 하나의 테이블로 여러 엔티티를 관리하는 패턴
