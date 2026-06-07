# Idempotency (멱등성)

> 같은 요청을 N번 보내도 결과가 1번 보낸 것과 같다.
> 분산 시스템 안정성의 기반.

---

## 정의

```
멱등 (Idempotent):
  f(x) = f(f(x)) = f(f(f(x)))
  
  같은 작업 여러 번 실행 → 결과 동일
```

### 예시
```
멱등:
  GET /users/123      (조회는 변경 X)
  PUT /users/123 {name="Alice"}  (같은 값 N번 → 같은 결과)
  DELETE /users/123   (이미 없으면 그대로 없음)

비멱등:
  POST /orders         (매번 새로 생성)
  UPDATE balance = balance + 100  (누적)
```

---

## 왜 필요한가

### 분산 시스템에서 재시도는 필수

```
네트워크 장애 / 타임아웃 / 서버 죽음
→ 클라이언트는 "성공인지" 모름
→ 안전하게 재시도

이미 처리됐는데 또?
→ 중복 결제, 중복 주문, 중복 알림
→ 비즈니스 손실
```

→ **멱등성 = 재시도 안전망**.

---

## HTTP 메서드와 멱등성

```
GET     : 멱등 ✅
PUT     : 멱등 ✅
DELETE  : 멱등 ✅
HEAD    : 멱등 ✅

POST    : 멱등 X ❌
PATCH   : 일반적으로 X
```

→ **POST 가 가장 위험**. 결제·주문 같은 거.

---

## 구현 방법

### 방법 1: Idempotency Key (가장 흔함)

```
클라이언트가 요청마다 유니크 키:

POST /orders
Idempotency-Key: abc-123-xyz

서버:
  1. Redis 또는 DB 에서 키 확인
  2. 있으면 → 기존 응답 반환
  3. 없으면 → 처리 + 응답 + 키 저장 (TTL)
```

### 코드 예시 (Spring)

```java
@PostMapping("/orders")
public OrderResponse createOrder(
    @RequestHeader("Idempotency-Key") String key,
    @RequestBody OrderRequest req
) {
    // 1. 키 확인
    String cached = redis.get("idem:" + key);
    if (cached != null) return fromJson(cached);
    
    // 2. 락 (동시 같은 키)
    if (!redis.setIfAbsent("lock:" + key, "1", 30, SECONDS)) {
        throw new ConflictException("Processing");
    }
    
    try {
        // 3. 실제 처리
        Order order = orderService.create(req);
        OrderResponse response = toResponse(order);
        
        // 4. 결과 캐싱 (TTL 24시간)
        redis.set("idem:" + key, toJson(response), 24, HOURS);
        return response;
    } finally {
        redis.delete("lock:" + key);
    }
}
```

→ **결제 API 표준 패턴**. Stripe, Toss 사용.

### 방법 2: 자연 키 (Natural Key)
```
요청 자체에 유니크 식별자:

POST /payments
Body: { order_id: 123, amount: 50000 }

서버:
  if payments.exists(order_id=123):
    return existing
  else:
    create new
```

### 방법 3: UPSERT
```sql
INSERT INTO orders (order_id, ...) VALUES (123, ...)
  ON DUPLICATE KEY UPDATE updated_at = NOW()
```

### 방법 4: 멱등한 작업으로 변환
```
비멱등: UPDATE balance = balance + 100
멱등: UPDATE balance = 1500 WHERE balance = 1400
     (조건 추가로 한 번만 적용)
```

---

## Idempotency Key 보관

### Redis (가장 흔함)
```
SET idem:{key} {response} EX 86400
장점: 빠름
단점: 메모리, TTL 후 사라짐
```

### DB 테이블
```sql
CREATE TABLE idempotency_keys (
  key VARCHAR(100) PRIMARY KEY,
  response JSON,
  created_at DATETIME
);
```

### Outbox + 멱등성 결합
```
Outbox 의 event_id = idempotency key
Consumer 가 event_id 로 dedup
```

→ [outbox_pattern.md](outbox_pattern.md) 와 자연 결합.

---

## 실제 사례

```
Stripe   : 모든 POST 에 Idempotency-Key 권장, TTL 24h
AWS      : SQS / Lambda 의 client request token
Toss     : orderId 로 멱등성
Kafka    : enable.idempotence=true (Producer)
```

---

## 함정

### 1. GET 도 비멱등 가능
```
GET /counter/increment ← 메서드 GET 인데 변경
→ HTTP 규약 위반
→ 올바른: POST /counter/increment
```

### 2. 멱등 ≠ 안전
```
DELETE /users/123 멱등이지만,
실수로 삭제 시 재시도해도 복구 안 됨
→ 의도된 동작만 보장
```

### 3. TTL 만료 후 중복
```
24시간 후 같은 키 재시도 → 새로 처리
→ 클라이언트가 24h 안에 재시도 보장
```

### 4. 분산 환경 락 경쟁
```
같은 key 동시 요청 2개
→ SetIfAbsent (atomic) 필수
```

---

## Saga + 멱등성

```
Saga 의 각 단계:
  - 비동기 메시지 통신 (Kafka)
  - 메시지 중복 가능
  - DB 변경 → Outbox

→ 모든 단계 멱등 필수
→ 보상 트랜잭션도 멱등
```

→ [saga.md](saga.md) 의 전제 조건.

---

## 멱등성 vs Safe

```
SAFE (안전): 변경 X (GET, HEAD, OPTIONS)
Idempotent: 변경하지만 결과 같음 (PUT, DELETE)

SAFE ⊂ Idempotent
```

---

## 면접 단골

### Q1. 결제 API 안전하게?
```
Idempotency-Key 헤더 (UUID)
Redis SetIfAbsent 락
같은 키 → 캐시된 응답
TTL 24시간
```

### Q2. POST 를 멱등하게?
```
HTTP 규약상 비멱등.
근데 Idempotency Key 패턴으로 멱등 동작 보장.
```

### Q3. Kafka Consumer 멱등성?
```
event_id 기반 dedup (Redis SET TTL)
또는 UPSERT, 자연 키 활용
```

### Q4. 분산 락 vs Idempotency Key?
```
분산 락: 동시 차단 (1번 실행)
Idempotency Key: 중복 결과 차단 (N번 요청 → 1번 결과)
→ 둘 다 사용 권장
```

### Q5. 멱등성 vs SAFE 차이?
```
SAFE: 데이터 변경 없음
Idempotent: 변경하지만 결과 같음
SAFE ⊂ Idempotent
```

---

## 한 줄 정리

```
"멱등성 = 같은 요청 N번 → 결과 1번.
 분산 시스템 재시도 안전망의 핵심.
 Idempotency Key + Redis 가 표준."
```

---

## 관련

- [README.md](README.md)
- [outbox_pattern.md](outbox_pattern.md) - Consumer 멱등성
- [saga.md](saga.md) - 각 단계 멱등 필수
- [replication.md](replication.md) - 재시도 시 손실 방지
