## **OMS에서 Kafka를 쓰는 이유 (Why Kafka in OMS)**

### **정의**
OMS(Order Management System)에서 시스템 간 비동기 메시징을 위해 Kafka를 사용하며, 파티션 키 전략으로 메시지 순서를 보장한다.

---

### **왜 필요한가?**
OMS는 주문 → 출고 → 입고 → 정산까지 **여러 외부 시스템(WMS, ERP, 채널)과 데이터를 주고받아야** 한다. 직접 API 호출로 연동하면 한쪽 장애가 전체로 전파되고, 대량 주문 시 처리량을 감당할 수 없다.

---

### **핵심 개념**

#### 1. Kafka를 쓰는 4가지 이유

**① 시스템 간 결합도 낮추기 (Decoupling)**
```
직접 호출 (강결합):
  OMS → API 호출 → WMS    ← WMS 죽으면 OMS도 에러

Kafka 도입 (약결합):
  OMS → [Kafka] → WMS     ← WMS 죽어도 메시지는 Kafka에 보관
```
- 한쪽 장애가 전체로 전파되지 않음
- 시스템 추가/제거가 자유로움 (Consumer만 붙이면 됨)

**② 대량 주문 처리 (Backpressure)**
```
세일 기간 주문 폭주:

동기 처리:  [주문1] → 처리 → [주문2] → 처리 → ... → 타임아웃 💥

Kafka:     [주문1, 주문2, 주문3, ...] → Kafka에 쌓임
           Consumer가 자기 속도로 처리 → 안정적 ✅
```

**③ 이벤트 순서 보장 (Ordering)**
- Kafka는 **파티션 내에서** 메시지 순서를 보장
- 같은 키 → 같은 파티션 → 순서대로 소비

**④ 재처리 가능 (Replayability)**
- 메시지를 디스크에 보관 (retention 기간 동안)
- 처리 실패 시 offset을 되돌려서 재소비 가능
- API 호출은 실패하면 날아가지만, Kafka는 남아있음

---

#### 2. 메시지 유실 방지 (Durability)

주문 같은 메시지는 절대 유실되면 안 된다. Kafka는 3겹으로 보호한다.

**① 디스크 저장 + 복제 (Replication)**
```
브로커1 (Leader):   [주문1] [주문2] [주문3]  ← 디스크에 저장
브로커2 (Replica):  [주문1] [주문2] [주문3]  ← 복제본
브로커3 (Replica):  [주문1] [주문2] [주문3]  ← 복제본

브로커1 죽어도 → 브로커2가 Leader 승격 → 메시지 살아있음
```

**② Producer 확인 (acks)**
```
acks=0   → 보내고 끝 (유실 가능)        ← 로그용
acks=1   → Leader 저장 확인             ← 보통
acks=all → 모든 Replica 저장 확인       ← 주문처럼 중요한 메시지
```

**③ Consumer 오프셋 관리**
```
Consumer가 처리 완료해야 오프셋 커밋
→ 처리 중 죽으면 오프셋 안 올라감
→ 재시작 시 마지막 커밋 지점부터 다시 소비
```

---

#### 3. Dead Letter Queue (DLQ) - 실패 메시지 격리

재시도해도 해결 안 되는 메시지는 **DLQ 토픽**으로 격리한다.

```
정상:  토픽 → Consumer → 처리 완료 ✅

실패:  토픽 → Consumer → 실패 → 재시도(3회) → 또 실패
                                    ↓
                              DLQ 토픽으로 이동
                                    ↓
                         원인 파악 후 수동/자동 재처리
```

**DLQ가 필요한 이유**:
- 한 건의 실패 메시지가 전체 Consumer를 막으면 안 됨
- 격리 후 나머지 정상 메시지는 계속 처리
- DLQ에 쌓인 메시지는 모니터링/알림으로 감지해서 대응

---

#### 2. 파티션 키로 순서 보장하는 원리

```
                    ┌─────────────┐
Key="ORD-001" ───→ │ hash % 파티션수 │ ───→ 파티션 2
                    └─────────────┘

Key="ORD-001" ───→ hash("ORD-001") % 3 = 2  ← 항상 파티션 2
Key="ORD-001" ───→ hash("ORD-001") % 3 = 2  ← 항상 파티션 2
Key="ORD-002" ───→ hash("ORD-002") % 3 = 0  ← 다른 파티션
```

같은 키는 항상 같은 파티션으로 가고, 파티션 내에서 FIFO 순서가 보장된다.

```
파티션 0: [ORD-002 접수] → [ORD-002 지시] → [ORD-002 실적]  ✅ 순서 보장
파티션 1: (비어있음)
파티션 2: [ORD-001 접수] → [ORD-001 지시] → [ORD-001 실적]  ✅ 순서 보장
```

---

#### 3. 키 선택 전략

| 상황 | 키 | 이유 |
|------|-----|------|
| 주문 이벤트 | 주문번호 | 같은 주문의 접수→지시→실적 순서 보장 |
| 결제 이벤트 | 트랜잭션ID | 같은 결제의 요청→승인→완료 순서 보장 |
| 유저 이벤트 | 유저ID | 같은 유저의 행동 순서 보장 |
| 재고 변경 | SKU코드 | 같은 상품의 입고→차감 순서 보장 |
| 순서 불필요 | 키 없음 | 라운드로빈 분배, 처리량 최대화 |

**키 선택 기준**: "순서가 보장돼야 하는 단위"를 키로 잡는다.

---

### **코드 예시**
```java
// Producer - 주문번호를 키로 사용
ProducerRecord<String, String> record = new ProducerRecord<>(
    "order-events",       // 토픽
    order.getOrderNo(),   // 키 ← 같은 주문번호는 같은 파티션으로
    orderEvent.toJson()   // 값
);
producer.send(record);

// 키가 없으면 라운드로빈 (순서 보장 X, 분산 최대)
ProducerRecord<String, String> record = new ProducerRecord<>(
    "log-events",         // 토픽
    null,                 // 키 없음
    logEvent.toJson()     // 값
);
```

```java
// Consumer - 파티션 내 순서대로 처리됨
@KafkaListener(topics = "order-events")
public void consume(ConsumerRecord<String, String> record) {
    String orderNo = record.key();      // 주문번호
    String event = record.value();       // 이벤트 데이터
    int partition = record.partition();   // 파티션 번호
    long offset = record.offset();       // 오프셋 (순서)

    processOrderEvent(orderNo, event);
}
```

---

### **실무에서는**
- **OMS ↔ WMS**: 출고실적/입고실적 수신 (WMS가 Kafka에 발행, OMS Consumer가 소비)
- **OMS → 정산**: 반품 입고, 클레임 완료 등 도메인 이벤트를 Kafka로 전파
- **주문 수집**: 채널에서 주문 데이터를 Kafka로 수신
- **ERP 연동**: SAP으로 입출고 실적 전달

---

### **주의사항**
- **키 편중 (Hot Partition)**: 특정 키에 데이터가 몰리면 한 파티션만 과부하
  - 예: 화주코드를 키로 잡으면 대형 화주 파티션이 병목
  - 해결: 더 세분화된 키 사용 (주문번호 등)
- **파티션 수 변경 주의**: 파티션 수가 바뀌면 `hash % 파티션수` 결과가 달라져서 같은 키가 다른 파티션으로 갈 수 있음
- **순서 보장 범위**: 파티션 **내에서만** 보장. 파티션 **간**에는 순서 보장 없음
- **Consumer 수 ≤ 파티션 수**: Consumer가 파티션 수보다 많으면 놀게 됨

---

### **정리**
```
1. Kafka는 OMS에서 시스템 간 결합도를 낮추고, 대량 처리와 장애 내성을 확보하기 위해 쓴다.
2. 파티션 키 = "순서가 보장돼야 하는 단위" (주문번호, 트랜잭션ID 등)
3. 메시지 유실 방지 = 디스크 저장 + 복제 + acks=all + 오프셋 관리
4. 처리 불가 메시지 = DLQ/DLT로 격리 후 나머지는 계속 처리
```

---

### **더 알아보기**
- **Consumer Group**: 여러 Consumer가 파티션을 나눠 가져가는 구조
- **Exactly-Once Semantics**: 메시지 정확히 한 번 처리 보장 (idempotent producer + transactional)
- **Dead Letter Queue (DLQ)**: 처리 실패 메시지를 별도 토픽으로 격리
- **Schema Registry**: 메시지 포맷(Avro/Protobuf) 버전 관리
