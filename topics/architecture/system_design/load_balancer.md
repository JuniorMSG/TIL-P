# Load Balancer (LB)

> 트래픽을 여러 서버에 분산하는 컴포넌트.
> 거의 모든 시스템에 등장하는 인프라.

---

## 왜 필요한가

```
단일 서버 한계:
  ❌ 한 대 죽으면 다운
  ❌ 트래픽 폭주 한계

LB + 여러 서버:
  ✅ 트래픽 분산
  ✅ 1대 죽어도 다른 서버
  ✅ 수평 확장
  ✅ 무중단 배포
```

---

## L4 vs L7

### L4 (Transport Layer)
```
TCP/UDP 레벨, IP + Port 만 봄
HTTP 내용 못 봄

장점: 빠름 (라이트), 높은 처리량 (10만+ QPS)
단점: HTTP 라우팅 X
도구: AWS NLB, Nginx stream, HAProxy, IPVS
```

### L7 (Application Layer)
```
HTTP/gRPC 레벨, URL/Header/Cookie 다 봄

장점: URL 라우팅, A/B 테스트, 인증, Rate Limit
단점: 느림 (HTTP 파싱), 처리량 낮음 (1만~5만)
도구: AWS ALB, Nginx, HAProxy, Envoy, API Gateway
```

### 비교

| | L4 | L7 |
|---|---|---|
| 레이어 | TCP/UDP | HTTP |
| 처리량 | 매우 높음 | 중간 |
| 라우팅 | IP/Port | URL/Header |
| 인증·SSL | 종단 | 종료/검사 |
| 용도 | 게임, WebSocket | 일반 웹 API |

→ **현대 웹 = L7 표준**.

---

## 분산 알고리즘 6가지

### 1. Round Robin (RR)
```
순서대로 1, 2, 3, 1, 2, 3 ...
장점: 단순
단점: 서버 사양·부하 무시
```

### 2. Weighted Round Robin
```
가중치 부여:
  A (가중치 3) : 3번
  B (가중치 1) : 1번
→ 강한 서버에 더
```

### 3. Least Connections
```
현재 연결 수 적은 서버
→ WebSocket·긴 세션 적합
```

### 4. Least Response Time
```
응답 시간 짧은 서버
→ 실시간 부하 반영
```

### 5. IP Hash / Source Hash
```
hash(client_ip) → 같은 클라이언트 = 같은 서버
장점: Sticky 자동
단점: NAT 환경 불균등
```

### 6. Consistent Hashing
```
hash(key) → 링 위 노드
장점: 노드 변경에 강함
사용: 분산 캐시·CDN
```

→ [consistent_hashing.md](consistent_hashing.md) 참고.

---

## 라우팅 기준

```
L7 의 강점 — 다양한 기준 가능:

- IP 주소
- URL Path (/api → A, /static → B)
- Host 헤더 (api.example.com vs admin.example.com)
- Cookie (세션)
- Header (Authorization, Accept-Language)
- Geo (지역별 다른 서버)
- 가중치 (사양)
```

---

## Health Check

```
LB 가 백엔드 주기 확인:
  - HTTP GET /health
  - TCP connect
  - 응답 200 OK
  - 응답 시간 임계 안

비정상 → 트래픽 차단
복구 → 다시 포함
```

### 설정 예시
```
interval     : 5초
timeout      : 3초
healthy   threshold : 2회 연속 성공
unhealthy threshold : 3회 연속 실패
```

### Deep Health Check
```
표면 200 OK 만으론 부족:
  - 디스크 IO 폭주
  - DB 연결 풀 고갈
  - 메모리 누수

→ /health 가 DB·캐시·외부 의존성도 검사
```

---

## Sticky Session

```
같은 사용자 = 같은 서버

방법:
  1. Cookie-based: LB 가 쿠키로 식별
  2. IP Hash: 같은 IP = 같은 서버
  3. Consistent Hashing

장점: 메모리 세션에 유리
단점: 부하 불균등, 서버 죽으면 세션 손실
```

→ **현대는 stateless + Redis 세션** 권장. Sticky 는 레거시.

---

## SSL Termination

```
LB 가 HTTPS 종료:
  Client ← HTTPS → [LB] ← HTTP → Backend

장점:
  - SSL 인증서 LB 에만 (백엔드 N대 X)
  - 백엔드 HTTP 만 → 빠름
  - SSL 계산 LB 에서

단점:
  - LB ↔ Backend 평문 (같은 VPC 면 안전)

대안 — End-to-End TLS:
  Client ← HTTPS → LB ← HTTPS → Backend
```

→ **AWS ACM + ALB** 표준.

---

## 종류별 도구

### 클라우드 매니지드
```
AWS:
  ALB (L7), NLB (L4), CLB (옛것)
GCP:
  Global HTTP(S) LB, Internal LB
Azure:
  Application Gateway (L7), LB (L4)
```

### 셀프 호스팅
```
Nginx     : L7+L4, 가장 흔함
HAProxy   : L7+L4, 고성능
Envoy     : Service Mesh (Istio)
Traefik   : K8s 친화
F5 BIG-IP : 엔터프라이즈
```

### DNS-based
```
Route53 가중치 라우팅
Geo-DNS (지역별 IP)
→ 글로벌 1차 LB
```

---

## LB 계층화 (글로벌)

```
[Client]
   ↓
[Geo-DNS / Anycast]      ← 지역 결정
   ↓
[CDN]                     ← 정적 자산
   ↓
[Global LB (Cloudflare)]  ← 리전 라우팅
   ↓
[L4 LB (NLB)]             ← TCP 분산
   ↓
[L7 LB (ALB)]             ← URL 라우팅
   ↓
[API Gateway]             ← 인증·rate limit
   ↓
[Service Mesh (Envoy)]    ← 서비스 간 LB
   ↓
[App Servers]
```

→ 대규모는 5~7 계층. 일반은 1~2 계층.

---

## 면접 단골

### Q1. L4 vs L7?
```
L4: TCP/UDP, 빠름, 단순
L7: HTTP, URL/Header, 정교
→ 일반 웹은 L7, 게임·WS 는 L4
```

### Q2. 알고리즘 선택?
```
일반 API: Round Robin
WebSocket: Least Connections
캐시·CDN: Consistent Hashing
세션 필요: Sticky
가중치: Weighted RR
```

### Q3. Sticky Session 위험?
```
- 부하 불균등
- 서버 죽으면 세션 손실
- Stateless + Redis 세션이 권장
```

### Q4. SSL Termination 어디서?
```
일반: LB 에서 (백엔드 HTTP)
보안 강조: End-to-End TLS
```

### Q5. Health Check 못 잡는 장애?
```
- 디스크 IO 폭주
- DB 연결 고갈
- 메모리 누수
→ Deep health check 필요
```

---

## 한 줄 정리

```
"LB = 트래픽 분산 + Health Check + SSL 종료.
 L4 (TCP) / L7 (HTTP).
 알고리즘 — 일반은 RR, 캐시는 Consistent Hash.
 글로벌은 계층화."
```

---

## 관련

- [README.md](README.md)
- [consistent_hashing.md](consistent_hashing.md) - LB 알고리즘 중 하나
- [c4_model.md](c4_model.md) - 다이어그램에 등장
- [caching_layers.md](caching_layers.md) - CDN/Cache 와 함께
- [playbook.md](playbook.md) - 시스템 디자인 STEP 6
