# Resilience 패턴

> 분산 시스템이 장애·부하·지연에도 견디게 하는 패턴 모음.
> "장애는 불가피하다, 우아하게 견디자."

---

## 왜 Resilience 인가

```
분산 시스템 = 장애 불가피
  - 네트워크 끊김
  - 노드 죽음
  - 외부 API 느림·죽음
  - 트래픽 폭주

→ "장애 막기" 불가능 → "장애에도 견디기" 가 목표
→ Resilience = 회복 탄력성
```

---

## 핵심 패턴 8가지

| 패턴 | 목적 | 키워드 |
|---|---|---|
| Circuit Breaker | 장애 전파 방지 | 차단 ([circuit_breaker.md](circuit_breaker.md)) |
| Retry | 일시 장애 복구 | 재시도 |
| Timeout | 무한 대기 방지 | 시간 제한 |
| Backoff | 폭격 방지 | 점진 지연 |
| Bulkhead | 자원 격리 | 격벽 |
| Fallback | 경험 끊김 최소화 | 차선책 |
| Rate Limiter | 과부하 방지 | 속도 제한 ([rate_limiter.md](rate_limiter.md)) |
| Failover | 가용성 유지 | 노드 전환 ([failover.md](failover.md)) |

---

## 외부 호출 보호 4종 세트 + α

```
외부 API 호출 시 보통 함께:

1. Timeout        : 5초 안에 응답 없으면 포기
2. Retry          : 실패 시 3번 재시도
3. Backoff        : 재시도 간격 1s→2s→4s
4. Circuit Breaker : 누적 실패 시 차단

+ Fallback        : 최종 실패 시 차선책
+ Bulkhead        : 자원 격리
```

→ 마이크로서비스 표준 조합.

### 흐름

```
외부 호출
  ↓
[Bulkhead] 전용 스레드 풀
  ↓
[Circuit Breaker] OPEN? → 즉시 Fallback
  ↓ CLOSED
[Timeout] 5초 타이머
  ↓
[Retry] 실패 시 재시도
  ↓
[Backoff] 간격 점진 증가
  ↓
최종 실패 → [Fallback] 차선책
```

---

## Retry — 재시도

```
일시적 장애 (네트워크 깜빡임) → 자동 재시도

주의:
  - 멱등성 필수 (재시도 시 중복 방지)
  - 최대 횟수 제한 (무한 재시도 X)
  - Backoff 와 결합
  - Circuit Breaker 와 결합
```

### Retry vs Circuit Breaker
```
Retry: 일시 장애 (몇 번 하면 성공)
Circuit Breaker: 지속 장애 (재시도 무의미 → 차단)

조합:
  실패 → Retry 3번 → 그래도 실패 → CB 카운트 ↑ → OPEN
```

→ **Retry 결과가 Circuit Breaker 입력**.

---

## Timeout — 시간 제한

```
응답 N초 안에 안 오면 포기

이유:
  무한 대기 → 스레드 점유 → 자원 고갈
  "느린 응답" 도 장애로 간주

설정:
  Connection Timeout: 연결 수립 (보통 1~3초)
  Read Timeout: 응답 대기 (보통 5~30초)
```

---

## Backoff — 점진 지연

```
Fixed:        1s, 1s, 1s          (고정)
Linear:       1s, 2s, 3s          (선형)
Exponential:  1s, 2s, 4s, 8s      (지수) ← 표준
Exponential + Jitter:
              1s, 2.3s, 3.8s, 9.1s (랜덤 추가)
              → 여러 클라이언트 동시 재시도 분산
              → Thundering Herd 방지
```

→ **Exponential + Jitter 가 표준** (AWS 권장).

---

## Bulkhead — 격벽

```
배의 격벽 비유:
  한 칸 침수 → 다른 칸 보호 → 배 안 가라앉음

소프트웨어:
  서비스 A 호출용 스레드 풀 10개
  서비스 B 호출용 스레드 풀 10개
  → A 죽어서 A 풀 고갈돼도 B 정상
```

→ **자원 격리**로 장애 격리.

---

## Fallback — 차선책

```
Plan A 실패 → Plan B 즉시 실행

try {
    return planA();   // 외부 API
} catch (e) {
    return planB();   // 캐시·기본값
}
```

### 다단계 Fallback
```
외부 API → 캐시 (옛 데이터) → 기본값 → 명확한 에러
```

### 도메인별 전략
```
결제 (정확도 절대) : fallback 불가, 명확한 에러
조회 (캐시 허용)   : 캐시 옛 데이터 + 경고
추천 (비핵심)      : 기본값 또는 skip
알림 (best-effort) : 조용히 skip, Outbox 재시도
```

### Fallback vs Backup vs Failover vs Failback

| 단어 | 의미 | 수준 |
|---|---|---|
| Fallback | 응답 실패 → 차선책 | 응답 |
| Backup | 데이터 복사본 | 데이터 |
| Failover | 죽은 노드 → 대체 노드 | 노드 |
| Failback | 복구 후 원위치 복귀 | 노드 |

→ Fallback 만 "응답 수준", 나머지는 노드·데이터.

---

## 조합 예시 (Resilience4j)

```java
@CircuitBreaker(name = "api", fallbackMethod = "fallback")
@Retry(name = "api")
@TimeLimiter(name = "api")
@Bulkhead(name = "api")
public CompletableFuture<Product> getProduct(Long id) {
    return externalApi.call(id);
}

public Product fallback(Long id, Throwable t) {
    return cache.get(id);
}
```

→ 애너테이션 조합으로 여러 패턴 동시 적용.

---

## 도구

```
Java:
  Resilience4j (현 표준)
  Hystrix (Netflix, deprecated 2018)

Service Mesh:
  Istio / Envoy (인프라 레벨 — Retry/Timeout/CB 내장)
  → 코드 변경 없이 적용 추세
```

---

## Trust Boundary — 핵심 사고

```
"무엇을 신뢰하나" 명확화:

신뢰 (내부):
  내 코드, 같은 프로세스
  → 안전망 생략 OK

불신 (외부):
  다른 서비스, 외부 API, 사용자 입력
  → 모든 호출에 Resilience 패턴
```

→ 모든 안정성 패턴 = 외부 의존성(통제권 밖) 보호.

---

## 면접 단골

### Q1. Resilience 패턴이 뭐?
```
장애에 견디는 패턴 모음.
Circuit Breaker, Retry, Timeout, Backoff, Bulkhead, Fallback 등.
```

### Q2. 외부 호출 보호?
```
Timeout + Retry + Backoff + Circuit Breaker
+ Fallback + Bulkhead
```

### Q3. Retry 주의점?
```
멱등성 필수, Exponential Backoff + Jitter,
최대 횟수 제한, Circuit Breaker 결합
```

### Q4. Backoff 왜 Exponential?
```
Fixed: 죽은 서비스 일정 폭격
Exponential: 점점 늘려 부담 ↓
+ Jitter: 동시 재시도 분산 (Thundering Herd 방지)
```

### Q5. Bulkhead 왜?
```
서비스별 스레드 풀 분리
→ 한 서비스 장애가 전체 자원 고갈 X
```

---

## 한 줄 정리

```
"Resilience = 장애에 견디는 설계 모음.
 외부 호출: Timeout + Retry + Backoff + CB + Fallback + Bulkhead.
 멱등성 + Exponential Backoff + Jitter 가 핵심.
 Trust Boundary (외부 의존성) 인식에서 출발."
```

---

## 관련

- [README.md](README.md)
- [circuit_breaker.md](circuit_breaker.md) - 핵심 패턴
- [failover.md](failover.md) - 노드 수준 안정성
- [rate_limiter.md](rate_limiter.md) - 과부하 방지
- [idempotency.md](idempotency.md) - Retry 의 전제
