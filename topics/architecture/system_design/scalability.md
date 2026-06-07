---
created: 2026-06-04
updated: 2026-06-04
version: 1
understanding: 88
---

# 확장성 (Scalability) — "트래픽 10배" 답안

> 면접 단골 "트래픽이 10배 늘면?"의 정답은 **솔루션이 아니라 분류**다.
> 바로 "Redis요/샤딩요" 하면 떨어지고, "어떤 트래픽인지에 따라..."로 시작하면 붙는다.

---

## 0. 측정 먼저 (추측 금지)

```
10배 늘어도 터지는 지점은 보통 하나 (거의 DB).
앱이 stateless면 앞단은 그냥 늘리면 됨.
→ 메트릭 봐서 병목 특정. "측정 없이 스케일 = 추측".
```

---

## 클라리파이 3종 — 솔루션 전에 되묻는다

```
① 피크냐 상시냐    → 대응 방식이 갈림 (탄력 vs 증설)
② Read냐 Write냐   → 도구가 갈림 (캐시/복제 vs 큐/샤딩)
③ SLA(지연 허용)?  → 동기 유지냐 비동기 전환 가능이냐
```

이 두 축(피크/상시 × read/write)으로 **상황을 4칸으로 쪼개면 답이 자동으로 나옴.**

---

## 축1: 피크냐 상시냐

```
순간 피크 → 흡수/탄력 (처리량 증대 아님, 피크 펴기)
   - Kafka 버퍼로 평준화 (load leveling)
   - Auto-scaling (피크만 늘리고 내림)

상시(새 기준선) → 진짜 증설
   - 평균 처리율 천장을 올려야 함
   - replica/shard 상시 운영
```

## 축2: Read냐 Write냐

```
Read 폭주 → 읽기는 복제가 쉬움 (상태 안 바뀜)
   1. 캐시 (Redis/CDN)  ← read-heavy면 1순위, 제일 쌈
   2. Read replica       ← 캐시 miss 받음
   3. 비정규화           ← 조인 줄여 쿼리 단가↓

Write 폭주 → 쓰기는 어려움 (상태 변경 = 충돌)
   1. Kafka 큐 평준화 + 비동기
   2. 배치 (모아서 한 번에)
   3. 샤딩/파티셔닝       ← 최후, 제일 비쌈
```

---

## Scale-up vs Scale-out

```
Scale-up (수직)  = 한 대를 더 강하게 (CPU/RAM/IOPS/네트워크)
Scale-out (수평) = 더 많은 여러 대
```

| | Scale-up | Scale-out |
|---|---|---|
| 방식 | 한 대 스펙업 | 대수 늘림 |
| 장점 | 간단, 코드 변경 0 | 천장 거의 없음 |
| 단점 | 천장 + SPOF + 다운타임 | 복잡 (stateful이면 샤딩 지옥) |
| 대상 | **DB(stateful) 우선** | 앱(stateless) 거저 |

**Scale-up 천장 4개:** ① 물리 한계 ② 비용 비선형(2배 성능 4배 값) ③ SPOF ④ 업그레이드 다운타임.

**DB scale-up은 RAM이 1순위:** buffer pool이 RAM에 상주 → RAM 크면 디스크 안 가고 메모리 히트 → 폭발적으로 빨라짐. (= 메모리 계층 얘기 그대로: 비싼 디스크 대신 싼 RAM 히트율 ↑)

---

## DB Scale-out — replica vs sharding

같은 수평확장인데 **푸는 문제가 정반대** (read/write 축 그대로).

```
Read replica = READ 스케일아웃
   데이터 전체 복제(full copy × N), 읽기 분산
   쓰기? primary 1대 그대로 → write 천장 안 늘어남
   메커니즘 = 복제 (똑같은 사본 여러 개)
   대가 = 일관성 포기 (복제 지연 lag → eventual, read-after-write 깨짐)

Sharding = WRITE 스케일아웃
   데이터 분할(각자 1/N), 각 샤드가 자기 몫 쓰기 처리
   읽기·저장용량도 분산
   메커니즘 = 분할 (서로 다른 조각 나눠 가짐)
   대가 = 단순함 포기 (샤드 키 라우팅, 리밸런싱, 크로스샤드 조인·트랜잭션 지옥)
```

**DB 확장 사다리:**
```
1. Scale-up      한 대 스펙업(RAM 먼저). 응급. 천장 있음.
2. Read replica  read 스케일아웃. write 천장 그대로.
3. Sharding      write 스케일아웃. 제일 복잡. 최후.
```
→ 위로(scale-up) → 읽기 옆으로(replica) → 쓰기 옆으로(shard).
→ **쓰기 분산이 마지막인 이유 = 상태를 쪼개는 게 제일 어려워서.**

---

## 앞단 흡수 (Redis / Kafka) = 충격흡수기

```
Redis 앞단 → READ 폭주 흡수 (캐시 hit으로 DB 도달량 ↓). 동기 읽기 경로.
Kafka 앞단 → WRITE 폭주 흡수 (큐 버퍼링, consumer가 제 속도로). 비동기 쓰기 경로.
```

**핵심 별표 — 버퍼는 "순간 피크"를 흡수하지 "평균 처리량"을 못 올림 (load leveling):**
```
producer 평균 ≤ consumer 평균  → OK (피크만 버퍼가 먹고 평탄화)
producer 평균 > consumer 평균  → consumer lag 무한 증가 → 디스크 참 / 유실
```
- 댐 비유: 소나기(피크)는 가두지만, 유입>방류가 **지속**되면 결국 넘침.
- "비동기면 무한대로 던짐"은 **burst 한정**. 비동기의 본질 = **"받았다(ack)"와 "처리했다"를 분리** → 응답성은 무한처럼, 처리량은 유한.

**앞단 효용 3개:** ① 평준화(피크를 시간축으로 폄) ② 디커플링(producer/consumer 독립) ③ 분배(파티션·consumer group 병렬).

---

## 한 줄 결론

```
"10배?"의 정답 = 솔루션이 아니라 분류.
피크/상시 × read/write 4칸으로 쪼개면 답이 자동.
원칙: ① 측정 먼저(병목=대개 DB) ② 피크=탄력/상시=증설 ③ read=복제 쉬움/write=샤딩 어려움.
stateless는 거저 늘리고, stateful(상태)이 진짜 난제.
```

---

## 이해도 기록

| 날짜 | 이해도 | 판단 근거 |
|------|--------|----------|
| 2026-06-04 | 88% | "10배" 질문에 피크/상시·read/write 되묻기를 스스로 제시. scale-up=DB+RAM, replica=read복제/sharding=write분할을 정확히 구분. 앞단 흡수가 처리량 증대 아닌 평준화임(load leveling)을 직접 도출 |

---

## 관련

- [README.md](README.md)
- [capacity_estimation.md](capacity_estimation.md) - QPS 환산, 숫자 감각
- [caching_layers.md](caching_layers.md) - Read 흡수(캐시 계층)
- [sharding.md](sharding.md) - Write 스케일아웃 상세
- [load_balancer.md](load_balancer.md) - 앱 stateless 수평확장
- [replication.md](replication.md) - replica 복제 지연
