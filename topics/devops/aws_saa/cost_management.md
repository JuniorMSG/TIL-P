# AWS 비용 관리 (Cost Management)

AWS 비용 분석 및 최적화를 위한 전략과 도구를 정리한 문서이다.

---

## 1. Cost Explorer를 활용한 비용 분석

### 개요
- **Cost Explorer**는 인스턴스 타입, 태그, 기간 등 다양한 기준으로 세분화된 필터링 및 시각화가 가능
- 운영 오버헤드 없이 AWS 콘솔에서 바로 분석 가능

### 사용 사례: EC2 비용 분석
- **상황**: EC2 비용 증가, vertical scaling 원인 분석 필요
- **해결**: Cost Explorer의 세분화 필터링으로 인스턴스 타입별 비용 심층 분석

### 다른 옵션과의 비교

| 옵션 | 설명 | 적합성 |
|-----|------|--------|
| AWS Budgets | 예산 리포트 생성, 알림 기능 | 예산 알림용 |
| Cost Explorer | 세분화 필터링, 실시간 분석 | **최적** |
| Billing Dashboard | 기본적인 비교만 가능 | 간단한 확인용 |
| CUR + QuickSight | 강력하지만 설정 복잡 | 고급 분석용 |

---

## 2. 리소스 태깅 기반 비용 분석

### 개요
- 모든 AWS 리소스에 **비용 할당 태그** 적용
- 애플리케이션/팀/환경별 비용 추적 가능

### 구현 방법
1. 모든 AWS 리소스에 비용 키와 애플리케이션 이름 값을 태그
2. Billing Console에서 비용 할당 태그 활성화
3. Cost Explorer에서 태그 기반 비용 분석 및 보고서 생성

### 장점
- 추가 인프라 비용 없이 AWS 콘솔에서 확인 가능
- 정기 보고서 자동화(스케줄링) 기능 지원

---

## 3. S3 데이터 전송 비용 최소화

### S3 Requester Pays 기능
- **상황**: 대용량 데이터를 외부 회사와 공유할 때 전송 비용 최소화
- **해결**: Requester Pays 활성화 → 데이터 요청자가 전송 비용 부담

### 옵션 비교

| 옵션 | 비용 부담 주체 | 적합성 |
|-----|--------------|--------|
| S3 Requester Pays | 데이터 요청자 | **최적** |
| Cross-Region Replication | 데이터 소유자 | 부적합 |
| 크로스 계정 액세스 | 데이터 소유자 | 부적합 |
| S3 Intelligent-Tiering | 데이터 소유자 | 저장 비용만 최적화 |

---

## 핵심 영어 표현

- "With AWS Cost Explorer, you can use granular filtering to analyze EC2 costs by instance type."
- "Activate cost allocation tags and use AWS Cost Explorer to generate application-level cost reports."
- "By enabling Requester Pays on an S3 bucket, the requester is responsible for data transfer costs."

---

## 관련 영어 질문

- Can I use Cost Explorer to compare EC2 costs by instance type?
- How can I receive regular cost reports for each application in AWS?
- How can I minimize my data transfer costs when sharing S3 data with an external company?