# Backfill (과거 데이터 채우기)

> 과거 시점의 데이터를 나중에 채워 넣는 작업.
> 데이터 파이프라인·마이그레이션의 단골.

---

## 어원

```
Back (뒤로 = 과거) + Fill (채우다)
"과거를 채워넣음"

비유: 배수관 공사 후 흙 메우기
```

---

## 언제 필요한가

```
1. 신규 컬럼 추가
   country 컬럼 추가 → 기존 row NULL → IP 로그로 채우기

2. 새 분석 시스템 도입
   ClickHouse 도입 → 기존 1년치 MySQL Backfill

3. 버그로 누락된 데이터 복구
   Kafka Consumer 1시간 죽음 → offset 되돌려 재처리

4. 스키마 변경
   is_premium → membership_level 변환

5. Read Replica 신규 구축
   기존 데이터 복제 + 실시간 복제

6. Outbox 패턴 도입
   과거 데이터를 이벤트로 재발행
```

---

## Outbox 도입 시 단골 이유

```
Outbox 적용:
  T0 이전: 그냥 INSERT (이벤트 없음)
  T0 이후: INSERT + outbox 이벤트

문제:
  T0 이전 데이터는 이벤트 없음
  → 분석 DB·검색 인덱스 동기화 안 됨
  → 과거 데이터를 이벤트로 재발행 (Backfill)
```

→ **새 이벤트 흐름 시작 = 과거 데이터 동기화 책임 발생**.

```java
@Scheduled(...)
public void backfillOrders() {
    long lastId = checkpoint.get();
    while (true) {
        List<Order> orders = orderRepo.findByIdGreaterThan(lastId, 1000);
        if (orders.isEmpty()) break;
        for (Order o : orders) {
            kafkaTemplate.send("orders", new OrderCreated(o));
            lastId = o.getId();
        }
        checkpoint.save(lastId);
        Thread.sleep(100);  // Rate Limit
    }
}
```

---

## 일반 흐름

```
   과거 ────────│──────── 미래
            (T0)
 ←── Backfill ──→│
                 │── 실시간 처리 ──→

1. T0 부터 새 로직 적용
2. T0 이전은 별도 배치 Backfill
3. 두 흐름 합쳐 완전한 데이터셋
```

---

## 도구·방법

```
1. SQL 배치
   UPDATE ... WHERE ... LIMIT 10000  (청크 단위)

2. Airflow / Spark
   야간 배치 (추출 → 변환 → 적재)

3. Kafka offset 되돌리기
   kafka-consumer-groups.sh --reset-offsets --to-datetime ...

4. CDC 초기 스냅샷
   Debezium "Initial Snapshot" → 자동 Backfill
```

---

## 함정

### 1. 운영 DB 부담
```
1억 row 한 번에 UPDATE → 락·디스크 폭주
→ 청크 (10000씩) + 야간 + Read Replica + Rate Limit
```

### 2. 멱등성 필수
```
중간 실패 → 재시작 → 중복 처리 위험
→ 체크포인트 (어디까지 했나)
→ 재처리해도 OK 한 로직 (멱등)
```

### 3. 실시간 데이터 충돌
```
Backfill 중 새 데이터 들어옴
→ WHERE created_at < T0 명확
→ 또는 실시간 일시 중지
```

### 4. 순서 보장
```
시계열 Backfill 은 과거 순서대로
```

### 5. 완료 모니터링
```
Watermark / Bookmark
처리 row / 전체 row 비율
완료 후 검증 (COUNT 비교)
```

---

## 패턴 분류

```
One-time:    한 번만 (신규 컬럼)
Continuous:  실시간 + 과거 평행 (Replica 구축)
Periodic:    주기적 누락 검사 (Reconciliation)
```

---

## 실제 사례

```
Netflix : 새 추천 알고리즘 → 기존 사용자 Backfill
Stripe  : 새 분석 컬럼 → 10억 거래 Backfill
```

---

## 면접 단골

### Q1. 신규 컬럼 추가 시?
```
1. NULLABLE 추가
2. 새 데이터부터 값
3. 기존 Backfill (청크)
4. 완료 후 NOT NULL (필요 시)
```

### Q2. Kafka Consumer 죽었던 시간?
```
offset 되돌리기 (--to-datetime)
→ 멱등성 필수
```

### Q3. 운영 DB 부담?
```
청크 + 야간 + Read Replica + Rate Limit
```

### Q4. 실시간 충돌?
```
WHERE created_at < T0
멱등성, 또는 일시 중지
```

### Q5. 완료 모니터링?
```
Watermark, 처리 비율, 검증 쿼리
```

---

## 한 줄 정리

```
"Backfill = 과거 데이터를 나중에 채워넣기.
 신규 컬럼·분석 DB·Replica·Outbox 도입 시 단골.
 청크 + 멱등성 + Rate Limit + Watermark 필수."
```

---

## 관련

- [README.md](README.md)
- [outbox_pattern.md](outbox_pattern.md) - 도입 시 Backfill 필수
- [olap_oltp.md](olap_oltp.md) - OLAP 마이그레이션
- [idempotency.md](idempotency.md) - 재실행 안전
- [replication.md](replication.md) - Replica 구축 시
