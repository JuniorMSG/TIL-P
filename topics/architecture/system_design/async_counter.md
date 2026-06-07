# 비동기 카운터 패턴

> 모든 대규모 시스템의 절대 표준. 동기 카운터를 피하는 이유와 방법.

## 왜 비동기인가

```
동기(매 이벤트마다 DB UPDATE):
  - DB lock contention (같은 행 N번 UPDATE = 락 충돌)
  - 디스크 IOPS 폭증
  - 응답 latency (DB 응답 기다림)
  - 비용 폭증

비동기 카운터:
  - 메모리 INCR (O(1), 락 적음)
  - 응답 즉시
  - 배치로 DB 부담 1/1000
  - eventual consistency 만 양보
```

→ **사용자가 "초 단위 정확 실시간" 요구하는 경우는 거의 없음**. 분 단위 OK.

---

## 어디서 쓰이나 — 거의 모든 대규모 시스템

```
1. SNS 좋아요·조회수    : 유튜브·인스타·페이스북
2. 광고 클릭/노출      : Google Ads, Meta Ads
3. 결제·은행 TPS 모니터링
4. 게임 동접/KPI
5. CDN·로그 카운트     : 단축 URL 클릭 분석
6. API Rate Limit
7. IoT 센서 집계
8. 추천 시스템 인기도
```

→ MSG 가 "큰 시스템에서 대부분 쓰겠구나?" 짚은 통찰. 정답.

---

## 패턴 3가지

### 패턴 A — Redis INCR + 배치 flush
```
이벤트 발생 → Redis INCR counter:{date}:{key}
1분마다  → Redis GET → RDB INSERT → 누적 또는 RESET
```

**용도**: SNS 좋아요, 조회수, Rate Limit
**장점**: 간단, Redis 자체가 영속 (RDB/AOF)
**단점**: Redis 한 인스턴스 한계 (10만 QPS 정도)

### 패턴 B — Kafka 큐 + Consumer 배치
```
이벤트 발생 → Kafka publish
Consumer → 1000건 모음 → DB batch INSERT
```

**용도**: 로그, 클릭 분석, 광고
**장점**: 영속, 재처리 가능, 다중 Consumer
**단점**: 인프라 복잡도

### 패턴 C — 로컬 메모리 + 주기 push
```
앱 서버 내부 ConcurrentHashMap counter
1초마다 → Redis 에 합산 push → reset
```

**용도**: 극단적 hot key, 초당 100만+ 이벤트
**장점**: Redis 부담 N배 감소
**단점**: 서버 죽으면 1초 분량 손실

---

## 흐름 다이어그램

```
[Event Source]
     ↓ 매 이벤트
[Local Counter / Redis INCR]
     ↓ 주기적 (10초~5분)
[Aggregation Buffer]
     ↓ 배치
[Analytics DB / RDB]
     ↓ 쿼리
[Dashboard / API]
```

→ 모든 단계 응답 path 와 분리. 사용자 latency 영향 0.

---

## 실전 — URL 단축기 클릭 카운터

```
[Client 클릭]
   ↓
[CDN] hit ratio 30% → access log 만 기록
   ↓ miss
[Web Server]
   ↓ Redis GET (longUrl 조회) → 응답 302
   ↓ 비동기 Kafka publish
[Kafka topic: clicks]
   ↓
[Consumer] (5분 배치)
   ↓
[ClickHouse / MySQL clicks 테이블]
```

+ CDN access log:
```
[CDN Edge Buffer]
   ↓ 5분
[S3]
   ↓ S3 Event
[Lambda / EMR]
   ↓
[ClickHouse]
```

→ 클릭 응답 1ms, 통계는 5분 지연.

---

## 트레이드오프

| 항목 | 동기 | 비동기 |
|---|---|---|
| 정확도 | 100% | eventual |
| 응답 latency | ↑ | 즉시 |
| 처리량 | ↓ | ↑ |
| 손실 위험 | 0 | 인프라 따라 |
| 복잡도 | 낮음 | 높음 |
| 비용 | 높음 | 낮음 |

→ **정확도가 절대적인 경우만 동기**. 결제·재고가 대표 예.

---

## 면접 단골 질문

### Q1. 서버 죽으면 메모리 카운터 손실?
```
- Redis 같은 영속 캐시 사용 (AOF / RDB 스냅샷)
- 또는 Kafka 로 영속 (replication factor 3)
- 최악 시나리오 비즈니스 동의 ("1% 손실 OK?")
```

### Q2. 정확한 카운트 필요한 케이스?
```
- 결제·과금     → 동기 처리 (정확도 우선)
- 재고 차감     → 동기 + 분산 락
- SNS 좋아요   → 비동기 (eventual OK)
- 광고 빌링     → 비동기 + 정합성 보정 배치
```

→ **케이스별 분리 설계**. 한 서비스 안에서도 결제는 동기, 통계는 비동기.

### Q3. 멀티 서버 동시 INCR 동기화?
```
- Redis INCR 자체 atomic (단일 노드)
- DB 카운터는 락 충돌 → 그래서 캐시 경유
- 분산 환경은 Consistent Hash 로 키별 단일 노드
```

### Q4. 누적 vs 윈도우 카운터?
```
누적     : counter:user:123 → INCR
일별     : counter:user:123:2026-05-26 → INCR (자동 만료)
시간별   : counter:user:123:2026052614 → INCR
슬라이딩 : Sorted Set (timestamp score) 또는 Redis Cell 모듈
```

---

## 결합 패턴 — 흔히 같이 등장

```
비동기 카운터 + Event Sourcing : 모든 이벤트 보관 → 재집계 가능
비동기 카운터 + CQRS          : 쓰기/읽기 분리
비동기 카운터 + Saga          : 분산 트랜잭션 보정
비동기 카운터 + Outbox        : DB 와 MQ 동시 정합성
```

→ MSG TIL 의 Outbox 패턴과 직결.

---

## 안티패턴

```
❌ 동기 UPDATE counter SET val = val+1 WHERE id = X
   → hot row lock contention

❌ SELECT FOR UPDATE counter
   → 락 줄 서기, 처리량 폭락

❌ 매 이벤트마다 INSERT into events
   → 이벤트 폭주 시 디스크 IOPS 한계

❌ 메모리 카운터만, 영속 없음
   → 서버 죽으면 다 손실
```

---

## 한 줄 결론

```
"대규모 시스템 = 동기 처리 줄이고 비동기 큐+카운터 + eventual consistency"
```

---

## 관련

- [README.md](README.md)
- [playbook.md](playbook.md) - STEP 1 분석 요구사항 / STEP 7 확장
- [caching_layers.md](caching_layers.md)
- [url_shortener.md](url_shortener.md)
- TIL `backend/` Outbox 패턴
