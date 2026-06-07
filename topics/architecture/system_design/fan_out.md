# Fan-out

> 한 이벤트/요청이 여러 노드·구독자에게 퍼지는 패턴.
> 메시지·SNS·이벤트 시스템의 핵심.

---

## 어원

```
Fan-out = 부채(fan)처럼 펼쳐짐 (out)
Fan-in  = 부채가 한 점으로 모임 (in)

Fan-out:          Fan-in:
   A              A ─┐
   ↓                 │
 ┌─┼─┐           B ─┼→ X
 ↓ ↓ ↓              │
 X Y Z           C ─┘
```

---

## SNS 피드 — 가장 흔한 사례

### 문제
```
A 가 게시물 작성 → 팔로워 100만 명이 봐야
질문: 언제 분배? (게시 시 vs 조회 시)
```

### Fan-out on Write (Push 모델)
```
A 작성 → 100만 팔로워 피드에 미리 복사
조회 시 → 자기 피드만 읽기 (빠름)

비용: 작성 시 100만 번 쓰기
적합: 팔로워 적은 일반 사용자
```

### Fan-out on Read (Pull 모델)
```
A 작성 → 자기 게시함에만 저장 (1번)
조회 시 → 팔로우한 모든 사람 게시함 검색·집계 (느림)

비용: 조회 시 N명 검색
적합: 팔로워 많은 셀럽
```

### 비교
| | Push (write) | Pull (read) |
|---|---|---|
| 작성 비용 | 큼 (N 복사) | 작음 |
| 조회 비용 | 작음 | 큼 (N 검색) |
| 적합 | 일반 사용자 | 셀럽 |

→ **하이브리드**: 일반 Push, 셀럽 Pull.

---

## Fan-out on Write ≠ 일반 Fan-out (Pub/Sub)

```
일반 Fan-out (Pub/Sub):
  [Event] → Topic → Consumer A/B/C
  → 메시지 분기 (한 메시지 → 여러 구독자)
  → Kafka Consumer Group

Fan-out on Write (피드 전략):
  글 작성 → 100만 팔로워 피드 캐시에 데이터 복사
  → 데이터 복제 (Write 가 N번 발생)
```

→ **메시지 분기 ≠ 데이터 복제**. Kafka 는 둘 다의 도구.

| | 일반 Fan-out | Fan-out on Write |
|---|---|---|
| 펼쳐지는 것 | 메시지 | 데이터 복사본 |
| 위치 | Consumer | 팔로워 피드 캐시 |
| 비용 | 작음 | 큼 (N 복사) |

---

## Pub/Sub Fan-out

```
[Publisher] → [Topic] → [Sub1][Sub2][Sub3]

도구:
  Kafka      : Consumer Group 별 Fan-out
  RabbitMQ   : Fanout Exchange
  AWS SNS    : Topic → 여러 Subscriber
  Redis Pub/Sub
```

---

## 마이크로서비스 Fan-out

```
주문 생성 → OrderCreated 발행
  ├→ Inventory: 재고 차감
  ├→ Payment: 결제
  ├→ Notification: 알림
  ├→ Analytics: 통계
  └→ Shipping: 배송

→ Saga 의 Choreography 가 Fan-out 패턴
```

---

## 함정

```
1. 폭주 위험: 1 게시물 → 1000만 쓰기 → 백그라운드 + Rate Limit
2. 부분 실패: N개 중 일부 실패 → 재시도 (Idempotency 필수)
3. 순서 보장: Kafka 파티션 키 = aggregate_id
4. 비용: 1 작업 → N 작업 (셀럽 시 폭증)
```

---

## Fan-in — 반대 패턴

```
여러 입력 → 한 결과:
  - Map-Reduce (Reduce 단계)
  - 여러 마이크로서비스 → API Gateway 통합 응답
  - 여러 센서 → 집계
```

---

## 면접 — 뉴스피드 디자인

```
"트위터 피드 어떻게?"
→ Fan-out on Write (일반) + on Read (셀럽) 하이브리드
→ 피드 캐시: Redis ZSet (시간순)
→ 구독 정보: graph DB or RDB
```

---

## 한 줄 정리

```
"Fan-out = 한 이벤트가 여러 수신자에게.
 SNS 피드: Push (on Write) vs Pull (on Read) vs 하이브리드.
 Pub/Sub: Kafka Consumer Group.
 일반 Fan-out (메시지 분기) ≠ Fan-out on Write (데이터 복제)."
```

---

## 관련

- [README.md](README.md)
- [async_counter.md](async_counter.md) - 비동기 이벤트 처리
- [saga.md](saga.md) - Choreography = Fan-out
- [outbox_pattern.md](outbox_pattern.md) - 이벤트 발행 원자성
