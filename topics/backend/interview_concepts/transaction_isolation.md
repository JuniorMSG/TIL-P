---
created: 2026-05-20
updated: 2026-05-21
version: 3
understanding: 88
---

# 트랜잭션 격리 수준 · 락 · 이상현상 · 데드락

## 📇 면접 암기 카드 (개념 이해 후 외울 용도)

### ⚠️ 이름 함정 (제일 많이 틀림)
```
REPEATABLE READ      = 격리 수준
Non-Repeatable Read  = 이상현상
→ 격리 수준 이름 = 막는 이상현상의 반대말
```

### 격리 수준 4단계 (누적 차단)
```
RU  커밋 안 된 것도 읽음    → Dirty 발생
RC  커밋된 최신만 읽음      → Dirty 막음 / Non-Repeatable 발생
RR  시작 시점 스냅샷 고정   → Non-Repeatable 막음 / Phantom 발생
SR  직렬화                 → Phantom까지 다 막음
```

### 이상현상 5종
```
Dirty Read          커밋 안 된 쓰레기 읽음
Non-Repeatable Read 남 UPDATE → 같은 행 두 번 읽으니 값 다름
Phantom Read        남 INSERT/DELETE → 행 개수 다름
Lost Update         같은 행, 나중 쓰기가 먼저 쓰기 덮음
Write Skew          각자 다른 행, 합치면 정합성 깨짐
```

### 락
```
모드:  S락(공유·읽기)  X락(배타·쓰기)   → S-S만 호환, X 끼면 충돌
대상:  레코드락(행)  갭락(빈 공간)  넥스트키락(행+갭)
넥스트키락 = (이전, 현재] → MySQL RR이 Phantom 차단
락 범위 = 쿼리 스캔 범위 → 인덱스 못 타면 사실상 전체락
```

### 데드락
```
원인:  락 순서 엇갈림 (T1: A→B, T2: B→A)
       또는 같은 행 lock upgrade (둘 다 S락 → X락)
예방:  락 순서 통일      대응:  lock wait timeout
4조건: 상호배제 · 점유대기 · 비선점 · 순환대기
```

### 층위
```
격리 수준 = 목표(what)  /  락·MVCC = 수단(how)
MVCC = 한 행 여러 버전, 스냅샷 읽기 → 읽기↔쓰기 안 막음
SERIALIZABLE 구현: MySQL=비관락(대기) / PostgreSQL=낙관 SSI(abort+재시도)
```

---

## ✅ 한 줄 정답
격리 수준은 "동시성 이상현상을 어디까지 막을까"라는 **목표(what)**다. 그 목표를 **락**(모드 S/X + 대상 레코드/갭/넥스트키)이나 **MVCC**라는 **수단(how)**으로 달성한다. 락을 잘못 쓰면 **데드락**이 생긴다.

---

## 🗺 전체 지형 (한 장 요약)

```
[목표]  격리 수준 (RC / RR / SERIALIZABLE)
            │
   ┌────────┼────────────┐
   ▼        ▼            ▼
[막을 대상]  [달성 수단]   [수단의 부작용]
이상현상     락 / MVCC     데드락
            │
         ┌──┴──┐
        모드    대상
       (S/X)  (레코드/갭/넥스트키)

한 문장: 격리 수준(목표)을 달성하려고 락을 쓰는데,
        락이 막는 건 이상현상이고, 락을 잘못 쓰면 데드락이 생긴다.
```

---

# 1부. 격리 수준

## 1-1. 본질 — 트레이드오프
```
낮음 → 동시성↑ 성능↑ / 정합성 문제↑
높음 → 정합성↑      / 동시성↓ 성능↓
```

## 1-2. 4단계 — 이상현상 누적 차단

| 격리 수준 | Dirty | Non-Repeatable | Phantom |
|---|---|---|---|
| **READ UNCOMMITTED** | ❌ 발생 | ❌ 발생 | ❌ 발생 |
| **READ COMMITTED** | ✅ 막음 | ❌ 발생 | ❌ 발생 |
| **REPEATABLE READ** | ✅ 막음 | ✅ 막음 | ❌ 발생* |
| **SERIALIZABLE** | ✅ 막음 | ✅ 막음 | ✅ 막음 |

→ 한 칸 올라갈 때마다 이상현상 하나씩 **누적**으로 막음. 격리 수준 이름 = 막는 이상현상의 반대말 (`REPEATABLE READ` = Non-Repeatable Read 제거).

`*` MySQL InnoDB의 RR은 넥스트키락으로 Phantom도 거의 막음 (표준보다 강함).

기본값: MySQL=REPEATABLE READ / PostgreSQL·Oracle=READ COMMITTED

## 1-3. REPEATABLE READ = 시작 시점 스냅샷
```
READ COMMITTED  : SELECT마다 새 스냅샷 → 매번 최신 커밋 → 두 번 읽으면 다를 수 있음
REPEATABLE READ : 트랜잭션 시작 시점 스냅샷 고정 → 끝까지 그 값
```
- ✅ 기존 행의 **값**은 고정 (Non-Repeatable 차단)
- ❌ 새 INSERT/DELETE(범위)는 표준상 못 막음 (Phantom 발생)

---

# 2부. 이상현상 (Anomaly)

## 2-1. 표준 3종 — 격리 수준 정의 기준

| 이상현상 | 원인 | 무엇이 깨지나 |
|---|---|---|
| **Dirty Read** | 커밋 안 된 값 읽음 | 롤백되면 유령 데이터 |
| **Non-Repeatable Read** | 남의 **UPDATE** | 같은 행의 **값**이 다름 |
| **Phantom Read** | 남의 **INSERT/DELETE** | 같은 조건인데 **행 개수**가 다름 |

기억법(깨짐 강도순): Dirty(쓰레기) > Non-Repeatable(값 흔들림) > Phantom(유령 행)

## 2-2. 추가분 — 쓰기 얽힘 (표준 정의 밖)

### Lost Update (갱신 손실)
```
보호장치 없이 두 트랜잭션이 같은 값 읽고 각자 수정
→ 나중 쓰기가 먼저 쓰기를 덮음 → 먼저 한 갱신이 사라짐

잔액 100: T1 읽음(+50), T2 읽음(+30) → T1 씀 150 → T2 씀 130 (T1의 +50 소실)
```
**막는 법:** ① 낙관락(version 체크) ② 비관락(FOR UPDATE) ③ 원자적 UPDATE(`balance=balance+50`)

### Write Skew (쓰기 스큐)
```
두 트랜잭션이 동시에 공통 데이터를 읽고
→ 각자 서로 다른 행을 수정 (상대 행 아님, 각자 자기 행)
→ 서로의 변경 못 봄 → 합치면 제약(불변식) 위반
```
예 — 병원 온콜: Alice·Bob 둘 다 당번. T1은 "Bob 있으니 나 빠짐"(Alice 행), T2는 "Alice 있으니 나 빠짐"(Bob 행) → 둘 다 빠짐 → 당번 0명.

**Lost Update와 차이:**
| | Lost Update | Write Skew |
|---|---|---|
| 건드리는 행 | **같은 행** | **다른 행** |
| 행 락/version으로 막힘? | ✅ | ❌ (다른 행이라 충돌 안 잡힘) |

**막는 법:** SERIALIZABLE / 읽는 행을 명시적 FOR UPDATE / 제약을 한 행으로 모으기. → 스냅샷 격리(RR)의 대표적 한계.

---

# 3부. 락 (Lock)

## 3-1. 두 축 — 모드 × 대상
```
[모드]  S락 / X락          — 어떻게 잠그나
[대상]  레코드락/갭락/넥스트키락 — 무엇을 잠그나
→ 조합됨 ("행을 X락", "갭을 S락")
```

## 3-2. 락 모드 — S락 vs X락

```
S Lock (Shared, 공유)    = 읽기 락. 여러 트랜잭션 동시 보유 가능
X Lock (eXclusive, 배타) = 쓰기 락. 한 트랜잭션만 독점
```

호환성 매트릭스:
|  | S 요청 | X 요청 |
|---|---|---|
| **S 보유** | ✅ OK | ❌ 대기 |
| **X 보유** | ❌ 대기 | ❌ 대기 |

→ **S-S만 호환.** X가 끼면 무조건 충돌. (읽기끼리는 안 막고, 쓰기는 다 막음)

```sql
SELECT ... FOR SHARE;    -- S락 (구: LOCK IN SHARE MODE)
SELECT ... FOR UPDATE;   -- X락
UPDATE / DELETE / INSERT -- 자동 X락 (격리 수준 무관, 쓰기는 항상)
```

- S/X락은 격리 수준과 독립된 **기본 빌딩블록**.
- 쓰기는 어느 격리 수준이든 X락. RR의 일반 SELECT는 락이 아니라 MVCC. SERIALIZABLE은 일반 SELECT도 자동 S락.

## 3-3. 락 대상 — 레코드/갭/넥스트키

```
레코드락   = 행 1개 잠금                [20]
갭락       = 행 사이 빈 공간 잠금 (INSERT 차단)   (10~20)
넥스트키락 = 레코드락 + 갭락 = (이전, 현재]   (10,20]
```

InnoDB 넥스트키락 = `(이전레코드, 현재레코드]` (왼쪽 열림, 오른쪽 닫힘):
```
 -∞ ___ [10] ___ [20] ___ [30] ___ +∞
   └(-∞,10]┘ └(10,20]┘ └(20,30]┘ └(30,+∞) supremum┘
```

- MySQL InnoDB RR이 기본으로 넥스트키락 사용 → 행 + 앞 갭을 잠가 **Phantom까지 차단**.
- **걸리는 범위 = 쿼리가 스캔하는 범위.** 좁은 인덱스 조건이면 좁게, 인덱스 못 타고 풀스캔하면 모든 행+갭 잠금 → 사실상 전체 락.
- → 잠금 읽기(FOR UPDATE, UPDATE)는 반드시 인덱스 타는 조건으로 작성. (인덱스 ↔ 락 범위 직결)
- 대가: 락 범위 넓음 → 데드락 위험↑.

## 3-4. 락 대기 / 타임아웃

```
충돌 → 대기 큐 등록 → 앞 트랜잭션이 락 풀면 다음 대기자 획득

락이 안 풀리면 무한 대기? → 아니. 두 안전장치:
① 데드락(순환 대기)  → DB가 즉시 감지 → victim 롤백
② 단순 긴 대기       → lock wait timeout (MySQL 기본 50초) 초과 → ERROR 1205 → 롤백
```
- 데드락 = 풀릴 가능성 0 확정 → 즉시 끊음
- 단순 대기 = 풀릴 수 있음 → 일단 기다림 → 너무 길면 타임아웃
- Writer starvation 방지: X락 대기 중이면 후속 S락도 큐 뒤로 보냄

---

# 4부. 데드락 (Deadlock)

## 4-1. 정의
```
두 트랜잭션이 서로 상대가 쥔 락을 기다림 → 순환 대기 → 무한 대기

T1: A 잠금 → B 잠그려 함 (B는 T2가 쥠) → 대기
T2: B 잠금 → A 잠그려 함 (A는 T1이 쥠) → 대기
→ 순환 고리 → 데드락
```
원인 = **락 획득 순서 엇갈림** (T1: A→B, T2: B→A).

## 4-2. 데드락 4조건 (하나만 깨도 예방)

| 조건 | 의미 | 깨는 법 | 현실성 |
|---|---|---|---|
| 상호 배제 | 락은 한 번에 하나 | 자원 공유 가능하게 | ❌ 락 본질이라 불가 |
| 점유 대기 | 락 쥔 채 다른 락 대기 | 필요한 락 한 번에 다 잡기 | △ |
| 비선점 | 남의 락 강제로 못 뺏음 | 타임아웃으로 강제 회수 | ✅ |
| 순환 대기 | A→B→…→A 고리 | **락 순서 통일** | ✅✅ |

## 4-3. 예방 — 락 순서 일관성
```
모든 트랜잭션이 자원을 같은 순서로 잠금 (PK/ID 등 일정 기준 정렬)

void transfer(Account from, Account to) {
    Account first  = from.id < to.id ? from : to;   // 항상 ID 작은 것 먼저
    Account second = from.id < to.id ? to : from;
    lock(first); lock(second);
}
```
원리: 같은 순서로 잠그면 막힐 때 그 지점에서 멈춤 → "뒤쪽 자원 쥔 채 앞쪽 기다림"(역방향)이 불가능 → 대기가 단방향 → 순환 고리 안 생김.

```
실무 데드락 대책 = 락 순서 통일(예방) + lock wait timeout(대응)
```

---

# 5부. 격리 수준 × 수단

## 5-1. 격리 수준(목표) vs 락·MVCC(수단) — 층위
```
격리 수준 = 목표 (what) — 결과를 어디까지 보장하나
락/MVCC   = 수단 (how) — 어떻게 달성하나
```
→ "SERIALIZABLE = 비관락"은 틀림. SERIALIZABLE은 목표, 비관락은 한 수단.

## 5-2. MVCC (Multi-Version Concurrency Control)
- 한 행의 여러 버전 보관 → 트랜잭션마다 자기 시점 스냅샷 버전을 읽음.
- RC = 매 SELECT 새 스냅샷 / RR = 트랜잭션 시작 시점 고정. (메커니즘 같고 스냅샷 시점만 다름)
- 이점: **읽기를 락 없이** 일관되게 → 읽기↔쓰기 안 막음. (쓰기는 여전히 X락)
- InnoDB 구현: 행마다 트랜잭션 ID + undo log 포인터, 옛 버전은 undo log 보관.

## 5-3. SERIALIZABLE 구현 — DB별 차이

| | MySQL InnoDB | PostgreSQL |
|---|---|---|
| 방식 | **락 기반 (비관)** | **SSI (낙관)** |
| 동작 | 일반 SELECT도 S락 → 충돌 시 대기 | MVCC 스냅샷 진행 → 위반 감지 시 abort |
| 애플리케이션 | 재시도 불필요 | **재시도 로직 필수** (40001) |
| 충돌 많으면 | 대기/데드락 폭주 | abort 폭주 |

- **SSI** = Serializable Snapshot Isolation. 스냅샷 격리 + 직렬화 위반 감지.
- RC/RR은 둘 다 MVCC. **SERIALIZABLE에서만** 비관(MySQL)/낙관(PG) 갈림.
- Write Skew 차단: MySQL=읽은 행 S락→쓰기 대기 / PostgreSQL=의존성 감지→abort.

---

# 6부. 면접 답안 템플릿

### Q. 트랜잭션 격리 수준 4가지?
```
"READ UNCOMMITTED는 커밋 안 된 값도 읽어 Dirty Read가 발생합니다.
READ COMMITTED는 커밋된 것만 읽어 Dirty를 막지만 Non-Repeatable Read가 생깁니다.
REPEATABLE READ는 시작 시점 스냅샷을 고정해 Non-Repeatable을 막습니다.
SERIALIZABLE은 Phantom까지 막아 직렬 실행을 보장합니다.
위로 갈수록 이상현상을 누적해서 막고 동시성은 떨어집니다."
```

### Q. 공유 락 vs 배타 락?
```
"공유 락(S)은 읽기 락으로 여러 트랜잭션이 동시에 가질 수 있고,
배타 락(X)은 쓰기 락으로 한 트랜잭션만 가집니다.
S-S만 호환되고 X가 끼면 무조건 충돌합니다."
```

### Q. MySQL RR이 Phantom을 막는 이유?
```
"넥스트키락 때문입니다. 레코드 락과 갭락을 합친 것으로,
행과 행 앞의 빈 공간을 함께 잠가 새 INSERT를 차단합니다.
그래서 MySQL RR은 표준과 달리 Phantom Read까지 막습니다."
```

### Q. 데드락은 어떻게 막나?
```
"데드락 4조건 중 하나를 깨면 됩니다. 현실적으론 순환 대기를 깨는데,
모든 트랜잭션이 자원을 같은 순서로 잠그게 합니다.
보조로 lock wait timeout을 둬서 생긴 데드락은 롤백으로 끊습니다."
```

### Q. Lost Update vs Write Skew?
```
"Lost Update는 두 트랜잭션이 같은 행을 읽고 각자 수정해 갱신이 덮이는 문제로,
version 체크나 FOR UPDATE로 막습니다.
Write Skew는 각자 다른 행을 수정하는데 합치면 제약이 깨지는 문제로,
같은 행을 안 건드려 행 락으로 못 막고 SERIALIZABLE이 필요합니다."
```

---

# 7부. 핵심 한 줄 요약

```
[격리 수준 4단계 — 누적 차단]
READ UNCOMMITTED → 다 발생 / READ COMMITTED → Dirty 막음
REPEATABLE READ → +Non-Repeatable / SERIALIZABLE → +Phantom

[이상현상] 표준3종(Dirty/Non-Rep/Phantom) + 추가분(Lost Update 같은행 / Write Skew 다른행)

[락] 모드(S/X) × 대상(레코드/갭/넥스트키)
     S-S만 호환. 넥스트키락=레코드+갭 → MySQL RR Phantom 차단
     락 범위 = 쿼리 스캔 범위 → 인덱스 못 타면 사실상 전체락

[데드락] 락 순서 엇갈림 → 순환 대기
        예방=락 순서 통일 / 대응=lock wait timeout
        4조건: 상호배제·점유대기·비선점·순환대기

[목표 vs 수단] 격리 수준=목표 / 락·MVCC=수단
              SERIALIZABLE 구현: MySQL=비관락 / PostgreSQL=낙관 SSI
```

---

## 참고
- Real MySQL 8.0 — 트랜잭션과 잠금, 격리 수준, InnoDB 락
- PostgreSQL 공식 — Transaction Isolation, SSI
- 관련: [[distributed_lock]] (비관/낙관락), [[db_index]] (인덱스 ↔ 락 범위)

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-05-20 | 85% | 4단계 누적 차단, 이상현상 3종, 격리수준=목표/락=수단, MVCC, MySQL/PG 구현 차이 정리 |
| 2026-05-21 | 88% | S/X락(모드)·레코드/갭/넥스트키락(대상) 두 축 구분, Lost Update vs Write Skew(같은행/다른행), 데드락 4조건과 락 순서 통일 예방을 스스로 도출. "넥스트키락=전체락?" 질문에서 인덱스↔락범위 연결 발견. 갭락 S/X 변형, 의도락(IS/IX) 세부는 추가 여지 |
