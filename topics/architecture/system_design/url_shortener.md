# URL Shortener (bit.ly) 시스템 디자인

> 면접 8주 커리큘럼 W22 — 플레이북 첫 적용 케이스.

[playbook.md](playbook.md) 의 7 STEP 을 그대로 따라간다.

---

## STEP 1 — 요구사항 정리

### 기능
- 긴 URL → 짧은 URL 변환
- 짧은 URL 클릭 → 원본 리다이렉트
- 커스텀 alias 옵션
- 클릭 분석 (총 카운트 + 일별 집계)

### 비기능 (가정)
- DAU: 1000만
- 읽기:쓰기 = 100:1
- 응답시간: 100ms 이하
- 가용성: 99.99%
- 보관: 5년

### 분석 요구사항
- 카운터 + 일별 집계
- 실시간성: 1시간 지연 OK
- 정확도: 99% 이상 (1% 샘플 손실 OK)

→ **이 조건 덕에 인프라 비용 1/100**. STEP 1 의 힘.

---

## STEP 2 — 용량 추정

| 항목 | 값 | 계산 |
|---|---|---|
| 신규 평균 QPS | 100 | 10⁷ / 10⁵ |
| 신규 피크 QPS | ~300 | × 3 |
| 클릭 평균 QPS | 10,000 | 100 × 100 |
| 클릭 피크 QPS | ~30,000 | × 3 |
| 5년 저장 | 10 TB | 10⁷ × 500B × 1825일 |
| 5년 URL 수 | 200억 | 10⁷ × 1825 |
| 단축 코드 길이 | 7자리 Base62 | 62⁷ = 3.5조 (175배 여유) |

→ **10TB·30k QPS** 가 모든 설계 기준.

---

## STEP 3 — API

### POST /shorten
```json
Request:
{
  "longUrl":     "https://example.com/very/long/path",
  "userId":      "u-12345",
  "customAlias": "my-event",       // optional
  "expireAt":    "2031-05-26"      // optional
}

Response (201):
{
  "shortUrl":   "https://bit.ly/abc123X",
  "shortCode":  "abc123X",
  "createdAt":  "2026-05-26T10:00:00Z",
  "expireAt":   "2031-05-26T00:00:00Z"
}
```

### GET /{shortCode}
```
Response:
  Status: 302 Found
  Header: Location: https://example.com/...

301 vs 302:
  301 (Permanent) : 브라우저 캐싱 → 서버 부담 ↓ / 통계 추적 ↓
  302 (Found)     : 매번 서버 거침 → 통계 추적 가능
  → URL 단축기는 302 표준 (분석 필요)
```

### GET /stats/{shortCode}
```json
Response (200):
{
  "shortCode":   "abc123X",
  "longUrl":     "https://example.com/...",
  "totalClicks": 12345,
  "topCountries": [...],
  "clicksByDay": [...]
}
```

---

## STEP 4 — 데이터 모델

### urls 테이블 (OLTP)
```sql
CREATE TABLE urls (
  id          BIGINT       AUTO_INCREMENT PRIMARY KEY,
  short_code  VARCHAR(7)   NOT NULL UNIQUE,    -- 클릭 조회 핵심 (자동 인덱스)
  long_url    VARCHAR(2048) NOT NULL,
  user_id     BIGINT       NOT NULL,
  url_hash    CHAR(32)     NOT NULL,           -- md5(long_url) — 중복 검사용
  created_at  DATETIME     NOT NULL DEFAULT CURRENT_TIMESTAMP,
  expired_at  DATETIME     NULL,

  INDEX idx_user_id (user_id),                 -- 유저별 목록
  INDEX idx_url_hash (url_hash),               -- 중복 검사
  INDEX idx_expired_at (expired_at)            -- 배치 만료
);
```

### clicks 테이블 (OLAP — 분석용, 별도 DB 권장)
```sql
CREATE TABLE clicks (
  id          BIGINT     AUTO_INCREMENT PRIMARY KEY,
  short_code  VARCHAR(7) NOT NULL,
  user_id     BIGINT     NULL,
  clicked_at  DATETIME   NOT NULL,
  ip          VARCHAR(45),
  country     CHAR(2),
  user_agent  VARCHAR(512),

  INDEX idx_short_code_clicked (short_code, clicked_at)
);
```

→ 30k QPS INSERT 는 단일 RDB 불가 → **Kafka 경유 배치 또는 ClickHouse**.

---

## STEP 5 — 핵심 알고리즘

### Snowflake + Base62 (정답)

```
64bit ID:
  41bit timestamp (ms)
  10bit machine id  (1024대)
  12bit sequence    (1ms 내 4096개)

→ 1ms 에 420만개 생성, 충돌 0
→ Base62 인코딩 → 7자리 단축코드
```

### 비교 — 왜 다른 방식 안 쓰나

| 방식 | 충돌 | 분산 | 멱등 | 평가 |
|---|---|---|---|---|
| 랜덤 + DB 검사 | 재시도 | 어려움 | X | ⭐⭐ |
| Auto-increment + Base62 | 0 | 단일 DB | X | ⭐⭐⭐ |
| 해시 (md5 일부) | 재시도 필요 | OK | ✅ | ⭐⭐ |
| **Snowflake + Base62** | **0** | **✅** | **X** | **⭐⭐⭐⭐⭐** |

---

## STEP 6 — 아키텍처

```
[Client]
   ↓
[CDN] ← 인기 URL 캐싱 (옵션) + access log 수집
   ↓
[Load Balancer] (L7)
   ↓
[Web Server Cluster] ← Stateless, Snowflake ID Gen
   ↓ ↓ ↓
[Redis]  [urls DB]  [Kafka]
                       ↓
                  [Consumer (5분 배치)]
                       ↓
                  [ClickHouse / clicks DB]
```

### 핵심 경로

**쓰기 (100 QPS)**
```
Client → LB → Web → Snowflake → Base62 → DB INSERT → Redis SET → 응답
```

**읽기 (30k QPS 피크)**
```
Client → CDN (30% hit, 302 즉시)
       → LB → Web → Redis (65% hit) → 302
                  → Redis miss → DB → Redis SET → 302
       비동기: Kafka publish → Consumer → ClickHouse
```

### 부하 분포

```
피크 30k QPS:
  CDN     30% (9k)   — origin 안 옴
  Redis   45% (13k)
  DB      25% (7k)   ← 단일 RDB 한계 부근
```

---

## STEP 7 — 확장 시나리오

### A. DAU 100배 (10억)
```
Web    : Stateless 수평 확장, Auto Scaling
Redis  : Redis Cluster (Consistent Hash)
DB     : 샤딩 (short_code 기준 16~64샤드)
Kafka  : 파티션 100개, 브로커 30대
CDN    : 자동 글로벌
ID 공간: 7자리 → 8자리 (62⁸ = 214조)
```

### B. DB 100TB
```
샤딩 + 시간 파티션 + Cold data 분리 (5년 이상 Archive)
```

### C. Hot URL 바이럴 (1초 1억 클릭)
```
1. CDN 무한 캐싱 (TTL 길게, hit ratio 99%+)
2. CDN access log → S3 → 배치 집계 (실시간 X)
3. Redis Hot Key 다중 복제 (key_1, key_2, ...)
4. Rate Limit (악성 봇 차단용)
```

→ **CDN 캐싱 + access log 배치** = 통계 손실 없는 최강 조합.

---

## 트레이드오프 정리

```
CDN 캐싱 vs 실시간 통계
  CDN ↑ : origin 부담 ↓, 통계 5분~1시간 지연
  CDN ↓ : 실시간 통계 OK, origin 부담 ↑
  → 요구사항 "1시간 OK" 였으니 CDN 적극 활용

301 vs 302
  301 : 캐싱, 통계 X
  302 : 매번 서버, 통계 O
  → 분석 필요 → 302

Snowflake vs 해시
  Snowflake : 충돌 0, 분산, 멱등 X
  해시      : 멱등, 충돌 처리 필요, 멀티유저 모호
  → Snowflake (멱등성보다 충돌 0 우선)
```

---

## 적용된 일반 패턴

| 패턴 | 어디서 |
|---|---|
| 캐시 계층 | CDN + Redis (DB 부담 75% 감소) |
| 비동기 카운터 | Kafka 클릭 이벤트 + 5분 배치 |
| 분산 ID 생성 | Snowflake (단일 DB 카운터 회피) |
| OLTP/OLAP 분리 | urls (RDB) + clicks (ClickHouse) |
| Stateless 확장 | Web Server 수평 확장 |
| 샤딩 | 100배 트래픽 시 short_code 기반 |

---

## 회고

```
이번 케이스가 잘 가르쳐준 것:
  - STEP 1 의 분석 정확도 요구사항이 STEP 5·7 의 인프라 1/100 절감
  - "비동기 카운터" 가 모든 대규모 시스템 표준임
  - CDN 캐싱과 통계 손실의 트레이드오프
  - Snowflake 가 왜 해시·랜덤보다 표준인지
```

---

## 관련

- [README.md](README.md)
- [playbook.md](playbook.md) - 이 케이스의 베이스 플레이북
- [capacity_estimation.md](capacity_estimation.md)
- [caching_layers.md](caching_layers.md)
- [async_counter.md](async_counter.md)
- [../../algorithms/interview_design/lru_cache.md](../../algorithms/interview_design/lru_cache.md) - Redis 캐시 정책
- 면접 8주 커리큘럼: `msg-ai-context/plans/interview/면접_8주_커리큘럼.md` (W22)
