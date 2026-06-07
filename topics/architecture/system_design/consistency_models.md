# 일관성 모델 (Consistency Models)

> CAP 의 C 를 더 정밀히. "일관성 보장" 이 정확히 뭔지 7가지 강도.
> 면접 핵심: **Strong / Eventual** 2개 + Causal / Read-Your-Writes 2개 = 4개.

---

## 강도 순서 (강→약)

```
[강함] ─────────────────────────────────────────────────→ [약함]

①              ②          ③         ④                ⑤              ⑥              ⑦
Linearizability → Sequential → Causal → Read-Your-Writes → Monotonic Read → Monotonic Write → Eventual
(= Strong)
```

---

## 7가지 한 줄씩

| # | 이름 | 의미 | 중요도 |
|---|---|---|---|
| 1 | **Linearizability (Strong)** | 글로벌 시간 순서. 분산인데 단일 노드처럼. | ⭐⭐⭐⭐⭐ |
| 2 | Sequential | 모든 노드 같은 순서 (실시간 무관). | ⭐ |
| 3 | **Causal** | 인과관계 있는 연산만 순서 보장. | ⭐⭐⭐ |
| 4 | **Read-Your-Writes** | 자기 쓴 건 자기 즉시 봄. | ⭐⭐⭐ |
| 5 | Monotonic Read | 한 번 본 데이터 시간 역행 X. | ⭐ |
| 6 | Monotonic Write | 같은 클라이언트 쓰기 순서 보장. | ⭐ |
| 7 | **Eventual** | 결국 일치. 중간 무한대 다름 가능. | ⭐⭐⭐⭐⭐ |

---

## 외울 4개 (실무 99%)

### 1. Strong (Linearizability)
```
"항상 최신·정확"
- 글로벌 시간 순서 보장
- 분산인데 단일 노드처럼 동작
- 비싸고 느림
- 사용처: 결제, 재고, 인증, 분산 락
```

### 2. Eventual
```
"결국 일치"
- 잠시 다른 값 가능, 시간 지나면 통일 (보통 ms~수 초)
- 빠르고 쌈
- 사용처: 좋아요·조회수, 검색 인덱스, 통계, DNS
```

### 3. Causal
```
"인과관계 있는 것만 순서 보장"
- 모두에게 인과 순서 동일
- 무관한 연산은 순서 자유
- 사용처: 원글-답글, 메시지-응답

구현 (이름만 외우면 충분):
  Vector Clock - 각 노드의 카운터 배열로
                "A 가 B 보다 먼저" 인과 추적
  Lamport Timestamp - 글로벌 논리 시간
  
  → DynamoDB, Riak 가 Vector Clock 사용
  → 알고리즘 디테일은 안 외워도 됨
```

### 4. Read-Your-Writes
```
"내가 쓴 건 내가 즉시 봄"
- 본인 화면에만 보장 (다른 사용자는 늦어도 OK)
- 거의 모든 SNS 가 이거
- 사용처: 프로필 수정, 방금 올린 글
- 구현: Sticky Session, 타임스탬프 헤더
```

---

## Causal vs Read-Your-Writes — 헷갈리기 쉬움

```
Causal           : 모두에게 인과 순서 유지
                  → 모든 사용자 화면에서 A 가 B 보다 먼저

Read-Your-Writes : 자기 자신에게만 보장
                  → 내 화면엔 즉시, 남 화면은 늦어도 OK
```

```
Causal 예:
  댓글 "오늘 비 와" (A) → 답글 "어 진짜?" (B)
  모든 사용자: A 먼저 B 나중

Read-Your-Writes 예:
  내가 프로필 사진 변경
  내 화면: 즉시 새 사진
  친구 화면: 1~5초 후 갱신 (OK)
```

→ **누구한테 보장하나** 가 결정적 차이.

---

## PACELC ↔ 일관성 모델 매핑

```
PC/EC ↔ Strong (Linearizability)        : Spanner, MySQL, ZK
PC/EC ↔ Causal                          : (앱 레벨 구현)
PA + sticky ↔ Read-Your-Writes          : 거의 모든 SNS
PA/EL ↔ Eventual                        : Cassandra, DynamoDB, Redis, DNS
```

→ **시스템 분류와 보장 강도는 거의 1:1 매핑**.

---

## 강도 vs 비용

| 일관성 | 구현 비용 | latency | 처리량 |
|---|---|---|---|
| Linearizability | 매우 비쌈 (합의) | 매우 큼 | 낮음 |
| Sequential | 비쌈 | 큼 | 중간 |
| Causal | 중간 (Vector Clock) | 중간 | 중간 |
| Read-Your-Writes | 저렴 (sticky session) | 작음 | 높음 |
| Monotonic | 저렴 | 작음 | 높음 |
| Eventual | 최저 (비동기) | 최소 | 최고 |

→ **요구사항 정확히 알면 비용 1/100 차이**.

---

## 데이터별 일관성 매칭 — 실무

```
결제·재고·인증·분산 락   → Strong (Linearizability)
원글·답글, 채팅          → Causal
프로필·내 글·내 카트     → Read-Your-Writes
좋아요·조회수·검색·통계  → Eventual
시계열 로그             → Monotonic Write
```

---

## 면접 답 — 데이터별 선택

```
Q: "이 데이터에 어떤 일관성?"

기본 답:
  "강한 일관성 (Strong) — 정확도 절대"
  또는
  "결과적 일관성 (Eventual) — 응답성 절대"

세부 답 (자랑 시):
  "프로필 수정엔 Read-Your-Writes — 본인엔 즉시 반영"
  "댓글·답글엔 Causal — 인과 순서 보장"
```

---

## 헷갈리기 쉬운 함정

### 함정 1: Linearizability ≠ Serializability
```
Linearizability : 단일 객체 + 글로벌 시간 (분산 시스템)
Serializability : 다중 객체 + 트랜잭션 순서 (DB ACID 의 I)

이름 비슷, 의미 다름. 면접 단골 함정.
```

### 함정 2: ACID C ≠ CAP C ≠ 일관성 모델
```
ACID C    : 트랜잭션 후 제약조건 유지 (정합성)
CAP C     : 분산 노드 간 동기화 (일관성)
일관성 모델: CAP C 를 7가지 강도로 정밀화
```

### 함정 3: Eventual = 영원히 다름?
```
오해. Eventual = "결국 일치"
→ 보통 ms~수 초 안에 일치
→ "잠시 다를 수 있음" 정도
```

---

## 면접 단골 5개

### Q1. Strong vs Eventual 어떻게 선택?
```
판단 기준:
  1. 사용자가 부정확 값 보면 비즈니스 손실?
     YES → Strong
     NO  → Eventual

  2. 응답 latency 절대?
     YES → Eventual
     NO  → Strong 검토
```

### Q2. Read-Your-Writes 어떻게 구현?
```
방법 1: Sticky Session (같은 사용자 = 같은 노드)
방법 2: 마지막 쓰기 timestamp 헤더로 전달
        → read 시 그 시점 이후 데이터만
방법 3: 자기 쓴 데이터는 캐시에서 우선
```

### Q3. Causal Consistency 구현?
```
1. Vector Clock — 각 노드 카운터로 인과 추적
2. Lamport Timestamp — 글로벌 논리 시간

DynamoDB, Riak 가 Vector Clock 사용.
(면접에서 이름만 던지면 충분)
```

### Q4. 우리 시스템에 어떤 일관성?
```
도메인별로 다르게:
  결제 → Linearizability (Spanner / MySQL 동기 복제)
  주문 → Strong (MySQL)
  카탈로그 → Eventual (Redis)
  검색 → Eventual (ES)
  좋아요 → Eventual (Cassandra)
  댓글·답글 → Causal
  프로필 수정 → Read-Your-Writes
```

### Q5. Strong 만 쓰면 안 되나?
```
모든 데이터 Strong → 인프라 비용 폭증 + latency 폭증
→ 데이터별 분리 필수
→ "결제는 Strong, 좋아요는 Eventual" 분리
```

---

## 압축 멘탈 모델

```
양 끝:   Strong ←→ Eventual
중간:    Causal (인과) / Read-Your-Writes (자기)
나머지:  "사이 어딘가, 학술적 분류"
```

---

## 한 줄 정리

```
"일관성은 강도가 7가지. 실무는 Strong / Eventual + Causal / RYW.
 데이터별로 필요 강도 다름, 강할수록 비싸니까 정확히 선택."
```

---

## 관련

- [README.md](README.md)
- [cap_pacelc.md](cap_pacelc.md) - CAP·PACELC 와 매핑
- [playbook.md](playbook.md) - STEP 1 의 일관성 결정
- 후속: Replication (강한 일관성 구현)
- 후속: Vector Clock / Lamport Timestamp (Causal 구현 디테일)
