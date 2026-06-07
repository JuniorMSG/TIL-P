# AWS 데이터베이스 및 스토리지 (Database & Storage)

RDS, S3, 데이터 레이크 관련 서비스 활용 전략을 정리한 문서이다.

---

## 1. RDS Proxy로 서버리스 연결 문제 해결

### 문제 상황
- 서버리스 애플리케이션(Lambda)이 Amazon RDS 사용
- 갑작스러운 트래픽 증가 시 DB 연결 오류 및 연결 부족 발생
- 코드 변경 없이 해결 필요

### 원인
- Lambda는 요청마다 새 연결 생성/해제
- 동시 요청 폭증 시 DB 연결 풀 고갈

### 권장 솔루션: Amazon RDS Proxy

```
Lambda → RDS Proxy → RDS
```

### RDS Proxy의 장점
- **연결 풀링(Pooling)**: DB 연결을 재사용하여 효율적 관리
- **자동 연결 관리**: 갑작스러운 트래픽에도 연결 수 효율적 관리
- **코드 변경 불필요**: 엔드포인트만 프록시로 변경
- **가용성 향상**: 장애 조치 시간 단축

### 다른 옵션이 부적합한 이유

| 옵션 | 문제점 |
|-----|--------|
| 최대 연결 수 증가 | 풀링 없이는 여전히 문제 발생 |
| DB 인스턴스 크기 증가 | 연결 관리 문제 해결 안 됨 |
| 예약 인스턴스 구매 | 비용 최적화일 뿐 연결 문제 해결 안 됨 |

---

## 2. S3 기밀 데이터 암호화 및 키 관리

### 요구사항
- S3에 기밀 데이터 저장
- 저장 시 암호화 필수
- 암호화 키 사용 내역 감사 가능
- 키는 매년 자동 교체(로테이션)
- 운영 효율적인 솔루션

### 권장 솔루션: AWS KMS CMK + 자동 키 로테이션

### S3 암호화 옵션 비교

| 옵션 | 키 로테이션 | 감사 | 운영 효율성 |
|-----|-----------|------|-----------|
| SSE-C (고객 제공 키) | 수동 | X | 낮음 |
| SSE-S3 (S3 관리형 키) | 불가 | X | 높음 |
| SSE-KMS (수동 로테이션) | 수동 | O | 보통 |
| **SSE-KMS (자동 로테이션)** | **자동** | **O** | **매우 높음** |

### AWS KMS 자동 키 로테이션
- 1년(365일)마다 자동으로 새 암호화 키 생성
- 이전 키도 보관되어 과거 데이터 복호화 가능
- CloudTrail로 키 사용 이력 자동 기록

---

## 3. 데이터 레이크 시각화 및 접근 제어

### 요구사항
- S3와 RDS(PostgreSQL) 데이터 포함 데이터 레이크
- 모든 데이터 소스 시각화 및 리포팅
- 경영진은 전체 접근, 나머지는 제한적 접근

### 권장 솔루션: Amazon QuickSight + 사용자/그룹별 대시보드 공유

### 옵션 비교

| 옵션 | 시각화 | 세분화된 접근 제어 | 적합성 |
|-----|--------|----------------|--------|
| QuickSight + IAM 역할 | O | X | 부적합 |
| **QuickSight + 사용자/그룹 공유** | **O** | **O** | **최적** |
| Glue ETL + S3 리포트 | X | X | 부적합 |
| Glue + Athena + S3 | X | X | 부적합 |

### QuickSight의 장점
- S3, RDS 등 다양한 데이터 소스 연결 가능
- 사용자 및 그룹별 대시보드 공유로 세밀한 권한 관리
- 운영 오버헤드 최소화

---

## 핵심 영어 표현

- "Deploy Amazon RDS Proxy to efficiently manage database connections without code changes."
- "Enable automatic key rotation in AWS KMS for compliance and audit requirements."
- "Amazon QuickSight allows you to share dashboards with specific users and groups for fine-grained access control."

---

## 관련 영어 질문

- How can I resolve database connection exhaustion issues in serverless applications without changing code?
- How can I automatically rotate encryption keys annually and audit key usage for S3 data?
- Can I share dashboards in QuickSight with specific users and groups?