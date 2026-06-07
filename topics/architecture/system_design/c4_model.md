# C4 모델 — 아키텍처 다이어그램 표준

> Simon Brown 의 4단계 줌인 다이어그램 표기법.
> 시스템 디자인 면접 STEP 6 (아키텍처) 의 표준.

---

## 4 레벨

```
Level 1: System Context     ← 전체 시스템 + 외부
Level 2: Container          ← 시스템 안 배포 단위들 ⭐ 면접 메인
Level 3: Component          ← 컨테이너 내부 모듈
Level 4: Code               ← 클래스·함수 (거의 안 그림)
```

→ 지도처럼 줌인. 나라 → 도시 → 거리 → 건물.

---

## Level 1 — System Context

```
[사용자]                       [관리자]
   │                              │
   ↓                              ↓
  ┌─────────────────────────────────┐
  │    URL Shortener System         │   ← 우리 시스템 (한 박스)
  └─────────────────────────────────┘
   ↓                              ↓
[이메일 서비스]               [Slack]
```

### 그릴 것
```
- 우리 시스템 (1개 박스)
- 사용자 종류 (Person)
- 외부 시스템 (Email, Payment Gateway)
- 관계 화살표
```

→ "**누가 쓰고, 뭘 호출하나**". 가장 추상.

---

## Level 2 — Container ⭐ 면접 메인

```
[Client]
   │
   ↓ HTTPS
[CDN]
   │
   ↓
[Load Balancer]
   │
   ↓
┌──────────────────────────────────────────────┐
│ Web Server (Spring Boot)                     │
└──┬─────────────┬─────────────┬───────────────┘
   │             │             │
   ↓             ↓             ↓
[Redis]      [MySQL]      [Kafka]
                              │
                              ↓
                         [Consumer]
                              │
                              ↓
                         [ClickHouse]
```

### 컨테이너 = 배포 단위
```
- 웹 앱 (브라우저 SPA)
- 모바일 앱
- API 서버 (Spring Boot, FastAPI)
- 데이터베이스 (MySQL, PostgreSQL)
- 캐시 (Redis, Memcached)
- 메시지 큐 (Kafka, RabbitMQ)
- 분석 DB (ClickHouse)
- 외부 서비스 (CDN, Auth, Payment)
```

→ "**독립적으로 배포·실행되는 단위**". Docker 컨테이너 무관, 개념적 단위.

### 화살표에 적을 것
```
- 통신 프로토콜 (HTTPS, JDBC, Kafka Protocol, gRPC)
- 호출 의도 ("Reads from", "Sends events to")
```

### 박스에 적을 것
```
- 컨테이너 이름
- 사용 기술 (Spring Boot, MySQL 8.0)
- 책임 한 줄
```

---

## Level 3 — Component (드물게)

```
[API Server 내부]

┌───────────────────────────────────────────┐
│  API Server                               │
│                                           │
│  [Controller] → [Service] → [Repository] │
│       ↓             ↓                     │
│  [Validator]   [URL Generator]            │
│                     ↓                     │
│              [Cache Adapter]              │
│                                           │
└───────────────────────────────────────────┘
```

→ 한 컨테이너 내부 모듈 분리. 면접관이 "그 안 좀 더?" 묻을 때만.

---

## Level 4 — Code

```
UML 클래스 다이어그램 수준.
IDE 가 더 잘 보여줌 → 거의 안 그림.
```

→ 면접·실무 둘 다 잘 안 씀.

---

## 시스템 디자인 면접에서 — Level 2 가 90%

```
"아키텍처 그려보세요" → Level 2 답
"세부 모듈 좀 더?" → Level 3 답 (옵션)
"코드 구조는?" → Level 4 (안 그림, 설명만)
```

→ **Level 2 만 익히면 면접 충분**.

---

## Level 2 그릴 때 체크리스트

```
□ 컨테이너 박스 (앱·DB·캐시·MQ·외부)
□ 사용 기술 명시 (Spring Boot, MySQL 8, Redis 7)
□ 통신 프로토콜 (HTTPS, JDBC, Kafka)
□ 데이터 흐름 화살표 (방향성)
□ 외부 시스템 (CDN, 결제, 인증)
□ 사용자 진입점 (브라우저, 모바일)
□ 분석 DB 분리 (OLAP)
□ 비동기 처리 (Kafka + Consumer)
```

---

## URL Shortener Level 2 — W22 케이스

```
[Client (Browser)]
       │ HTTPS
       ↓
[CDN (CloudFront)]
       │ HTTPS
       ↓
[Load Balancer (Nginx)]
       │
       ↓
[Web Server (Spring Boot)]
       │   │   │
       │   │   └──────────→ [Kafka]
       │   │                    │
       │   ↓                    ↓
       │ [Redis Cluster]    [Consumer]
       │                        ↓
       ↓                    [ClickHouse]
[MySQL Cluster: Primary + Replica × 3]
```

→ W22 에서 그린 게 정확히 Level 2.

---

## 도구

```
실무:
  Structurizr     (C4 공식 도구)
  Lucidchart      (일반 다이어그램)
  draw.io         (무료)
  PlantUML        (텍스트 기반)
  Excalidraw      (손그림 느낌)
  Mermaid         (Markdown 임베드)

면접:
  화이트보드 / 종이
  박스·화살표만 깔끔히
```

→ **그림보다 흐름이 중요**. 손그림 OK.

---

## 면접 출제 빈도

```
"C4 가 뭐예요?" 직접 질문    : 5% (드뭄)
"아키텍처 그려보세요"        : 80% (거의 매번)
                              → Level 2 형식으로 그리면 정답
```

→ **C4 이름 외우기보다 그림 잘 그리는 게 중요**.

---

## 알아두면 좋은 점

```
1. 그림 그릴 때 헷갈리지 않음 (Level 별 분리)
2. 면접관이 "줌인" 요청 시 자연스럽게 Level 3
3. "C4 Level 2" 한 마디 = +1 (지식 인증)
4. 실무 ADR·HLD 작성 시 표준
```

---

## 면접 답 — C4 언급

```
"아키텍처는 C4 모델의 Container Diagram (Level 2) 로 그리겠습니다.
 각 컨테이너는 독립 배포 단위이고
 사용 기술 + 통신 프로토콜을 명시합니다."
```

→ "C4 Level 2" 한 마디 = 시니어 시그널.

---

## 한 줄 정리

```
"C4 = 4단계 아키텍처 다이어그램 표기법.
 Level 2 (Container) 가 시스템 디자인 면접 메인.
 박스·화살표 + 기술명·프로토콜 명시."
```

---

## 실무 활용

```
ADR (Architecture Decision Record) 작성 시
HLD (High-Level Design) 문서 표준
신규 입사 시 "구조 정리" 요청
시니어 면접에서 "도구·문서화" 질문
```

---

## 관련

- [README.md](README.md)
- [playbook.md](playbook.md) - STEP 6 의 다이어그램
- [url_shortener.md](url_shortener.md) - Level 2 실제 적용 예
