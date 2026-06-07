---
created: 2026-05-22
updated: 2026-05-22
version: 1
understanding: 85
---

# 캐시 전략 (Cache Strategy)

## ✅ 한 줄 정답
캐시 전략은 외우는 게 아니라 **요구사항(정합성·성능·트래픽)에서 도출**된다. 읽기 2종 × 쓰기 3종이 직교하는 두 축이고, 상황에 맞게 조합한다.

---

## 1. 읽기 전략 — "캐시 미스 처리를 누가?"

| 전략 | 미스 처리 주체 | 동작 |
|---|---|---|
| **Cache-Aside** (Look-Aside) | **앱** | 앱이 캐시 확인 → 미스면 DB에서 읽어 캐시에 채움 |
| **Read-Through** | **캐시 계층** | 앱은 캐시만 호출 → 미스면 캐시가 알아서 DB 읽고 채움 |

→ 둘 다 결과는 같음(캐시에 채워짐). 차이는 그 로직을 **앱이 짜냐, 캐시 계층이 내장하냐**.

```java
// Cache-Aside — 앱이 직접
Order get(Long id) {
    Order c = redis.get("order:"+id);
    if (c != null) return c;
    Order o = repo.findById(id);
    redis.set("order:"+id, o);
    return o;
}

// Read-Through — 캐시 계층(Spring)이 대행
@Cacheable("orders")
Order get(Long id) { return repo.findById(id); }  // 미스일 때만 실행
```

---

## 2. 쓰기 전략 — "DB를 언제/어떻게 반영?"

| 전략 | 동작 | 특징 |
|---|---|---|
| **Write-Through** | 쓰기 → 캐시 + DB 동시 (관통) | 항상 일치 / 쓰기 느림 |
| **Write-Behind** (Write-Back) | 쓰기 → 캐시 먼저, DB는 나중에 비동기 | 빠름 / 캐시 장애 시 유실 위험 |
| **Write-Around** | 쓰기 → DB만, 캐시는 건너뜀(우회) | 캐시 오염 방지 / 옛 값 있으면 무효화 필요 |

이름이 동작을 말해줌:
- `through` = 관통 (캐시 거쳐 DB까지)
- `behind` = 뒤늦게 (DB 쓰기가 뒤처져 따라옴)
- `around` = 우회 (캐시를 돌아서 DB로 직행)

### Write-Around 주의 — 무효화 짝꿍
```
Write-Around = 캐시에 "새 값을 안 쓴다"
→ 근데 캐시에 옛 값이 남아있으면 stale!
→ 무효화(캐시 키 삭제)를 같이 해야 함
→ "캐시에 안 쓴다"와 "옛 값 지운다"는 별개 결정
```

---

## 3. 두 축은 직교 — 조합하기 나름

```
[읽기 축]  Cache-Aside / Read-Through
[쓰기 축]  Write-Through / Behind / Around
→ 직교(orthogonal). 읽기 1 × 쓰기 1 = 조합
```

### 주체로 짝짓는 게 자연스러움
```
[앱 주체]
  Cache-Aside  ↔  Write-Around + 무효화
  (읽기도 앱, 쓰기도 앱 → 캐시 제어가 앱에 일관)

[캐시 계층 주체]
  Read-Through  ↔  Write-Through / Write-Behind
  (@Cacheable + @CachePut 등)
```
→ 단 강제는 아님. 앱 주체로 가면서 Write-Through 동작을 앱이 직접 코딩해도 됨. **"동작"과 "주체"는 또 다른 축.**

---

## 4. 전략 = 요구사항에서 도출

```
"정합성 중요?"        → 쓰기 동기 = Write-Through
"조회가 너무 느림?"   → 읽기 캐싱 = Cache-Aside / Read-Through
"쓰기 폭주 + 유실 OK?" → Write-Behind (조회수·좋아요)
"써도 곧 안 읽힘?"    → Write-Around (로그 등 — 캐시 오염 방지)
```

→ 이름을 외워서 고르는 게 아니라, **요구사항 판단 → 동작 결정 → 결과가 곧 전략 이름**.

---

## 5. 실무 표준 조합

```
일반 조회 캐싱   → Cache-Aside + Write-Around + 무효화
                  쓰기 = DB 갱신 + 캐시 키 삭제
                  읽기 = 미스면 DB→캐시 채움
                  핵심: "쓸 땐 캐시 비우고, 읽을 때 채운다"

캐시 계층 위임   → Read-Through + Write-Through (@Cacheable / @CachePut)
카운터(좋아요)   → Write-Behind (유실 감내 가능)
```

---

## 6. 면접 답안 템플릿

### Q. 캐시 전략 설명?
```
"읽기는 Cache-Aside가 흔합니다. 앱이 캐시를 먼저 보고
미스면 DB에서 읽어 캐시에 채웁니다.
쓰기는 Write-Through(캐시·DB 동시), Write-Behind(캐시 먼저 DB 나중),
Write-Around(DB만)가 있고,
정합성이 중요하면 Write-Through, 쓰기 성능이 중요하면 Write-Behind를 씁니다."
```

### Q. Cache-Aside vs Read-Through?
```
"둘 다 캐시 미스 시 DB에서 읽어 캐시에 채우는 건 같습니다.
차이는 그 로직을 앱이 직접 짜느냐(Cache-Aside),
캐시 계층이 내장해 대행하느냐(Read-Through)입니다.
Spring의 @Cacheable이 Read-Through 방식입니다."
```

### Q. 캐시 쓸 때 정합성?
```
"DB 갱신 시 캐시를 무효화해야 stale 데이터를 막습니다.
쓰기가 캐시를 직접 갱신하지 않고 삭제만 하면,
다음 읽기가 Cache-Aside로 최신 값을 채웁니다."
```

---

## 7. 핵심 한 줄 요약

```
[읽기] Cache-Aside(앱이 미스 처리) / Read-Through(캐시 계층이 대행)
[쓰기] Write-Through(동시) / Write-Behind(DB 나중) / Write-Around(DB만)

두 축 직교 → 조합. 주체(앱/캐시 계층) 맞추면 자연스러운 짝.
전략 = 요구사항(정합성·성능·트래픽)에서 도출되는 것.
```

---

## 참고
- 관련: [[transaction_isolation]] (캐시 정합성 ↔ DB 정합성), [[db_index]]
- AWS / Microsoft 캐싱 패턴 문서

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-05-22 | 85% | 읽기 2종·쓰기 3종 동작 구분, 직교 조합, 주체(앱/캐시 계층) 축 분리, "전략은 요구사항에서 도출" 통찰 도달. Cache Stampede·TTL Jitter 등 만료 전략은 추가 학습 여지 |
