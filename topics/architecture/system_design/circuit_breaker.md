# Circuit Breaker (회로 차단기)

> 장애 발생한 외부 호출을 자동 차단해 시스템 전체를 보호.
> 마이크로서비스 안정성의 핵심.

---

## 왜 필요한가 — Cascading Failure

```
서비스 A → B → C

C 죽음 (DB 문제)
  ↓
B 의 호출 timeout 누적 → B 스레드 풀 고갈
  ↓
A 의 호출 timeout 누적 → A 스레드 풀 고갈
  ↓
전체 마비 (도미노)
```

### Circuit Breaker 없을 때
```
C 죽었는데 A 가 계속 호출:
  매번 timeout 5초 대기
  100 QPS × 5초 = 500 thread 점유
  → A 자원 고갈 → A 도 죽음
```

→ **죽은 외부 호출을 빨리 포기**해야 본인이 산다.

---

## 핵심 아이디어 — 전기 차단기

```
집 차단기: 과전류 → 자동 OFF → 집 보호 → 잠시 후 재시도

소프트웨어: 외부 호출 실패 누적 → Circuit OPEN
          → 호출 차단 (즉시 실패) → 잠시 후 재시도
```

---

## 3가지 상태

### CLOSED (정상)
```
호출 통과 ✅
실패 카운트 누적
실패율 임계 초과 → OPEN
```

### OPEN (차단)
```
호출 즉시 실패 (Fast Fail) ❌
외부 호출 안 함 (자원 절약)
타이머 → 일정 시간 후 HALF_OPEN
```

### HALF_OPEN (시험)
```
일부 호출만 통과 (테스트)
성공 N번 → CLOSED 복귀
실패 → 다시 OPEN
```

### 상태 전이
```
       실패 임계 초과
CLOSED ─────────────→ OPEN
   ↑                    │ 타임아웃
   │ 성공               ↓
   └──── HALF_OPEN ←────┘
              실패 → OPEN
```

---

## 임계값 설정

```
failureRateThreshold      : 50%   (실패율 50% 초과 시 OPEN)
minimumNumberOfCalls      : 10    (10건 이상에서만 판단)
slidingWindowSize         : 100   (통계 윈도우)
waitDurationInOpenState   : 30s   (OPEN 유지)
permittedCallsInHalfOpen  : 5     (HALF_OPEN 테스트)
```

### Count-based vs Time-based
```
Count: 최근 100건 중 50건 실패 → OPEN
Time: 최근 60초 중 50% 실패 → OPEN (트래픽 변동에 강함)
```

---

## Fallback (차단 시 응답)

```
Circuit OPEN 시 호출 막힘 → 무엇 반환?

도메인별:
  결제: 명확한 에러 + 재시도 가이드
  조회: 캐시 옛 데이터 + 경고
  추천: 인기 상품 (기본값) 또는 skip
  알림: 조용히 skip + Outbox 재시도
```

→ **조용한 실패 X, 명확한 장애 알림 O** 가 정석.

---

## 명확한 장애 알림이 정석인 이유

```
조용히 실패 ("로딩 중..."):
  사용자 30초 대기 → 재시도 → 또 실패 → 이탈
  고객센터 문의 폭주

명확한 알림 ("결제 점검 중, 잠시 후"):
  사용자 즉시 인지 → 다음 행동 결정
  신뢰 유지, 운영 비용 ↓
```

→ **사용자 신뢰 + 운영 효율** 모두 잡음.

---

## 구현 (Resilience4j)

```java
@CircuitBreaker(name = "productService", fallbackMethod = "fallback")
public Product getProduct(Long id) {
    return restTemplate.getForObject("/products/" + id, Product.class);
}

public Product fallback(Long id, Throwable t) {
    return productCache.get(id);  // 캐시
}
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      productService:
        failureRateThreshold: 50
        waitDurationInOpenState: 30s
        permittedNumberOfCallsInHalfOpenState: 5
        slidingWindowSize: 100
```

---

## Health Check 와 다름 — 헷갈림 주의

```
Health Check (K8s liveness/readiness):
  "이 Pod 자체가 살아있나?"
  → 인프라 레벨, 자기 상태
  → 죽으면 재시작, LB 차단

Circuit Breaker:
  "내가 호출하는 외부 서비스가 응답하나?"
  → 애플리케이션 레벨, 외부 호출
  → 실패 누적 시 호출 차단
```

→ **방향 반대**. Health Check = 자기 자신, CB = 외부 호출.

### 시간 스케일 보완
```
Pod B 죽음:
  CB OPEN: 5초 만에 차단 (빠름)
  K8s liveness: 30초 후 인식 → 재시작 (느림)
→ CB 가 그 30초 동안 보호
```

---

## "외부" 가 핵심

```
Circuit Breaker 대상 = 통제권 밖 모든 호출:
  - 다른 마이크로서비스
  - 외부 API (PG, 택배, OpenAI)
  - DB, Redis, ES (별 프로세스)
  - 메시지 큐

내부 (CB 불필요):
  - 같은 프로세스 함수·메서드 호출
```

→ **Trust Boundary 밖 = CB 적용**.

---

## 도구

```
Java: Resilience4j (현 표준), Hystrix (deprecated 2018)
Service Mesh: Istio / Envoy (인프라 레벨)
Go: gobreaker, hystrix-go
Python: pybreaker
```

---

## 함정

```
1. 임계값 튜닝 어려움 (민감하면 정상도 차단, 둔감하면 보호 X)
2. Fallback 도 실패 가능 (다단계 fallback)
3. HALF_OPEN 테스트가 죽은 서비스 폭격 (천천히·적게)
4. 분산 CB 상태 (인스턴스 단위 vs Redis 공유)
5. 모니터링 필수 (OPEN 발생 → Slack/PagerDuty)
```

---

## 면접 단골

### Q1. Circuit Breaker 왜?
```
외부 의존성 장애 전파 방지.
죽은 서비스 호출 timeout 누적 → 스레드 풀 고갈 → 본인도 죽음.
빨리 포기해서 자원 보호.
```

### Q2. 3 상태?
```
CLOSED: 정상 통과
OPEN: 즉시 실패 (Fast Fail)
HALF_OPEN: 테스트 트래픽으로 회복 시도
```

### Q3. Retry vs Circuit Breaker?
```
Retry: 일시 장애 자동 복구
CB: 영구 장애 차단
→ Retry 결과가 CB 입력
```

### Q4. Fallback?
```
캐시 / 기본값 / 빈 응답 / 명확한 에러
핵심 API 는 에러, 비핵심은 skip
```

### Q5. Health Check 와 차이?
```
Health Check: 자기 Pod 상태 (인프라)
CB: 외부 호출 상태 (앱)
다른 레벨 보완적 동작
```

---

## 한 줄 정리

```
"Circuit Breaker = 외부 호출 실패 누적 시 자동 차단.
 CLOSED → OPEN → HALF_OPEN 순환.
 장애 전파 방지 + 자원 보호.
 외부 의존성(Trust Boundary 밖) 에 적용."
```

---

## 관련

- [README.md](README.md)
- [resilience_patterns.md](resilience_patterns.md) - 전체 패턴 중 하나
- [failover.md](failover.md) - 노드 수준 보완
- [load_balancer.md](load_balancer.md) - Health Check 비교
