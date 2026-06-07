---
created: 2026-02-21
updated: 2026-06-05
version: 2
understanding: 92
---

# DB 동시성 제어와 핵심 개념

> 도구 카탈로그(아래)도 중요하지만, 실전은 **"본질 + 의사결정"**(맨 아래 섹션)이 핵심.
> 한 줄: **읽어서 판단하지 말고, 조건 걸어 시도하라.**

## ACID (트랜잭션의 4가지 속성)

```
ACID = 산(酸) = 트랜잭션은 강력하게 보장되어야 한다
```

| 속성 | 의미 | 외우기 | 예시 |
|------|------|--------|------|
| **A**tomicity (원자성) | 전부 성공 or 전부 실패 | All or Nothing | 송금: 출금+입금 둘 다 되거나, 둘 다 안 되거나 |
| **C**onsistency (일관성) | 트랜잭션 후에도 데이터 규칙 유지 | 규칙 유지 | 잔액은 0 이상이어야 함 |
| **I**solation (격리성) | 동시 트랜잭션끼리 간섭 X | 간섭 금지 | A가 수정 중이면 B는 못 봄 |
| **D**urability (지속성) | 커밋되면 영구 저장 | 커밋 = 영구 | 서버 꺼져도 데이터 안 날아감 |

### 송금 스토리로 외우기

```
A: 내 돈 빠지고 친구 돈 안 들어가면? → 둘 다 되거나, 둘 다 안 되거나
C: 송금 후 잔액이 마이너스? → 규칙 위반, 안 됨
I: 송금 중에 다른 사람이 끼어들면? → 각자 독립적으로
D: 송금 완료 후 서버 터지면? → 커밋됐으면 안 날아감
```

---

## 멱등성 (Idempotency)

```
같은 연산을 여러 번 해도 결과가 동일
```

### ACID와의 차이

```
ACID = DB 트랜잭션이 지켜야 할 속성
멱등성 = 연산/API가 가질 수 있는 특성 (별개 개념)
```

### 예시

| 연산 | 멱등? | 이유 |
|------|-------|------|
| `DELETE FROM user WHERE id = 1` | O | 1번 하든 10번 하든 결과 같음 |
| `UPDATE user SET name = 'kim' WHERE id = 1` | O | 여러 번 해도 'kim' |
| `UPDATE user SET count = count + 1 WHERE id = 1` | X | 할 때마다 증가 |
| `INSERT INTO user (name) VALUES ('kim')` | X | 할 때마다 새 row |

### API에서의 멱등성

| HTTP 메서드 | 멱등? |
|-------------|-------|
| GET | O |
| PUT | O |
| DELETE | O |
| POST | X |
| PATCH | △ (구현에 따라) |

---

## 동시성 제어 방법

### 낙관적 락 vs 비관적 락

```
낙관적: "충돌 거의 없을 거야" → 일단 작업, 마지막에 체크
비관적: "충돌 자주 일어날 거야" → 먼저 잠그고 작업
```

**비유:**
```
낙관적: 화장실 문 안 잠그고 들어감 → 나올 때 누가 있으면 "앗 죄송"
비관적: 화장실 문 잠그고 들어감 → 밖에서 대기
```

### 1. 낙관적 락 (Optimistic Lock)

```sql
-- 읽을 때 version 같이 읽음
SELECT id, name, version FROM product WHERE id = 1;
-- version = 3

-- 저장할 때 version 체크
UPDATE product SET name = 'new', version = 4
WHERE id = 1 AND version = 3;

-- 다른 사람이 먼저 수정했으면 0 rows affected → 실패 → 재시도
```

**사용 시점**: 읽기 많고, 충돌 적을 때

### 2. 비관적 락 (Pessimistic Lock)

```sql
-- 읽으면서 잠금
SELECT * FROM product WHERE id = 1 FOR UPDATE;

-- 이 트랜잭션 끝날 때까지 다른 트랜잭션은 대기
UPDATE product SET name = 'new' WHERE id = 1;

COMMIT;  -- 잠금 해제
```

**사용 시점**: 충돌 많거나, 실패하면 안 될 때

### 3. 분산 락 (Distributed Lock)

```
여러 서버 환경 → DB 락으로 안 됨 → Redis 같은 외부 저장소 사용
```

```java
// Redis + Redisson 예시
RLock lock = redisson.getLock("product:1");
lock.lock();
try {
    // 작업
} finally {
    lock.unlock();
}
```

**사용 시점**: MSA, 다중 서버 환경

### 4. 네임드 락 (Named Lock)

```sql
SELECT GET_LOCK('product_1', 10);  -- 잠금 획득 (10초 대기)
-- 작업
SELECT RELEASE_LOCK('product_1');  -- 잠금 해제
```

**사용 시점**: 단일 DB, 분산 락 대용

### 5. 유니크 제약 조건

```sql
ALTER TABLE orders ADD UNIQUE (user_id, product_id, order_date);

-- 중복 insert 시도 → 에러
INSERT INTO orders VALUES (1, 100, '2026-02-05');
INSERT INTO orders VALUES (1, 100, '2026-02-05');  -- 실패!
```

**사용 시점**: 중복 방지가 목적일 때 (가장 간단)

### 6. 원자적 연산 (Atomic Operation)

```sql
-- 나쁜 예 (읽고 → 수정 → 쓰기, 중간에 끼어들 수 있음)
SELECT count FROM product WHERE id = 1;
UPDATE product SET count = 11 WHERE id = 1;

-- 좋은 예 (한 번에)
UPDATE product SET count = count + 1 WHERE id = 1;
```

**사용 시점**: 단순 증감, 재고 차감 등

### 동시성 제어 요약

| 방법 | 언제 쓰나 | 특징 |
|------|----------|------|
| 낙관적 락 | 충돌 적을 때 | version 체크, 실패 시 재시도 |
| 비관적 락 | 충돌 많을 때 | FOR UPDATE, 대기 발생 |
| 분산 락 | 다중 서버 | Redis/Zookeeper |
| 네임드 락 | 단일 DB | GET_LOCK() |
| 유니크 제약 | 중복 방지 | 가장 간단 |
| 원자적 연산 | 단순 증감 | count = count + 1 |

---

## 본질 + 의사결정 (실전 흐름) ★

> 위는 "도구 목록", 여기는 "언제 뭘 쓰나 + 왜". 면접 동시성 질문은 이 흐름으로 답한다.

### 모든 동시성 버그의 뿌리 = check-then-act 갭

```
읽기(check) → 판단 → 쓰기(act)  사이의 시간 갭 = 끼어들 창문

재고 4, A·B 동시:
  A read 4 ┐ 둘 다 4 봄
  B read 4 ┘
  A check 4>=3 ✅ → write 4-3=1
  B check 4>=3 ✅ → write 4-3=1
  결과 재고 1 (6 빠졌어야 하는데 3만) = lost update + 초과판매
```
→ 핵심 = **read와 write 사이를 누가 못 벌리게 하느냐.** 모든 해법이 이 갭을 다룬다.

### 해법 3갈래 (결국 "원자 or 락")

```
① 원자 (레이스 회피) : 갭을 없앰 — check+act를 한 연산으로
② 락   (줄세우기)    : 갭에 못 끼어들게 잠금 (비관) / 끼면 재시도 (낙관)
③ 직렬화(경합 제거)  : 큐·배치로 한 명만 처리 (actor/single-consumer)
```

### 원자 연산의 본질 = "읽기를 없앤다"

```
나쁨: SELECT qty → 앱에서 qty-3 계산 → UPDATE   (값을 앱이 알아야 함 → 갭)
좋음: UPDATE qty = qty-3 WHERE qty >= 3         (값 모르고 조건만, DB가 한 순간에)
```
- "재고 몇이야?"가 아니라 **"빼도 되는 상태면(>=3) 빼줘, 아니면 실패"**.
- 값을 앱으로 안 끌고 오니 갭·stale·레이스 전부 소멸. 결과는 **영향 행수**로 받음(1=성공, 0=재고부족).
- "락 필요 없다" = **명시적 락 불필요**. DB가 그 행에 짧은 행락을 자동으로 잡아 원자 보장(숨은 것). lock-free 아님.
- Redis `DECR`의 RDB 버전. 단일 카운터 차감의 정석. **다인스턴스에서도 자동으로 맞음.**

### 재시도하냐 = 0행(실패)의 의미

```
version 낙관락 0행 = 일시적 충돌(다른 놈 먼저 감) → 다시 하면 될 수도 → 재시도 O
조건 원자   0행 = 영구 미달(재고 자체 부족)     → 다시 해도 부족   → 실패, 재시도 X
```
→ **낙관락 = 원자연산(CAS/version) + 재시도.** 둘은 별개가 아니라 한 뿌리.
→ 낙관락이 재시도하는 이유 = "read→앱계산→write"라 중간에 끼면 계산이 stale. 원자 UPDATE는 계산을 DB가 통째로 → stale 없음 → 재시도 불필요.

### 속도는 경합 수준(contention)이 정함

```
저경합 (충돌 드묾) → 원자/낙관 빠름 (블로킹 X, 재시도 거의 X)
고경합 (충돌 잦음) → 낙관 재시도 폭주로 느려짐 → 비관(대기)이 오히려 유리
```
→ "원자가 항상 빠름"은 저경합 한정. 재고 1개에 수천 주문 = 고경합 = 낙관 재시도 지옥.

### 락 스코프 = 상태가 사는 곳까지 올라가야

```
JVM 메모리 객체   → mutex / synchronized   (인프로세스)
DB 행 (공유)      → 행락 FOR UPDATE / 원자 UPDATE WHERE
인스턴스 넘는 자원 → 분산락 Redis SET NX (+ fencing token)
```
- **mutex는 단일 JVM만 유효.** 웹 인스턴스 여러 개 = JVM 여러 개 → 각자 다른 mutex → 상호배제 깨짐.
- **구원 = 단일 쓰기 primary.** 모든 JVM의 차감이 primary 한 곳으로 모임 → primary의 행락/원자 UPDATE가 직렬화. mutex 깨져도 정합성 살아남.
- **락 단위(granularity) = 테이블 아닌 행/논리자원(SKU 1개).** 테이블 통째 락은 다 막아 동시성 죽음. 행으로 잘게 쪼개야 동시성↑(같은 SKU만 줄섬).
- read replica는 이 문제 무관(읽기 전용). 단 **차감 판단을 replica로 하면 lag stale** → 판단은 무조건 primary.

### 트랜잭션 ≠ 동시성 해결 (흔한 오해)

```
BEGIN
SELECT qty → 10        (plain SELECT, 락 X)
UPDATE qty = 10-3       (READ COMMITTED면 여전히 lost update!)
COMMIT
```
- **트랜잭션 = 원자성(롤백) 그릇.** 끼어듦 막기는 **락(FOR UPDATE) 또는 version(낙관락)**이 따로 한다.
- "트랜잭션으로 묶으면 안전"은 오해 — 읽을 때 잠그거나(비관) 쓸 때 검증(낙관)해야 lost update가 막힘.

**트랜잭션 메커니즘 (오해 교정):**
```
문장은 즉시 DB로 나가 실행됨 (행락 잡힘, 미확정) — "모았다 마지막에 한방" 아님
COMMIT = 확정 (영구화 + 공개 + 락 해제) / ROLLBACK = undo로 되돌림
원자성 = "모았다 한방"이 아니라 "COMMIT 전엔 되돌릴 수 있어서"
락은 각 문장 실행 시점에 잡힘 → 그래서 "트랜잭션 짧게"가 중요
※ JPA는 영속성 컨텍스트 write-behind → flush에 쓰기 몰아 보냄. 단 flush(보내기) ≠ commit(확정)
```

### 원자성 사다리 (자원 늘수록 무거워짐)

```
단일 행, 단일 조건 차감   → 원자 UPDATE WHERE        (락·트랜잭션 불필요) ★
같은 DB, 여러 행/테이블   → 로컬 트랜잭션 BEGIN/COMMIT (여러 행락)
여러 DB / 외부 서비스     → Saga + 보상 트랜잭션       (단일 트랜잭션 불가)
```
- 가르는 선 = **같은 DB 안이냐 / 넘느냐.** 넘으면 한 DB 트랜잭션이 남의 DB·외부 API를 못 잡음 → Saga.
- **트랜잭션 짧게** (락 보유 시간 = 동시성·데드락). **외부 API(결제)는 절대 트랜잭션 안에 X** (락 쥔 채 외부 응답 대기 = 재앙). **락 순서 일관** (데드락 방지).

### 최종 결정 트리

```
재고 차감 동시성?
├ 읽기 필요 없음 (조건만)
│   → UPDATE WHERE qty>=n (원자)   ★기본. 트랜잭션·락 X. 다인스턴스 자동.
├ 읽어서 판단/계산 후 쓰기 (read-modify-write)
│   → 트랜잭션 + 비관락(FOR UPDATE, 대기)  or  낙관락(version, 재시도)
├ 경합 극심 / 복합 워크플로 (차감→결제→알림)
│   → 큐(파티션 키=SKU) + 단일 consumer (직렬화)
└ DB 밖 자원 / 멀티 DB
    → 분산락 (Redis SET NX) + fencing token
```

> **분산락 주의:** best-effort(TTL 만료·GC 멈춤 레이스). 정합성 빡세면 fencing token or DB 제약(unique/version)으로 자원이 거부하게. 격언: **"락으로 정합성 지키지 말고, 자원이 막게 하라."**
> **상호배제 ≠ exactly-once:** 락은 "동시에 둘 안 됨"만 보장. 재시도 중복은 멱등성(idempotency key)으로 따로 막는다.

---

## 추가로 알아둘 개념

### 트랜잭션 격리 수준 (Isolation Level)

ACID 중 I(격리성)를 얼마나 엄격하게 할지 설정

```
엄격하게 격리 → 안전하지만 느림
느슨하게 격리 → 빠르지만 문제 발생 가능
```

#### 발생할 수 있는 문제 3가지

**1. Dirty Read (더티 리드)**
```
A: UPDATE balance = 0  (아직 커밋 X)
B: SELECT balance → 0 읽음
A: ROLLBACK → 취소됨
B: 0으로 처리함 → 망함

= 커밋 안 된 데이터를 읽어버림
```

**2. Non-Repeatable Read (반복 불가능 읽기)**
```
A: SELECT balance → 100
B: UPDATE balance = 50, COMMIT
A: SELECT balance → 50 (어? 아까 100이었는데?)

= 같은 쿼리인데 결과가 달라짐 (UPDATE 때문에)
```

**3. Phantom Read (팬텀 리드)**
```
A: SELECT * FROM orders WHERE user_id = 1 → 3건
B: INSERT INTO orders (user_id = 1), COMMIT
A: SELECT * FROM orders WHERE user_id = 1 → 4건 (귀신?)

= 같은 쿼리인데 row 개수가 달라짐 (INSERT/DELETE 때문에)
```

#### 격리 수준 4단계

| 수준 | Dirty Read | Non-Repeatable | Phantom Read | 성능 |
|------|:----------:|:--------------:|:------------:|:----:|
| READ UNCOMMITTED | O | O | O | 빠름 |
| READ COMMITTED | X | O | O | ↑ |
| REPEATABLE READ | X | X | O | ↓ |
| SERIALIZABLE | X | X | X | 느림 |

```
READ UNCOMMITTED: 커밋 안 된 것도 읽음 → 거의 안 씀
READ COMMITTED: 커밋된 것만 읽음 → Oracle 기본값
REPEATABLE READ: 시작 시점 스냅샷 → MySQL 기본값
SERIALIZABLE: 완전 순차 처리 → 특수한 경우만
```

#### 실무에서는?

대부분 **기본값 그대로** 쓰고, 문제 생기면 그때 조정.

| DB | 기본값 |
|----|--------|
| MySQL | REPEATABLE READ |
| Oracle | READ COMMITTED |
| PostgreSQL | READ COMMITTED |

### 데드락 (Deadlock)

```
A: 1번 잠금 → 2번 기다림
B: 2번 잠금 → 1번 기다림
→ 서로 영원히 대기 (교착 상태)
```

**해결**: 타임아웃, 잠금 순서 통일, DB가 감지 후 하나 롤백

### CAP 정리 (분산 시스템)

```
C (Consistency): 모든 노드가 같은 데이터
A (Availability): 항상 응답
P (Partition Tolerance): 네트워크 분리되어도 동작

→ 3개 중 2개만 선택 가능
```

| 선택 | 예시 |
|------|------|
| CP | MongoDB, HBase |
| AP | Cassandra, DynamoDB |
| CA | 전통적 RDBMS (단일 노드) |

---

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-06-05 | 92% | 재고 동시성 문제로 동시성 전체를 스스로 재구성. check-then-act 갭이 본질임을 직접 도출, "원자=읽기 제거(값 모르고 조건만)"·"낙관=원자+재시도"·"재시도여부=0행이 일시적/영구적"을 자기 언어로 정리. 락 스코프(mutex→행락→분산락)와 mutex 다인스턴스 한계·primary 구원, 트랜잭션≠동시성해결(락/version 필요)까지 도달. 남은 8% = 실제 코드로 손에 익히기 |

---

## 관련

- [트랜잭션_격리수준_동시성.md](트랜잭션_격리수준_동시성.md)
- [idempotency_cas.md](idempotency_cas.md) - 멱등성 + CAS
- [../interview_concepts/distributed_lock.md](../interview_concepts/distributed_lock.md) - 분산락 상세
- TIL `architecture/system_design/saga.md` - 여러 DB/서비스 = Saga 보상
- TIL `architecture/system_design/caching_layers.md` - 캐시 무효화/스탬피드도 "원자 or 락"으로 수렴
- 실습: 재고 동시성 (멱등 → 원자성 → 보상 → 비동기)
