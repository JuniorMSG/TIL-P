---
created: 2026-05-26
updated: 2026-06-04
version: 2
understanding: 90
---

# 캐시 계층 (Caching Layers)

> 거의 모든 시스템 디자인에서 등장. 가까울수록 빠르고 싸다.
> 본질 = 메모리 계층(싼 거 앞 / 비싼 거 뒤) + locality. 자주 쓰는 것만 앞에 두면 평균이 빨라진다.

## 핵심 원리

```
[Client] 가까울수록 ↑ (빠름, 저비용)

1. 브라우저 캐시      ← 0ms, 무료
2. CDN (Edge)        ← 10~50ms
3. LB 캐시           ← 1ms (옵션)
4. App 인메모리       ← 1ms (Caffeine, Guava)
5. Redis (분산)       ← 1~5ms
6. DB                ← 10~100ms (디스크)

[DB] 가장 멀음 (느림, 비쌈)
```

→ **위쪽일수록 hit ratio 높아야 효율 큼**.

---

## 각 계층 역할

### 브라우저 캐시
```
HTTP Cache-Control, ETag 헤더
정적 자산 (이미지, JS, CSS)
사용자 디바이스에 저장 — 서버 부담 0
```

### CDN (Content Delivery Network)
```
위치: 사용자 지역 엣지 (서울/도쿄/싱가포르 등)
무엇: 정적 + API 응답 (옵션)
TTL: 분~시간
가격: 트래픽 비용 (S3 보다 비쌈)
사례: CloudFront, Cloudflare, Akamai, Fastly
```

### App 인메모리 캐시
```
위치: 앱 서버 JVM/프로세스 내부
사용: 초인기 데이터 수백~수천 개 (Caffeine, Guava)
주의: 서버마다 다른 캐시 → consistency 약함
```

### Redis (분산 캐시)
```
위치: 같은 데이터센터, LAN 내
사용: shortCode→longUrl 같은 핵심 KV
TTL: 일~주
용량: 수~수십 GB / 인스턴스, 클러스터로 TB
```

### DB
```
최후 보루. 캐시 모두 miss 시 도달.
RDB/NoSQL.
```

---

## 캐시 전략 5가지 (읽기 2 + 쓰기 3)

읽기·쓰기 패턴은 **직교(orthogonal)** — 조합해서 씀. 가르는 축은 **"캐시가 DB 커넥터를 들고 인라인으로 앉냐(똑똑이) / 옆에 멍청이로 앉냐"**.

```
{Cache-aside, Write-around} = 앱이 주체 (캐시는 멍청한 KV)
{Read-through, Write-through, Write-back} = 캐시가 주체 (DB 커넥터 직접 보유)
```

### 읽기 — "miss 시 누가 DB 읽나"

| 패턴 | miss 시 DB 읽는 주체 | 특징 |
|------|--------------------|------|
| **Cache-aside** (Lazy) | **앱** | 캐시 죽어도 앱이 DB 직접 → 장애 격리. 제일 흔함 |
| **Read-through** | **캐시** | 앱은 캐시만 봄. 코드 깔끔, 캐시 죽으면 읽기 마비 |

```
Cache-aside Read:  앱 캐시GET → miss → 앱 DB SELECT → 앱 캐시SET
Read-through Read: 앱 캐시GET → (캐시가 알아서 DB fetch) → 값만 받음
```
→ 차이 = miss 시 DB 읽는 게 앱이냐 캐시냐. 그뿐.

### 쓰기 — "캐시·DB를 어떤 순서/타이밍으로"

| 패턴 | 동작 | 트레이드오프 |
|------|------|------------|
| **Write-through** | 캐시 SET + DB UPDATE **동시** (둘 다 성공해야 응답) | 캐시 항상 최신 ↑ / 쓰기 느림 |
| **Write-around** | DB만 UPDATE, **캐시 우회** (다음 read 때 채워짐) | 안 읽힐 데이터로 캐시 오염 방지 |
| **Write-back** (behind) | 캐시만 SET → 즉시 응답 → **나중에 비동기** DB flush | 쓰기 가장 빠름 / 캐시 죽으면 유실 |

> **Write-back 주의:** "DB 안 씀"이 아니라 "지금 안 쓰고 **나중에** 따라 씀(behind)". 응답 시점엔 캐시에만 존재 → 그래서 빠르고, 그래서 위험.

> **Write-around 주의:** 순수 WA는 캐시를 안 지움 → 그 키가 **이미 캐시돼 있으면 stale 박힘**. "안 읽힐 데이터" 한정 안전. 캐시될 키면 invalidate를 같이 해야 함.

### 선택 로직 (3축으로 역산)

```
쓰기:읽기 비율 + 유실 허용치 + 일관성 요구  → 패턴이 정해짐

읽기 압도 (100:1)   → Cache-aside + invalidate-on-write   ★기본값
일관성 빡셈 (금융)   → Write-through
쓰기 폭주 + 유실 OK  → Write-back (조회수·좋아요 카운터)
쓴 거 잘 안 읽힘     → Write-around (로그성)
```

---

## 효율 계산 — Hit Ratio 시뮬레이션

```
가정: 피크 클릭 QPS 30,000

CDN hit 30% → CDN 처리 9,000
↓
Redis hit 65% → Redis 처리 13,650
↓
DB 처리: 7,350 QPS

→ 단일 RDB 5~10k QPS 한계 → 간신히 통과
→ 캐시 없었으면 30k QPS → DB 폭주
```

→ **계층 캐시로 DB 부담 75% 감소**.

---

## 캐시 무효화 — 가장 어려운 문제

```
"There are only two hard things in CS:
 cache invalidation and naming things." — Phil Karlton
```

### 무효화 방식

```
① TTL          : 시간 지나면 자동 만료 (간단, 늦은 만료 위험)
② 명시 삭제    : DELETE 시 캐시 명시 invalidate
③ Cache Bust   : URL 에 버전 (v=123)
④ Pub/Sub      : 변경 이벤트 발행 → 캐시 노드 일괄 무효화
```

### 케이스별

```
URL 단축      : 거의 변경 안 됨 → TTL 만 잘 잡기
SNS 좋아요    : 매 클릭 변경 → 비정규화 + Cache-aside
가격 정보     : 정확도 중요 → Pub/Sub + 짧은 TTL
```

### 무효화 레이스 — read-miss + 동시 write (cache-aside 함정)

```
T1 Reader: 캐시 miss, DB 읽음 → 옛값 V0 손에 듦
T2 Writer: DB UPDATE V1, 캐시 DELETE
T3 Reader: 캐시 SET V0   ← Writer의 DELETE 뒤에 늦게 도착
결과: 캐시에 V0 박힘 (TTL까지 stale)
```
→ 핵심 = Reader가 "옛값 들고 와서 늦게 SET". 이거 하나 막으면 됨.

### 방어 5겹 (싼 것 → 튼튼한 것)

```
① TTL                무조건 깖. stale을 영구 → 시한부로. 최후의 그물.
② 순서: DB커밋 → 캐시 DELETE
        - SET 아닌 DELETE (동시 쓰기 순서 역전 stale 회피)
        - 커밋 후 (커밋 전 지우면 틈에 옛값 재적재)
        - 캐시 먼저 안 함
③ Delayed double-delete  캐시DEL → DB UPDATE → (수백ms) → 캐시DEL 한 번 더
        → 늦게 SET된 V0를 두 번째 DEL이 쓸어냄 (①번 레이스 정조준)
④ Lease / mutex      miss 시 lease 토큰 발급, 토큰 보유자만 SET 가능.
        invalidate 오면 토큰 무효화 → 늦은 SET 거부 (FB memcache)
⑤ CDC 무효화         앱은 DB만 씀. 별도 컨슈머가 binlog(Debezium/Canal) 구독 → 캐시 DEL.
        dual-write 제거, 커밋된 것만 무효화 보장. production 끝판왕.
```

→ 조합: **기본 ①+② (90% 충분)** / 핫키 stampede → +④ / 강일관성·대규모 → +⑤.
→ 철학: stale을 **0으로 만드는 게 아니라 "허용 시간 안에 가둔다"**. 완벽 일관성 원하면 캐시를 빼라.

### invalidate는 왜 SET 아닌 DELETE인가

```
쓰기 두 개 동시 → 캐시 SET 순서가 DB와 역전 가능 → stale 박힘
DELETE는 "지워놓고 다음 read가 알아서 최신 채움" → 그 레이스 회피
단순한 게 이김.
```

---

## 캐시 함정 — 면접 단골

### Thundering Herd / Cache Stampede (핫키 만료 동시 폭주)

```
인기 키 TTL 만료 → 동시 수천 요청이 전부 miss → DB 폭주
```

방어는 뿌리가 둘:

```
A. 만료를 안 맞게 한다 ("miss 자체를 피함")
   - refresh-ahead       : 만료 전 백그라운드 갱신
   - XFetch (확률적 조기만료): reader마다 만료 가까울수록 확률↑로 각자 갱신
   - TTL jitter          : TTL 랜덤 ± → mass expiry(동시 만료) 방지
   - never-expire + 비동기 갱신

B. miss는 나도 한 명만 DB ("miss 비용을 1명으로 가둠")  ★실무 1순위
   - single-flight 락    : miss 시 한 명만 DB, 나머지 대기
   - stale-while-revalidate: 옛값 내주며 뒤에서 한 명 갱신 (아무도 안 막힘)
```

→ **A = miss 피함, B = miss 비용 1명으로 가둠.** 면접 정석은 B 먼저(예측 불필요, 어떤 패턴이든 먹힘), A는 보조.

#### 분기: 키 집합을 미리 아느냐

```
키 적고 알고있음 (랭킹·환율·설정) → A 계열 (refresh-ahead, 배치)
키 많고 모름 (유저별·롱테일)       → B 계열 (single-flight) ★일반 캐시 기본
```

#### refresh-ahead의 자체 스탬피드 (함정)

```
"남은 TTL < 임계값이면 갱신" → 그 구간 reader 수백이 전부 갱신 시도
→ 스탬피드를 앞으로 당겼을 뿐. "누가 갱신?"이 빈칸.
```
빈칸 채우는 3법:
```
① 갱신에 락(single-flight): 한 명만 갱신, 나머진 "아직 유효한 옛값" 반환 (안 막힘)
② XFetch 확률            : 경계 없애 확률로 ~한 명만 트리거
③ 백그라운드 워커        : reader 빼고 워커 1개가 갱신 (known hot set)
```

#### single-flight 락 구현 (Redis)

```
GET key → 있으면 반환
miss:
  ok = SET lock:key <token> NX EX 5      ← 핵심 한 줄
  if ok:                                  # 유일한 로더
      val = DB 조회; SET key val EX <ttl>; DEL lock:key (내 token일 때만, Lua)
      return val
  else:                                   # 딴 놈 로딩 중
      락 → sleep 후 GET 재시도 / SWR → 옛값 반환
```
- **NX** = 키 없을 때만 → 딱 한 명 획득. **EX** = 락 보유자 죽어도 자동 해제(데드락 방지).
- **token** = 내 락만 내가 지움 (만료 후 남의 락 삭제 방지).
- **락 TTL** = DB 조회시간 넉넉히 덮게. 짧으면 두 명 로딩, 길면 죽을 때 대기 길어짐.
- **범위:** 인프로세스 락(앱 1대 안, 싸다) → 분산락(전 인스턴스 1명, Redis). N대 적으면 로컬만으로 충분, 진짜 비싼 쿼리 + 다인스턴스만 분산락.
- **SWR을 Redis로:** 물리 TTL(길게) ≠ 논리 만료(짧게) 두 겹. 논리 만료 지나면 옛값 주며 락 잡고 갱신.

### Hot Key (특정 키 폭주)
```
한 키 QPS 너무 높음 → Redis 단일 노드 한계
해결:
  - 키 분할 (key_1, key_2, ... 다중 복제)
  - 앱 로컬 캐시 강제
  - CDN 캐싱
```

### Cache Stampede / Cache Penetration
```
존재하지 않는 키 반복 조회 → DB 매번 도달
해결:
  - Null 값도 짧은 TTL 로 캐시
  - Bloom Filter 로 사전 차단
```

---

## TTL 선택 가이드

```
정적 자산         : 1년 (변경 시 URL hash 변경)
인기 콘텐츠 메타  : 1일
사용자 프로필     : 5~30분
세션·인증 토큰   : 30분~24시간
실시간 카운터     : 10초~1분
```

→ "변경 빈도" 와 "stale 허용도" 의 균형.

---

## 모니터링 지표

```
Hit Ratio          : 캐시 적중률 (90%+ 목표)
Miss Ratio         : 1 - hit
Eviction Rate      : 메모리 부족으로 강제 제거
Latency P50/P99    : 응답 시간
Connection Pool    : Redis 클라이언트 자원
```

---

## 한 줄 결론

```
"캐시 = 계층적, hit ratio 높이는 게 곧 비용·성능 최적화"
무효화/스탬피드 = 결국 '원자(레이스 회피) or 락(줄세우기)' 둘로 수렴.
```

---

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-06-04 | 90% | 5패턴을 자기 언어로 재구성(이름↔동작 매핑), 주체 분류(앱/캐시) 스스로 도달. 무효화 레이스·스탬피드 A/B를 먼저 짚고 refresh-ahead 자체 스탬피드까지 발견. Redis SET NX EX 구현 직관 정확. 남은 1할 = CDC/lease 실구현 경험 |

---

## 관련

- [README.md](README.md)
- [playbook.md](playbook.md) - STEP 6 캐시 계층
- [url_shortener.md](url_shortener.md) - 캐시 계층 실제 적용
- [../algorithms/interview_design/lru_cache.md](../../algorithms/interview_design/lru_cache.md)
- TIL `backend/` 의 cache_strategy.md
