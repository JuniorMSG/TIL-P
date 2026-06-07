## **Temporal Workflow (Temporal)**

### **정의**
장기 실행 비즈니스 프로세스를 안정적으로 오케스트레이션하는 워크플로우 엔진. 실패해도 자동으로 이어서 실행되고, 어디까지 진행됐는지 추적할 수 있다.

---

### **왜 필요한가?**
분산 시스템에서 여러 단계를 순서대로 실행해야 할 때, 중간에 서버가 죽거나 네트워크가 끊겨도 "어디까지 했는지" 기억하고 이어서 처리해야 한다. 기존에는 DB 상태 플래그 + 배치 재시도로 해결했지만, 복잡해질수록 partial state(중간 상태) 문제가 커진다.

---

### **핵심 개념**

#### 구성 요소

```
┌──────────────────────────────────────┐
│            Temporal Server            │
│  (Workflow 상태 저장 + 스케줄링)       │
└──────────┬───────────────┬───────────┘
           │               │
    ┌──────▼──────┐ ┌──────▼──────┐
    │  Workflow    │ │  Activity   │
    │  (오케스트레이션) │ │  (실제 작업)  │
    │  순서 결정    │ │  DB 저장     │
    │  분기 판단    │ │  API 호출    │
    │  상태 관리    │ │  파일 처리    │
    └─────────────┘ └─────────────┘
```

- **Workflow** — 비즈니스 프로세스의 "설계도". 어떤 순서로 뭘 할지 정의. 직접 I/O 하면 안 됨.
- **Activity** — 실제 작업 단위. DB 저장, API 호출 등 side effect가 있는 작업.
- **Worker** — Workflow/Activity를 실행하는 프로세스. Temporal Server에서 작업을 폴링해서 실행.
- **Signal** — 실행 중인 Workflow에 외부에서 이벤트를 보내는 방법.
- **Query** — 실행 중인 Workflow의 현재 상태를 조회하는 방법.

#### 3대 제약조건

```
┌─────────────────────────────────────────────┐
│         Temporal Workflow 3대 제약조건         │
├─────────────────────────────────────────────┤
│                                             │
│  1. 결정적 (Deterministic)                   │
│     → Replay 시 동일한 결과가 나와야 한다       │
│                                             │
│  2. 트랜잭션 보장 (Transactional)             │
│     → 실패해도 이어서 실행, 보상 처리 가능       │
│                                             │
│  3. 멱등성 (Idempotent)                      │
│     → Activity가 재시도돼도 결과가 같아야 한다   │
│                                             │
└─────────────────────────────────────────────┘
```

**1. 결정적이어야 한다 (Deterministic)**

Temporal은 Workflow가 실패하면 처음부터 "Replay"해서 상태를 복원한다. 이때 코드를 다시 실행하는데, 이전과 동일한 결과가 나와야 한다.

```
금지:
  - Random(), UUID.randomUUID()
  - LocalDateTime.now(), System.currentTimeMillis()
  - 외부 API 직접 호출
  - Thread.sleep()

대신:
  - Workflow.newRandom()
  - Workflow.currentTimeMillis()
  - Activity를 통해 외부 호출
  - Workflow.sleep()
```

**2. 트랜잭션을 보장해야 한다 (Transactional)**

Activity가 실패하면 자동으로 재시도한다. Workflow 자체가 중간에 죽어도 Temporal Server가 상태를 기억하고 있어서 이어서 실행한다.

```
Workflow 시작 → Activity 1 성공 → Activity 2 실패
                                    ↓
                              자동 재시도 (설정에 따라)
                                    ↓
                              Activity 2 성공 → Activity 3 실행
```

보상 트랜잭션(Saga 패턴)도 가능:
```
Activity 1 성공 → Activity 2 성공 → Activity 3 실패
                                        ↓
                                  Activity 2 보상 실행
                                  Activity 1 보상 실행
```

**3. 멱등성 (Idempotent)**

Activity는 언제든 재시도될 수 있다. 같은 Activity가 2번 실행돼도 결과가 같아야 한다.

```
나쁜 예:
  INSERT INTO orders VALUES (...)  → 중복 실행 시 에러 또는 중복 데이터

좋은 예:
  INSERT ... ON DUPLICATE KEY UPDATE  → 2번 실행해도 결과 동일
  
  // 또는 멱등성 가드
  if (orderRepository.existsByOrderNumber(orderNumber)) {
      return  // 이미 있으면 스킵
  }
  orderRepository.save(order)
```

---

### **코드 예시**

```kotlin
// Workflow 정의
@WorkflowInterface
interface OrderLifecycleWorkflow {
    @WorkflowMethod
    fun process(command: OrderCommand)
    
    @SignalMethod
    fun onInboundCompleted(result: InboundResult)
    
    @QueryMethod
    fun getCurrentStatus(): OrderStatus
}

// Workflow 구현
class OrderLifecycleWorkflowImpl : OrderLifecycleWorkflow {
    private var status = OrderStatus.COLLECTED
    
    // Activity stub — timeout, retry 설정
    private val saveActivity = newActivityStub<SaveActivity>(
        timeout = Duration.ofSeconds(30),
        maxAttempts = 3
    )
    
    override fun process(command: OrderCommand) {
        // 1. 주문 저장 (Activity — side effect 있으므로)
        saveActivity.save(command)  // 실패 시 자동 3번 재시도
        status = OrderStatus.ACCEPTED
        
        // 2. 입고 완료 Signal 대기 (Workflow는 여기서 멈춤 — CPU 안 씀)
        Workflow.await { status == OrderStatus.INBOUND_COMPLETED }
        
        // 3. 출고 처리
        saveActivity.processOutbound(command.orderId)
        status = OrderStatus.OUTBOUND_COMPLETED
    }
    
    // 외부에서 Signal로 상태 업데이트
    override fun onInboundCompleted(result: InboundResult) {
        status = OrderStatus.INBOUND_COMPLETED
    }
    
    // 현재 상태 조회
    override fun getCurrentStatus() = status
}
```

---

### **실무에서는**

| 사용 사례 | 설명 |
|-----------|------|
| 주문 생명주기 관리 | 수집 → 입고 → 출고까지 하나의 Workflow로 추적 |
| 출고 파이프라인 | 합포 → 배송사 결정 → MWMS 전송을 Activity 체인으로 |
| 출고실적 처리 | MWMS 완료 → GI 저장 → ERP/비제스트 전송을 병렬 Activity로 |
| 누락 감지 | Running 상태에서 오래 멈춰있는 Workflow = 이상 징후 |

---

### **주의사항**
- **Workflow 안에서 직접 DB 조회/저장 금지** — 반드시 Activity를 통해
- **Workflow 코드 변경 시 주의** — 이미 실행 중인 Workflow가 Replay될 때 새 코드와 충돌 가능 (Versioning 필요)
- **Activity timeout 설정 필수** — 안 하면 무한 대기
- **Event History 제한** — Workflow당 51,200 Events 또는 50MB. 너무 많은 Activity 호출 주의

---

### **정리**
```
1. Temporal = 장기 실행 비즈니스 프로세스의 "자동 복구 가능한 오케스트레이터"
2. 3대 제약: 결정적(Deterministic) + 트랜잭션 보장 + 멱등성(Idempotent)
3. Workflow는 설계도, Activity는 실제 작업. side effect는 반드시 Activity에서.
```

---

### **더 알아보기**
- Temporal 공식 문서: Workflow Constraints, Activity Heartbeat
- Saga 패턴 — Temporal로 보상 트랜잭션 구현
- Signal vs Update — 외부 이벤트 전달 방식 비교
- Temporal Versioning — 실행 중인 Workflow 코드 변경 시 호환성
- Temporal UI — Workflow 상태 모니터링, 수동 재시도
