# Snowflake — 분산 ID 생성

> Twitter 가 2010년 공개한 64bit 분산 유니크 ID 알고리즘.
> URL Shortener W22 에서 사용.

---

## 왜 필요한가

```
Auto-increment 한계:
  - 단일 DB 카운터 = 병목
  - 샤딩 환경 충돌
  - 분산 환경 X

UUID v4:
  - 128bit (큼)
  - 무작위 → B+Tree 페이지 분할 폭주 (인덱스 비효율)

요구사항:
  ✅ 64bit (작음, 인덱스 효율)
  ✅ 분산 환경에서 충돌 0
  ✅ 시간 순 정렬
  ✅ 매우 빠름 (초당 수억 개)
```

→ Snowflake 가 4가지 동시 만족.

---

## 구조 (64bit)

```
┌─┬─────────────────────────────────┬──────────────┬────────────────┐
│0│ Timestamp (41 bit)              │ Machine (10) │ Sequence (12)  │
└─┴─────────────────────────────────┴──────────────┴────────────────┘
 1                  41                      10              12 = 64bit

1  bit : 부호 (양수만 사용)
41 bit : 타임스탬프 (ms 단위, 커스텀 epoch)
10 bit : 머신 ID (1024 대 서버)
12 bit : 시퀀스 (같은 ms 내 4096개)
```

---

## 각 비트 의미

### 41 bit 타임스탬프
```
2^41 ms ≈ 70년 표현 가능
커스텀 epoch (예: 2010-01-01) 기준
→ epoch 2010 이면 2080년까지

Unix epoch 그대로 쓰면 짧음 → 커스텀 필요
```

### 10 bit 머신 ID
```
2^10 = 1024 대 서버

내부 분할 가능:
  5 bit Datacenter + 5 bit Machine
또는:
  10 bit Worker ID 단순
```

### 12 bit 시퀀스
```
2^12 = 4096 ID / ms
= 약 4백만/초/머신
× 1024 머신 = 약 40억/초 전체

→ 사실상 무한 처리량
```

---

## 합쳐서 — 처리량 추정

```
1대 머신:
  4,096 ID / ms
  = 4,096,000 ID / 초 (약 4백만)
  = 240억 / 시간

1024 머신 총:
  4M × 1024 ≈ 40억 ID / 초

70년 누적:
  40억/초 × 70년 ≈ 10^19 (천경)
```

→ **인류 모든 데이터에 ID 줘도 남음**.

---

## 생성 로직

```java
public synchronized long nextId() {
    long now = System.currentTimeMillis();

    if (now < lastTimestamp) {
        throw new RuntimeException("Clock moved backwards");
    }

    if (now == lastTimestamp) {
        sequence = (sequence + 1) & 4095;  // 12bit mask
        if (sequence == 0) {
            now = waitNextMs(lastTimestamp);  // 다음 ms 까지 대기
        }
    } else {
        sequence = 0;  // 새 ms → 리셋
    }

    lastTimestamp = now;

    return ((now - epoch) << 22)        // 41bit timestamp
         | (machineId << 12)            // 10bit machine
         | sequence;                    // 12bit sequence
}
```

→ synchronized 로 같은 머신 충돌 방지.
→ 다른 머신은 machineId 로 자동 구분.

---

## 시계 역행 문제

```
NTP 동기화로 시계 보정 → 시간 잠시 뒤로 갈 수 있음
→ 같은 timestamp 에서 sequence 재시작 → 충돌 위험!

해결:
  1. 에러 던지기 (Twitter 원본)
  2. 시계 따라잡을 때까지 대기
  3. Logical clock 별도 관리

→ NTP 잘 관리 + leap second 대응 필수
```

---

## 시간 순 정렬

```
ID 가 큼 = 더 늦은 시간 (timestamp 가 상위 비트)

장점:
  - ID 만으로 "언제 생성됐는지" 추정
  - B+Tree 인덱스에 append 패턴 → 페이지 분할 적음
  - Range 쿼리 가능 ("최근 1시간 데이터")
```

→ UUID v4 의 무작위성 단점 해결.

---

## 변형 알고리즘

### Sonyflake (Sony) — 시간 늘림
```
39 timestamp (10ms 단위) → 174년
8  sequence              → 25600/초 (처리량 줄임)
16 machine               → 65536 서버
```

### Discord Snowflake
```
42 timestamp / 5 worker / 5 process / 12 sequence
```

### Instagram — 샤드 정보 포함
```
41 timestamp / 13 shard / 10 sequence
→ ID 만으로 샤드 위치 추정
```

### UUID v7 (2024 표준)
```
128bit, 시간 순 정렬
→ Snowflake 의 UUID 버전
→ 점점 표준화
```

→ 요즘은 UUID v7 도 인기. 64bit 필수 아니면 v7 호환성 좋음.

---

## Base62 인코딩 (URL 단축기)

```java
String BASE = "0123456789ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";

String encode(long id) {
    StringBuilder sb = new StringBuilder();
    while (id > 0) {
        sb.append(BASE.charAt((int)(id % 62)));
        id /= 62;
    }
    return sb.reverse().toString();
}
```

→ 64bit ID → 약 11자 (전체) 또는 7자 (일부)
→ URL Shortener W22 에서 사용.

---

## 비교 — 분산 ID 알고리즘

| 알고리즘 | 크기 | 충돌 | 정렬 | 분산 |
|---|---|---|---|---|
| Auto-increment | 8 byte | 0 (단일) | ✅ | ❌ |
| UUID v4 | 16 byte | 거의 0 | ❌ | ✅ |
| UUID v7 | 16 byte | 거의 0 | ✅ | ✅ |
| **Snowflake** | **8 byte** | **0** | **✅** | **✅** |
| KSUID | 27자리 | 0 | ✅ | ✅ |
| Nano ID | 21자리 | 거의 0 | ❌ | ✅ |

---

## 실무 채택

```
Twitter      : Snowflake (원본)
Discord      : Custom Snowflake
Instagram    : Shard-included
Pinterest    : 64bit ID
LinkedIn     : Snowflake 계열
TikTok       : Snowflake 변형
```

→ **대규모 서비스 대부분 Snowflake 계열**.

---

## 70년 한계 — 실제로 문제?

```
시스템 평균 수명 < 20년
→ 70년 후엔 알고리즘 자체 폐기됨
→ 현실에선 거의 문제 없음

대비책:
  - epoch 재설정
  - 비트 분배 변경 (Sonyflake 처럼)
  - 알고리즘 교체 (UUID v7 등)
```

---

## 한계에 도달한 케이스 (있긴 함)

```
1. IoT 1조 디바이스 → 머신 1024 부족
2. 광고 노출 폭증 → 더 큰 ID 공간 필요
3. 블록체인 → hash 기반 (256bit)

→ 그래서 UUID v7 같은 후속 표준 등장 중
```

---

## 면접 단골 5개

### Q1. Auto-increment 와 비교?
```
Auto-increment: 단일 DB 카운터, 분산 X
Snowflake: 분산 가능, 충돌 0, 시간 순
```

### Q2. UUID 보다 왜?
```
UUID v4: 128bit, 무작위 → 인덱스 비효율
Snowflake: 64bit, 시간 순 → 효율적
UUID v7 등장 후엔 호환성 위해 v7 도 OK
```

### Q3. 시계 역행 처리?
```
방법 1: 에러 알람 (Twitter 원본)
방법 2: 따라잡을 때까지 대기
→ NTP 관리 + leap second 대응
```

### Q4. 머신 ID 할당?
```
방법 1: 환경변수 (수동)
방법 2: ZooKeeper / etcd 등록 시 발급
방법 3: K8s Pod 이름 / IP 해시
```

### Q5. ID 에서 정보 추출?
```
ID >> 22       → timestamp
ID >> 12 & 0x3FF → machine ID
ID & 0xFFF     → sequence

→ "언제 어느 서버" 알 수 있음 → 디버깅 강력
```

---

## 한 줄 정리

```
"Snowflake = 64bit (timestamp + machineId + sequence) 분산 ID.
 충돌 0, 시간 순 정렬, 인덱스 효율, 초당 수억 개.
 분산 환경의 ID 표준."
```

---

## 관련

- [README.md](README.md)
- [url_shortener.md](url_shortener.md) - W22 케이스 활용
- [sharding.md](sharding.md) - 샤딩과 함께 등장
- 후속: UUID v7 (2024 표준)
