# System Design 면접 플레이북

> 어떤 시스템을 받아도 따라가는 순서. 외워두고 매번 사용.

---

## 전체 흐름 (1시간 코스)

```
STEP 1. 요구사항 정리       — 10분
STEP 2. 용량 추정           — 5분
STEP 3. API 설계            — 5분
STEP 4. 데이터 모델          — 10분
STEP 5. 핵심 알고리즘        — 5분
STEP 6. 아키텍처 다이어그램  — 10분
STEP 7. 병목·확장 시나리오   — 15분
```

→ 시간 분배 익숙해질 때까지 매번 의식.

---

## STEP 1 — 요구사항 정리 (질문 능력 평가)

**가장 중요한 단계**. 면접관은 "이 후보가 무작정 답부터 던지나, 질문하나" 본다.

### 기능 요구사항 (Functional)

```
□ 핵심 기능 무엇? (최소 기능 2~3개)
□ 사용자 누구? (B2C / B2B / 내부)
□ 옵션 기능 (커스텀, 분석, 알림 등) 필요?
□ 만료·삭제 정책 있나?
```

### 비기능 요구사항 (Non-Functional)

```
□ 규모: DAU / MAU / 동시 접속자
□ 읽기:쓰기 비율
□ 응답 시간 목표 (ms 단위)
□ 가용성 목표 (99.9% / 99.99% / 99.999%)
□ 일관성 vs 가용성 (CAP) — 어느 쪽 우선?
□ 데이터 정확도 (100% / 샘플링 OK / eventual)
□ 보관 기간 (영구 / 30일 / 1년 / 5년)
□ 지역 (한국만 / 글로벌)
```

### 분석/통계 요구사항 (놓치기 쉬움)

```
□ 어떤 통계 필요? (카운터 / 상세 이벤트)
□ 실시간성 (실시간 / 분 / 시간 / 일 지연 OK)
□ 정확도 (100% / 1% 샘플)
□ 보관 기간 분석 데이터
```

→ **요구사항 명확화 → 부하 100배 줄이는 설계 정당화**.

### 가장 강력한 질문 한 마디

```
"모든 이벤트를 기록해야 합니까? 통계 정확도 어디까지?"
```

→ 이 질문 하나로 인프라 1/100 절감 가능.

---

## STEP 2 — 용량 추정

빠르게 숫자만 뽑기. 디테일 X.

```
1. 일일 요청 수
2. 평균 QPS = 일일 / 86400 (= 10⁵)
3. 피크 QPS = 평균 × 3
4. 일일 저장 = QPS × 86400 × 1건 크기
5. N년 누적 저장
6. ID/키 공간 크기
```

→ [capacity_estimation.md](capacity_estimation.md) 참고.

### 표로 정리

| 항목 | 값 |
|---|---|
| 신규 QPS (평균/피크) | … / … |
| 조회 QPS (평균/피크) | … / … |
| N년 저장 용량 | … TB |
| ID 공간 | … (Base62 N자리) |

→ 면접관에게 그대로 보여주고 다음 단계.

---

## STEP 3 — API 설계

핵심 엔드포인트 2~5개. 1줄씩.

```
□ HTTP 메서드 (GET/POST/PUT/DELETE)
□ Path
□ Request body / Query param
□ Response (JSON 형태)
□ Status code (200/201/302/404 등)
```

### 체크 포인트

```
□ 멱등성 보장?
□ 인증 필요?
□ Rate limit 어디 걸기?
□ Pagination (cursor / offset)?
□ 버전 관리 (/v1/...)?
```

---

## STEP 4 — 데이터 모델

### 컬럼 설계

```
□ PK 무엇? (BIGINT auto / UUID / Snowflake)
□ 인덱스 어디? (조회 패턴 기반)
□ 복합 인덱스 vs 단일 인덱스
□ UNIQUE 제약?
□ FK 사용 여부 (성능 고려)
□ Soft delete vs Hard delete
□ created_at / updated_at 표준화
```

### 정규화 vs 비정규화

```
정규화   : 일관성 ↑ JOIN 많음
비정규화 : 읽기 빠름, 일관성 신경 써야
```

→ 읽기 무거운 시스템(SNS 피드 등) 은 비정규화.

### 스토리지 선택

```
RDB           : 트랜잭션, 정형, 관계 → 일반 OLTP
NoSQL KV      : 빠른 KV 조회 → 캐시·세션
NoSQL Doc     : 스키마 유연 → CMS
Wide Column   : 시계열·로그 → 분석
Graph         : 관계 탐색 → 친구/팔로워
Search Engine : 텍스트 검색 → ElasticSearch
Blob Storage  : 큰 파일 → S3
```

---

## STEP 5 — 핵심 알고리즘

시스템마다 1~2개 특수 알고리즘이 핵심.

```
URL 단축      : Snowflake + Base62
자동완성      : Trie + 인기도 weight
캐시          : LRU/LFU
Top-K         : MinHeap
Rate Limit    : Token Bucket / Sliding Window
분산 ID       : Snowflake / KSUID / UUID v7
Consistent Hash: 노드 추가 시 1/N 키만 재분배
Bloom Filter  : DB 접근 전 필터
```

→ [../algorithms/interview_design/](../../algorithms/interview_design/) 참고.

---

## STEP 6 — 아키텍처 다이어그램

박스 그리기. 흐름 화살표.

### 기본 컴포넌트 라이브러리

```
[Client]
   ↓
[CDN]              ← 지역 엣지 캐시
   ↓
[Load Balancer]    ← L4/L7 분산
   ↓
[API Gateway]      ← 인증·rate limit (마이크로서비스만)
   ↓
[Web/App Server]   ← Stateless, 수평 확장
   ↓ ↓ ↓
[Cache] [DB] [Message Queue]
                       ↓
                  [Worker/Consumer]
                       ↓
                  [Analytics DB]
```

### 캐시 계층 우선순위

```
1. 브라우저 캐시
2. CDN (Edge)
3. App 인메모리 (Caffeine)
4. Redis (분산)
5. DB
```

→ [caching_layers.md](caching_layers.md) 참고.

### 동기 vs 비동기

```
사용자 응답에 영향 있음 → 동기 (응답 path 안)
응답에 영향 없음        → 비동기 (MQ + Consumer)
```

→ 분석·로그·알림·이메일은 거의 항상 비동기.

---

## STEP 7 — 병목·확장 시나리오

면접관이 던질 시나리오 5가지 (미리 답안 준비).

```
① 트래픽 100배   → 모든 컴포넌트 수평 확장 + 샤딩
② 데이터 100TB+  → 샤딩 + Cold data 분리
③ Hot key 폭주   → CDN 무한 캐싱 + Redis 다중 복제
④ DB 장애       → Read Replica + Failover + 백업
⑤ 글로벌 지연    → 멀티 리전 + CDN + Geo-DNS
```

### 수평 확장 가능 여부

| 컴포넌트 | 확장 방법 |
|---|---|
| Web Server | Stateless → 수평 확장 자유 |
| RDB | 샤딩 (어려움) + Read Replica |
| Redis | Redis Cluster (Consistent Hash) |
| Kafka | 파티션 + 브로커 추가 |
| CDN | 자동 글로벌 |

→ **Stateless 는 쉬움, Stateful 은 샤딩 필요**.

---

## 트레이드오프 단골 질문

```
CAP        : Consistency / Availability / Partition tolerance
            → P 는 항상 필요. C vs A 중 하나 양보.

일관성     : Strong / Eventual / Causal
            → 결제는 Strong, SNS 좋아요는 Eventual

캐시 전략  : Cache-aside / Read-through / Write-through / Write-back

확장      : 수직(서버 사양↑) vs 수평(대수↑)

SQL vs NoSQL : 트랜잭션 vs 스케일

동기 vs 비동기 : 응답 즉시성 vs 처리량
```

→ 면접관이 "왜 A 안 쓰고 B?" 물으면 트레이드오프 명시.

---

## 마무리 체크

```
□ 단일 장애점(SPOF) 없나?
□ 모니터링·알람 어디서?
□ 보안 (인증, 권한, 암호화)?
□ 백업·복구 전략?
□ 비용 추정 한 마디?
□ MVP → 확장 단계 로드맵?
```

---

## 면접관이 좋아하는 한 마디

```
"It depends. 요구사항에 따라 다릅니다.
 만약 X 라면 A, Y 라면 B 입니다."
```

→ 단정적 답 피하고 조건 명시. **시니어 시그널**.

---

## 자기 점검 (매번 사용 후)

```
□ STEP 1 에서 비기능·통계 요구사항 다 물었나?
□ STEP 2 의 숫자가 STEP 7 의 확장 논리와 연결됐나?
□ STEP 6 다이어그램에 캐시·MQ·비동기 표시했나?
□ STEP 7 에서 트레이드오프 명시했나?
```

---

## 참고

- [README.md](README.md) - 시스템 디자인 인덱스
- [capacity_estimation.md](capacity_estimation.md) - 용량 추정 디테일
- [url_shortener.md](url_shortener.md) - 실전 케이스 (이 플레이북 적용)
- *System Design Interview* (Alex Xu)
