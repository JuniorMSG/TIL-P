---
created: 2026-05-19
updated: 2026-05-19
version: 1
understanding: 80
---

# 분산락 (Distributed Lock)

## ✅ 한 줄 정답
분산락은 DB 강제력 없는 합의된 약속(advisory lock)이라, 보유자 죽음은 **lease**로, 늙은 보유자의 늦은 쓰기는 **fencing token**으로 막는다.

---

## 1. 락 분류 — 두 개의 축

### 축 1: 충돌 처리 전략

| 전략 | 핵심 | 비유 |
|---|---|---|
| **비관락** | 미리 잠금 | 1열로 세움 (대기 발생) |
| **낙관락** | 안 잠금, 충돌 시 재시도 | 다 같이 들어가고 나올 때 버전 체크 |

```sql
-- 낙관락 예시
UPDATE orders SET status='PAID', version=version+1
WHERE id=? AND version=?;
-- 영향행 0 → 누가 먼저 바꿈 → 재시도
```

### 축 2: 락의 유효 범위

| 범위 | 의미 | 비유 |
|---|---|---|
| **단일 DB 락** | 한 DB 인스턴스 안에서만 유효 | 화장실 칸 (DB가 자동 관리) |
| **분산락** | 여러 노드/시스템 간 조율 | 회의실 사용중 팻말 |

→ **두 축은 직교**. 비관락이면서 분산락 가능 (Redis SETNX 등).

---

## 2. 단일 DB 락 vs 분산락

### 단일 DB 락 (행잠금)
```sql
BEGIN;
SELECT * FROM orders WHERE id=1234 FOR UPDATE;
-- 작업
COMMIT; -- 자동 해제
```
- 락이 **트랜잭션에 묶임** (휘발)
- 죽으면 DB가 자동 해제
- **잠글 row가 명확하고 한 DB 안**에 있을 때

### 분산락 (유니크키 INSERT)
```sql
INSERT INTO locks(lock_key, owner, lease_until)
VALUES ('order:1234', 'pod-A', NOW() + INTERVAL 30 SECOND);
-- 성공 = 락 획득, 실패 = 보유자 있음
```
- 락이 **row로 영속화** → 어디서든 SELECT로 확인 가능
- **여러 Pod/시스템이 공유** 가능
- 죽어도 row 안 풀림 → **lease 필요**

### 분산락이 필요한 경우
1. 잠글 자원이 DB row가 아닌 **논리적 작업** (cron job, 외부 API 호출)
2. **여러 샤드/DB**를 가로지르는 작업
3. 외부 시스템과 조율 필요

---

## 3. Advisory Lock vs Mandatory Lock

| | Mandatory (강제) | Advisory (권고) |
|---|---|---|
| 누가 막나 | **DB 엔진이 차단** | 아무도 안 막음 |
| 우회 가능? | 불가 | 가능 (약속 안 지키면) |
| 예시 | `SELECT FOR UPDATE` | 유니크키 INSERT, Redis SETNX |

```
[Advisory 락의 본질]
lock 테이블에 row 있어도, DB는 그게 "락"이라는 의미를 모름.
클라들이 "쓸 때 lock 테이블 먼저 확인하기로" 합의한 것뿐.
약속 안 지키면 무력.
→ 그래서 fencing token으로 저장 계층 강제 검증 추가.
```

---

## 4. Lease — 죽음 대비

### 왜 필요한가
```
유니크키 분산락 → 클라A INSERT lock_row → 클라A 죽음
→ row 그대로 남음 → 영원히 잠김 ❌
→ 해결: lease_until로 시간 제한
```

### 동작
```sql
-- 락 획득 (30초 임대)
INSERT INTO locks(lock_key, owner, lease_until)
VALUES ('order:1234', 'pod-A', NOW() + INTERVAL 30 SECOND);

-- 살아있는 보유자: 5초마다 heartbeat
UPDATE locks SET lease_until = NOW() + INTERVAL 30 SECOND
WHERE lock_key='order:1234' AND owner='pod-A';

-- 만료된 락 탈취
UPDATE locks SET owner='pod-B', lease_until = NOW() + INTERVAL 30 SECOND
WHERE lock_key='order:1234' AND lease_until < NOW();
```

### lease 필요 여부

| 락 종류 | lease 필요? |
|---|---|
| 단일 DB 행잠금 | ❌ DB가 자동 해제 |
| DB 유니크키 분산락 | ✅ 필수 |
| Redis SETNX | ✅ TTL로 |
| ZooKeeper ephemeral | ❌ 세션 끊기면 자동 |

---

## 5. Fencing Token — 늙은 보유자 차단

### 시나리오
```
t=0:    클라A 락 획득 (lease 30s, token=10)
t=10s:  클라A GC pause / 네트워크 끊김
t=30s:  lease 만료
t=31s:  클라B 락 탈취 (token=11)
t=35s:  클라B DB write 완료
t=40s:  클라A 깨어남 → "내가 락 있다고 믿고" DB write 시도
        → fencing token이 없으면? 동시성 이슈 ❌
```

### 동작
```
저장소가 last_token=11 기록 중
클라A: "token=10으로 write" → 저장소 거절 (11 봤음) ❌
클라B: "token=11로 write" → 저장소 승인 ✅
```

### 핵심: **저장 계층이 토큰 검증**해야 함
- 락 서버만 검증하면 무의미 (클라A는 락 서버 안 거치고 바로 DB에 쓰러 감)
- 모든 write가 토큰을 들고 와야 받아주는 구조 필요

### 낙관락 version vs fencing token

| | 낙관락 version | fencing token |
|---|---|---|
| **어디 붙음** | entity row 안 | 락에 부여 |
| **누가 발급** | 본인이 +1 | 락 서버 |
| **누가 검증** | UPDATE WHERE version=? | **저장 계층** |
| **목적** | 동시 수정 충돌 감지 | 늙은 락 보유자 쓰기 차단 |

→ 사촌 개념. 본질은 "단조 증가 카운터로 늙은 쓰기 차단".

---

## 6. 락 Key 설계

### 원칙
| 원칙 | 의미 |
|---|---|
| **자연키 사용** | `orderId`, `(date, shipperId)` 등 비즈니스 의미 |
| **보호 단위와 일치** | 한 트랜잭션이 건드리는 entity 범위 = 락 범위 |
| **충분히 세분화** | 전역 락 금지, 경합 최소화 |
| **너무 좁지도 않게** | 락 단위 < 보호 단위면 정합성 깨짐 |

### MSG 회사 사례 (LOGISPRD-7863)
```
화주별 컷오프 락 → (shipperId) 자연키
- 더 좁게: 주문별 → 같은 화주 정합성 깨짐
- 더 넓게: 전역 → 모든 화주 줄 서기 → 처리량 ↓
→ 화주 단위가 정답

Pool 20 + Barrier 1 조합:
- Barrier 1만 = 전역 직렬화 (다른 화주도 대기)
- Pool 20 추가 = 서로 다른 화주 병렬 가능
→ "비정기 병렬 보장 + starvation 차단" 동시 달성
```

---

## 7. 분산락 구현 방식 비교

| 방식 | 속도 | 정확성 | 자동 해제 | 인프라 |
|---|---|---|---|---|
| **DB 유니크키 INSERT** | 느림 | 정확 | lease | DB만 있으면 |
| **DB 행잠금 (FOR UPDATE)** | 느림 | 정확 | 트랜잭션 종료 시 | DB만 있으면 |
| **Redis SETNX** | 빠름 | 분산 이슈 (Redlock 논쟁) | TTL | Redis |
| **ZooKeeper ephemeral** | 중간 | 매우 정확 (CP) | 세션 끊김 시 | ZK 클러스터 |

---

## 8. 면접 답안 템플릿

### Q. Redis 없이 분산락 어떻게 구현?
```
"DB로 분산락 만드는 3가지 방법이 있습니다.

1. 유니크키 INSERT — lock 테이블에 PK 제약으로 INSERT
   성공 = 획득, 실패 = 보유자 있음

2. 행잠금 (SELECT FOR UPDATE) — 락 테이블 row 잠금

3. Fencing token — 단조 증가 토큰으로 늙은 쓰기 차단

모두 비관 계열 분산락이고,
유니크키 방식은 advisory라 lease로 죽음 대비하고,
fencing token으로 늙은 보유자 쓰기를 막아야 안전합니다."
```

### Q. lease가 왜 필요해?
```
"데이터로 표현되는 분산락(유니크키, Redis SETNX)에서
보유자가 죽으면 락 row가 안 풀려서 영원히 잠깁니다.
시간 제한(lease_until)을 박아두고,
살아있는 보유자는 주기적으로 갱신(heartbeat)합니다."
```

### Q. fencing token이 왜 필요해?
```
"lease 만료로 락이 뺏긴 상황에서,
죽었던 늙은 보유자가 늦게 깨어나 직접 쓰면
동시성 이슈가 발생합니다.

분산락은 advisory라 DB가 강제하지 않으니,
락 줄 때 단조 증가 토큰을 부여하고
저장 계층이 더 큰 토큰만 승인하면
늙은 쓰기는 거절됩니다."
```

---

## 9. 핵심 한 줄 요약

```
🪟 분산락 = 합의된 약속 (advisory)
   - DB 강제력 없음
   - 누가 락 안 지키고 직접 쓸 수도 있음

⏰ lease = 죽음 대비
   - 락에 만료 시간
   - 살아있으면 heartbeat 갱신

🔑 fencing token = 늙은 쓰기 차단
   - 단조 증가 버전
   - 저장 계층에서 검증
```

---

## 참고
- Martin Kleppmann, "How to do distributed locking"
- Redis 공식: SETNX, Redlock
- MSG 회사 LOGISPRD-7863 화주별 락 설계 (Pool 20 + Barrier 1)

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-05-19 | 80% | 비관/낙관, 단일/분산, lease, fencing token 모두 자기 말로 정리 가능. 화장실/팻말 비유로 본질 잡음. 세부 구현(Redis Redlock, ZK 동작 원리)은 추가 학습 필요 |
