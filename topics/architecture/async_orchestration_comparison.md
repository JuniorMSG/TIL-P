## **비동기 오케스트레이션 선택지 (Async Orchestration: Temporal vs Kafka vs SQS)**

### **정의**
시스템 간 비동기 처리를 어떤 도구로 오케스트레이션할지 선택하는 설계 판단. 정답이 없고 팀 상황/요구사항에 따라 달라진다.

---

### **왜 필요한가?**
동기 API만으로는 처리 시간이 긴 작업(주문 처리, 결제, 배송 등)을 감당할 수 없다. 비동기로 분리할 때 "메시지를 어떻게 전달하고, 실패하면 어떻게 복구하고, 순서를 어떻게 보장하느냐"가 핵심 설계 결정이 된다.

---

### **핵심 개념**

#### 세 가지 선택지

```
┌─────────────────────────────────────────────────────┐
│                  비동기 처리 방식                      │
├──────────────┬──────────────┬───────────────────────┤
│   Temporal   │    Kafka     │    SQS + Lambda       │
│  (Workflow)  │  (Streaming) │    (Message Queue)    │
├──────────────┼──────────────┼───────────────────────┤
│ "업무 프로세스 │ "고속도로"    │ "우체통"               │
│  관리자"      │              │                       │
│              │              │                       │
│ 단계별 추적   │ 메시지를      │ 넣으면 누가            │
│ + 재시도      │ 흘려보냄      │ 꺼내감                 │
└──────────────┴──────────────┴───────────────────────┘
```

#### 비교표

| 기준 | Temporal | Kafka | SQS + Lambda |
|------|----------|-------|-------------|
| **뭐냐** | 워크플로우 엔진 | 이벤트 스트리밍 플랫폼 | AWS 메시지 큐 + 서버리스 |
| **순서 보장** | Workflow 단위 보장 | 파티션 키 기반 보장 | 보장 안 됨 (FIFO 큐 제외) |
| **재처리** | 자동 재시도 + Activity별 수동 재실행 | offset 조정 또는 DLQ | DLQ 재처리 |
| **상태 추적** | Temporal UI에서 실시간 확인 | 로그/알림 기반 | CloudWatch |
| **장기 실행** | 수일~수개월 Workflow 가능 | 부적합 (메시지 기반) | 부적합 |
| **복잡한 분기** | if/else, 병렬, 보상 트랜잭션 | 직접 구현 필요 | 직접 구현 필요 |
| **인프라 비용** | Temporal 클러스터 운영 | Kafka 클러스터 운영 | AWS 관리형 (운영 부담 적음) |
| **학습 곡선** | 중~높 (Workflow 개념 이해 필요) | 중 (Consumer/Producer 패턴) | 낮 (단순 큐) |

---

### **코드 예시**

#### Temporal — Workflow + Activity
```kotlin
// Workflow 정의
@WorkflowInterface
interface OrderWorkflow {
    @WorkflowMethod
    fun processOrder(orderId: String)
}

// Workflow 구현 — 단계별 오케스트레이션
class OrderWorkflowImpl : OrderWorkflow {
    private val validateActivity = newActivityStub<ValidateActivity>(timeout = 10.seconds)
    private val saveActivity = newActivityStub<SaveActivity>(timeout = 30.seconds)
    
    override fun processOrder(orderId: String) {
        // 1단계: 검증 (실패하면 자동 재시도)
        validateActivity.validate(orderId)
        // 2단계: 저장 (1단계 성공 후에만 실행)
        saveActivity.save(orderId)
        // Temporal UI에서 어디까지 진행됐는지 실시간 확인 가능
    }
}
```

#### Kafka — Producer/Consumer
```kotlin
// Producer: 메시지 발행
kafkaTemplate.send("order-topic", orderId, orderEvent)

// Consumer: 메시지 수신
@KafkaListener(topics = ["order-topic"])
fun handleOrder(event: OrderEvent) {
    validateService.validate(event)
    saveService.save(event)
    // 중간에 실패하면? → DLQ로 가거나 offset 수동 조정
    // 어디까지 처리됐는지? → 로그 뒤져야 함
}
```

#### SQS + Lambda
```kotlin
// 메시지 전송
sqsClient.sendMessage(SendMessageRequest.builder()
    .queueUrl(queueUrl)
    .messageBody(orderJson)
    .build())

// Lambda가 자동으로 꺼내서 처리
// 실패하면 → DLQ로 이동
// 순서 보장? → 안 됨 (Standard Queue 기준)
```

---

### **실무에서는**

#### Temporal을 선택하는 경우
- 주문 처리처럼 **여러 단계를 순서대로** 실행해야 할 때
- **장기 실행** 프로세스 (주문수집 → 입고 → 출고: 수일~수주)
- 실패 시 **어디서 멈췄는지** 바로 확인하고 재시도해야 할 때
- 팀이 이미 Temporal을 쓰고 있을 때

#### Kafka를 선택하는 경우
- **대량 이벤트를 실시간**으로 처리해야 할 때 (로그, 클릭스트림)
- **여러 Consumer**가 같은 이벤트를 소비해야 할 때 (팬아웃)
- **순서 보장**이 파티션 키 기반으로 충분할 때
- 이벤트 소싱/CQRS 아키텍처

#### SQS를 선택하는 경우
- **단순한 작업 큐** (이메일 발송, 이미지 리사이징)
- **인프라 운영 부담**을 최소화하고 싶을 때
- 순서가 중요하지 않고 **처리만 되면 되는** 작업

---

### **주의사항**
- **"기술이 좋아서"가 아니라 "우리 상황에 맞아서"** 선택해야 한다
  - Temporal이 기능적으로 우월해도 팀이 Kafka에 익숙하면 Kafka가 나을 수 있다
  - SQS가 단순해도 순서 보장이 필요하면 쓸 수 없다
- **혼합도 가능**: 메인은 Temporal, 장애 시 Kafka fallback 같은 병행 전략
- **오버 엔지니어링 주의**: 단순 큐로 충분한 곳에 Temporal을 도입하면 복잡성만 증가

---

### **정리**
```
1. Temporal = 복잡한 비즈니스 프로세스 오케스트레이션 (단계별 추적, 재시도, 장기 실행)
2. Kafka = 대량 이벤트 스트리밍 + 다중 Consumer (실시간, 팬아웃)
3. SQS = 단순 작업 큐 (운영 부담 최소, 순서 보장 불필요)
→ 정답은 없다. 팀 숙련도 + 요구사항 + 운영 비용으로 판단.
```

---

### **더 알아보기**
- Temporal 공식 문서: Workflow, Activity, Signal, Query 개념
- Kafka vs RabbitMQ vs SQS 비교 (메시지 큐 vs 이벤트 스트리밍)
- Saga 패턴 — Temporal로 분산 트랜잭션 구현
- CQRS + Event Sourcing — Kafka 활용 아키텍처
