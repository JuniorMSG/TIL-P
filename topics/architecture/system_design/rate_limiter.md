# Rate Limiter (속도 제한)

> 단위 시간당 요청 수를 제한해 시스템을 보호.
> API·인증·과금의 필수 컴포넌트.

---

## 왜 필요한가

```
보호:
  ❌ DDoS 공격
  ❌ 버그 클라이언트 (무한 루프)
  ❌ 크롤러·봇
  ❌ 한 사용자 자원 독점

긍정:
  ✅ 공정성 (사용자 균등)
  ✅ 과금 정책 (Free 100/min, Pro 1000/min)
  ✅ downstream 보호
  ✅ 비용 관리
```

---

## 4가지 알고리즘

### 1. Token Bucket (가장 흔함)
```
일정 속도로 토큰 충전, 요청 1개 = 토큰 1개 소비
토큰 없으면 거절

예: 버킷 10, 초당 1개 충전
  평소 초당 1개, 버스트 시 최대 10개 한 번에

장점: 버스트 허용
단점: 토큰 충전 관리
사용: AWS API Gateway, Stripe
```

### 2. Leaky Bucket
```
요청을 큐에 넣고 일정 속도로 처리 (물 새듯)
큐 꽉 차면 거절

장점: 출력 트래픽 평탄화
단점: 버스트 못 받음
사용: 네트워크 셰이핑
```

### 3. Fixed Window Counter
```
1분 단위 카운터, 매분 리셋

문제: 경계 문제
  12:00:59 100건 + 12:01:00 100건 = 2초에 200건

장점: 단순
단점: 경계 문제
```

### 4. Sliding Window
```
Sliding Window Log:
  모든 타임스탬프 저장, 최근 60초 카운트
  → 정확, 메모리 큼

Sliding Window Counter:
  Fixed Window + 이전 윈도우 가중 평균
  → 경계 해결 + 메모리 적음
```

---

## 비교 표

| 알고리즘 | 버스트 | 정확도 | 메모리 |
|---|---|---|---|
| Token Bucket | 허용 ✅ | 좋음 | 적음 |
| Leaky Bucket | 차단 | 좋음 | 큐 |
| Fixed Window | 경계 문제 | 낮음 | 매우 적음 |
| Sliding Window Log | 정확 | 최고 | 큼 |
| Sliding Window Counter | 정확 | 높음 | 적음 |

→ **Token Bucket = 일반, Sliding Window Counter = 정확도 필요**.

---

## Token Bucket 구현 (Redis)

```java
// Redis Lua 스크립트 (원자적)
boolean tryAcquire(String key, int capacity, int refillRate) {
    long now = System.currentTimeMillis();
    
    String[] data = redis.hmget(key, "tokens", "lastRefill");
    int tokens = parseOrDefault(data[0], capacity);
    long lastRefill = parseOrDefault(data[1], now);
    
    // 경과 시간만큼 토큰 충전
    long elapsed = now - lastRefill;
    int refill = (int)(elapsed / 1000 * refillRate);
    tokens = Math.min(capacity, tokens + refill);
    
    if (tokens > 0) {
        tokens--;
        redis.hmset(key, "tokens", tokens, "lastRefill", now);
        return true;
    }
    return false;
}
```

→ **Redis + Lua 스크립트로 원자성** (분산 환경 핵심).

---

## 분산 환경 — Redis 중앙 집중

```
문제: 서버 100대 각자 카운터?
  → 한 사용자가 100대 분산 요청 → 한도 100배 뚫림

해결: 중앙 카운터 (Redis)
  모든 서버가 같은 Redis 카운터 참조

간단:
  INCR rate:{user_id}:{minute}
  EXPIRE rate:{user_id}:{minute} 60
  if count > limit: reject
```

---

## 적용 기준·계층

### 기준
```
IP 기반    : DDoS 방어
User 기반  : 공정성·과금
API Key    : B2B 클라이언트별
Endpoint   : 무거운 API 보호
Global     : 전체 시스템 한도
```

### 계층 (다중 방어)
```
1. CDN/WAF (Cloudflare) — DDoS 1차
2. API Gateway — 사용자·API 별
3. App 레벨 — 비즈니스 로직
```

---

## 응답 처리

```
한도 초과:
  HTTP 429 Too Many Requests
  
  Headers:
    Retry-After: 60
    X-RateLimit-Limit: 100
    X-RateLimit-Remaining: 0
    X-RateLimit-Reset: 1234567890
```

→ **클라이언트가 언제 재시도할지 안내** (정직).

---

## 함정

```
1. 분산 카운터 → Redis 중앙 (로컬은 한도 뚫림)
2. Race Condition → INCR (atomic) 또는 Lua
3. 정확도 vs 성능 → Sliding Window Counter 균형
4. Burst 허용 여부 → Token vs Leaky 선택
5. Redis SPOF·병목 → Cluster + 로컬 캐시
```

---

## 실제 사례

```
Stripe    : Token Bucket, 429 + 헤더
GitHub    : 5000/hour (인증), 60 (비인증)
Twitter   : 15분 윈도우
AWS API GW: Token Bucket (burst + rate)
Cloudflare: WAF DDoS 방어
```

---

## 면접 단골

### Q1. 알고리즘 선택?
```
일반 + 버스트: Token Bucket
출력 평탄화: Leaky Bucket
정확도: Sliding Window Counter
간단·근사: Fixed Window
```

### Q2. 분산 환경?
```
Redis 중앙 카운터 (INCR + EXPIRE 또는 Lua)
로컬 카운터는 한도 뚫림
```

### Q3. Fixed Window 경계 문제?
```
12:00:59 100 + 12:01:00 100 = 2초 200건
→ Sliding Window Counter 로 해결
```

### Q4. 응답?
```
429 + Retry-After + X-RateLimit-* 헤더
```

### Q5. 어느 계층?
```
CDN/WAF → API Gateway → App 다중 방어
```

---

## 한 줄 정리

```
"Rate Limiter = 단위 시간당 요청 제한.
 Token Bucket (버스트 허용) 가장 흔함.
 분산은 Redis 중앙 카운터 + Lua 원자성.
 429 + Retry-After 정직한 안내. 다중 계층 방어."
```

---

## 관련

- [README.md](README.md)
- [resilience_patterns.md](resilience_patterns.md) - 과부하 방지 패턴
- [caching_layers.md](caching_layers.md) - Redis 활용
- [../algorithms/interview_design/](../../algorithms/interview_design/) - 자료구조 구현
