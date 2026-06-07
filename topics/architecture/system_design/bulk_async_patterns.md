# Bulk·비동기 처리 패턴

> 외부 시스템 통신의 표준 = "모아서 + 주기적 + 멱등성".
> Outbox·Kafka·ES Bulk·DB Batch 모두 같은 원리.

---

## 핵심 원칙

```
비싼 외부 호출 (DB·Kafka·ES·외부 API):
  → 모아서 (Bulk)
  → 주기적 (1~5초)
  → 멱등성 (재시도 안전)

→ "1건씩 호출" = 안티패턴
→ "Bulk + 주기" = 표준
```

---

## 왜 Bulk?

```
1건씩 호출:
  매번 네트워크·인증·파싱
  → N배 비용

Bulk 호출 (100~1000건):
  네트워크·인증·파싱 1회
  → 10배 효율

→ 외부 시스템 비용 절감
```

---

## 적용 영역 — 단계마다

### App → Outbox (1건씩)
```
DB 트랜잭션:
  INSERT orders + INSERT outbox  ← 1건씩 (원자성)

→ 비즈니스 트랜잭션 단위
→ Bulk 불필요 (DB 트랜잭션이 보장)
```

### Outbox → Kafka (Polling vs CDC)

#### Polling Relay (모아서)
```
1초마다 outbox SELECT 100건
→ Kafka publish (자동 Bulk)
→ published_at 갱신

지연: 1초
효율: Bulk
```

#### CDC (Debezium)
```
DB binlog 즉시 캡쳐
→ Kafka publish

지연: 수 ms
인프라: Debezium·Kafka Connect
```

### Kafka Producer
```
자동 micro-batch (linger.ms·batch.size)
  → 1건씩 send() 호출해도 알아서 모음
  → linger.ms = 5ms 디폴트

명시적 Bulk:
  대용량·Backfill 시 직접 모아서
```

### Kafka → Consumer (Bulk)
```
poll() 으로 100건 모아서 받음
  max.poll.records 설정
  → batch 처리
  
ES Bulk API 또는 DB Bulk Insert
```

### Consumer → ES (Bulk API)
```
BulkRequest 에 100~1000 add
→ esClient.bulk() 1회

→ ES 색인 비용 1/10
```

---

## 단계별 전략 — 정리

| 단계 | 패턴 | 지연 |
|---|---|---|
| App → Outbox | 1건 (트랜잭션) | 즉시 |
| Outbox → Kafka | 즉시 (CDC) or 1초 Bulk (Polling) | 수 ms ~ 1초 |
| Kafka 자동 | micro-batch | 수 ms |
| Kafka → Consumer | poll N건 모아서 | ~1초 |
| Consumer → ES | Bulk API | 즉시 |
| ES 내부 | refresh_interval | ~1초 |

→ **종단 latency 약 2~5초** (Near Real-Time).

---

## 명시성 이슈 — Bulk 함정

### 1. 부분 실패 (Partial Failure)
```
Bulk 100건 중 5건 실패
→ 전체 실패? 아님
→ 응답에서 개별 결과 확인
```

### 2. 트랜잭션 경계
```
Bulk = "묶음" 일 뿐
ACID 보장 X
→ 일부 성공·일부 실패 가능
```

### 3. 재시도 시 부분 중복
```
50건 성공 → 50건 실패 → 재시도
→ 성공한 50건 중복 처리 위험
→ 멱등성 필수
```

### 4. 디버깅 어려움
```
"100건 중 어느 게 실패?" 추적 복잡
→ event_id + 로그
```

---

## 해결 — 멱등성 (event_id / UUID)

```
모든 메시지에 유니크 ID:
  - UUID
  - Snowflake
  - 자연 키 (order_id 등)
  - Idempotency-Key (HTTP 헤더)

dedup 방법:
  - ES: doc_id = event_id (덮어쓰기 자동)
  - DB: UPSERT (UNIQUE 제약)
  - Redis: SET key TTL (이미 있으면 skip)
  - App: Set<eventId> 메모리 dedup
```

→ **재시도 안전**.

---

## 부분 실패 처리 패턴

```java
// ES Bulk 예시
BulkRequest bulk = new BulkRequest();
for (Event e : events) {
    bulk.add(new IndexRequest("orders")
        .id(e.eventId)         // 멱등성
        .source(toJson(e)));
}

BulkResponse response = esClient.bulk(bulk);

if (response.hasFailures()) {
    for (BulkItemResponse item : response.getItems()) {
        if (item.isFailed()) {
            // 실패한 것만:
            //   - DLT 로 보냄
            //   - 재시도 큐
            //   - 알람
            log.error("Failed: " + item.getFailureMessage());
        }
    }
}
```

→ **응답에서 개별 결과 + 부분 실패 처리**.

---

## 트레이드오프 — Bulk vs 개별

```
Bulk:
  ✅ 처리량 ↑ (10배)
  ✅ 네트워크·CPU 효율
  ❌ 부분 실패 처리 복잡
  ❌ 디버깅 어려움

개별:
  ✅ 부분 실패 처리 단순
  ✅ 추적·디버깅 쉬움
  ❌ 처리량 ↓
  ❌ 비용 ↑

→ 표준 = Bulk + 멱등성 + 부분 실패 처리
```

---

## 동일 원리 — 모든 외부 통신

```
Bulk + 주기 + 멱등성 적용처:

✅ ES 색인 (Inverted Index)
✅ Kafka Producer (auto-batch)
✅ Kafka Consumer (poll N)
✅ DB Bulk Insert (1000건씩)
✅ 로그 수집 (Logstash, Fluentd)
✅ 메트릭 수집 (Prometheus scrape)
✅ CDN 갱신 (배치 무효화)
✅ 외부 API 호출 (Rate Limit 의식)

→ 외부 통신의 공통 원리
```

---

## Outbox·CDC·Bulk 결합 — 표준 패턴

```
[App] - DB 트랜잭션 (INSERT + outbox)
        ↓
[Debezium] - outbox binlog 즉시 캡쳐
        ↓ Kafka publish (Producer micro-batch)
[Kafka Topic]
        ↓ Consumer poll N건 (Bulk)
[ES Consumer]
        ↓ Bulk API
[Elasticsearch]
        refresh_interval 1초
        ↓
검색 가능 (2~5초 지연)
```

→ **단계마다 Bulk + 멱등성**.

---

## 면접 단골

### Q. ES 색인 어떻게?
```
1. App: DB 트랜잭션 + outbox INSERT
2. CDC (Debezium) or Polling Relay → Kafka
3. Consumer: poll N건 모음
4. ES Bulk API
5. event_id = doc_id (멱등성)

→ Bulk + 주기 + 멱등성 표준
```

### Q. Bulk 부분 실패?
```
응답에서 개별 확인
실패만 DLT or 재시도
멱등성으로 재시도 안전
```

### Q. Producer Bulk?
```
자동: linger.ms·batch.size (디폴트)
수동: 직접 모아서 + flush
대용량·Backfill 은 수동
```

### Q. Consumer Bulk?
```
max.poll.records 설정
poll() 으로 N건 받기
Bulk API 호출
부분 실패 처리 필수
```

### Q. 재시도 시 중복?
```
event_id 기반 dedup:
  - ES doc_id 활용
  - DB UPSERT
  - Redis SET TTL
→ "따닥 4종" 모두 방어
```

---

## 한 줄 정리

```
"Bulk + 주기적 + 멱등성 = 외부 통신 표준

  1건씩 X (안티패턴)
  Bulk 모아서 (효율 10배)
  주기 1~5초 (실시간성·효율 균형)
  event_id (재시도 안전)
  부분 실패 처리 (응답 개별 확인)

  ES·Kafka·DB·외부 API 모두 동일"
```

---

## 시니어 답 — 종합

```
"외부 시스템 통신의 표준은 Bulk + 주기 + 멱등성:

  1건씩 호출은 안티패턴 (10배 비용)
  100~1000 건 모아서 Bulk (1~5초 주기)
  event_id 로 재시도 안전 (멱등성)
  부분 실패는 응답 개별 확인 + DLT

  Outbox + Kafka + ES Bulk + Consumer batch
  → 단계마다 동일 패턴
  → 종단 2~5초 Near Real-Time"
```

→ "패턴 통합 + 멱등성 + 부분 실패" = 시니어.

---

## 학습 진척도 — 비동기 처리 본질

```
✅ Bulk 효율 (1건씩 X)
✅ 주기 트레이드오프 (실시간성 vs 효율)
✅ Producer 자동 Bulk (linger.ms)
✅ Consumer 모아서 (poll N)
✅ ES Bulk API + doc_id 멱등성
✅ 부분 실패 처리 + DLT
✅ event_id 다층 dedup
   ↓
"외부 통신 = Bulk + 주기 + 멱등성"
   ↓
시니어 비동기 처리 본질
```

---

## 관련

- [outbox_pattern.md](outbox_pattern.md) - DB↔Kafka 원자성
- [idempotency.md](idempotency.md) - 멱등성 기초
- [olap_oltp.md](olap_oltp.md) - CDC·ETL 비교
- [async_counter.md](async_counter.md) - 비동기 카운터
- [search_indexes.md](search_indexes.md) - ES 인덱싱
- [saga.md](saga.md) - Saga + Bulk 결합
