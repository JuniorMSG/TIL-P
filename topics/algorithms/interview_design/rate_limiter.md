# Rate Limiter

> "1초에 N회만 허용" 같은 호출 빈도 제어 컴포넌트.

## 왜 필요한가

```
DDoS 방어
API 과금 (Free 100req/min, Pro 1000req/min)
시스템 보호 (downstream 보호)
공정성 (한 유저가 자원 독점 방지)
```

## 주요 알고리즘 4가지

### 1. Token Bucket (가장 흔함)
```
일정 속도로 토큰이 채워지는 버킷.
요청 1개 = 토큰 1개 소비.
토큰 없으면 거절.

장점: 버스트(순간 폭주) 허용 (버킷 가득 차있으면 가능)
단점: 토큰 충전 타이밍 관리
```

### 2. Leaky Bucket
```
요청을 큐에 넣고, 일정 속도로 처리.
큐 꽉 차면 거절.

장점: 출력 트래픽 평탄화
단점: 버스트 못 받음
```

### 3. Fixed Window Counter
```
1분 단위로 카운터 리셋.
1분에 100건 초과 → 거절.

장점: 간단
단점: 경계 문제 (1:59 ~ 2:01 사이 2배 통과 가능)
```

### 4. Sliding Window Log / Counter
```
타임스탬프 윈도우 유지.
정확하지만 메모리 더 씀.

장점: 경계 문제 해결
단점: 메모리, 계산 비용
```

## 분산 환경 — Redis 활용

```
INCR key
EXPIRE key 60

또는 Redis Lua 스크립트로 원자적 Token Bucket.
```

## 구현 (W27 작성 예정)

> 8주 커리큘럼 W27에 채울 예정.

## 실무

- API Gateway (Kong, AWS API Gateway, Nginx limit_req)
- 인증 서버 (로그인 시도 제한)
- 결제 API (멱등성과 함께)

## 참고

- *System Design Interview* (Alex Xu) Vol.1 — Chapter 4
- LeetCode 1396. Design Underground System (관련)
