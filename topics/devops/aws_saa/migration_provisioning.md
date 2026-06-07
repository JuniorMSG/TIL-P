# AWS 마이그레이션 및 프로비저닝 (Migration & Provisioning)

대규모 데이터 마이그레이션 및 EC2 인스턴스 신속 프로비저닝 전략을 정리한 문서이다.

---

## 1. 대규모 NAS 데이터 마이그레이션

### 요구사항
- 700TB NAS 데이터를 90일 이내에 AWS로 이전
- 10Gbps Direct Connect 환경
- 중단 없이 데이터 마이그레이션
- 이전 기간 동안 데이터 접근 및 업데이트 가능

### 권장 솔루션: AWS DataSync

```
온프레미스 NAS → DataSync Agent → Direct Connect → S3
```

### DataSync의 장점
- **대용량 NAS 데이터 이전에 최적화**된 서비스
- Direct Connect를 활용하여 빠르고 안정적인 전송
- **증분 복사(Incremental Copy)**: 변경된 파일만 복사
- **동기화 기능**: 이전 기간 동안 데이터 접근/업데이트 가능
- 마이그레이션 중에도 데이터 중단 없이 동기화 지속

### 다른 옵션이 부적합한 이유

| 옵션 | 문제점 |
|-----|--------|
| Snowball Edge | 디바이스 배송 기간 필요, 이전 중 데이터 접근 어려움 |
| rsync + Direct Connect | 대용량 데이터에 비효율적, 오류 복구/성능 최적화 부족 |
| 테이프 백업 | 느림, 중간에 데이터 접근 불가 |

### DataSync 구현 단계
1. 회사 데이터 센터에 DataSync 에이전트 생성
2. 데이터 전송 작업(Task) 생성
3. Amazon S3 버킷으로 전송 시작
4. 정기적으로 동기화 실행 (변경분만 전송)

---

## 2. 대규모 EC2 인스턴스 신속 프로비저닝

### 요구사항
- 수요 급증으로 대규모 EC2 인스턴스 프로비저닝 필요
- Auto Scaling 그룹 사용
- **최소 초기화 대기 시간** (최대한 빠른 인스턴스 시작)

### 권장 솔루션: EBS 빠른 스냅샷 복원 (Fast Snapshot Restore, FSR)

### 구현 단계
1. **스냅샷에서 EBS 빠른 스냅샷 복원(FSR) 활성화**
2. FSR이 활성화된 스냅샷을 사용하여 AMI 프로비저닝
3. Auto Scaling 그룹의 AMI를 새 AMI로 교체

### EBS FSR의 장점
- 스냅샷에서 생성된 볼륨의 **초기화 시간 대폭 단축**
- 대규모, 신속한 프로비저닝에 AWS 공식 권장

### 왜 FSR이 필요한가?
- 일반적으로 EBS 볼륨은 스냅샷에서 복원 시 초기화 지연 발생
- 첫 접근 시 S3에서 데이터 로드 → 성능 저하
- FSR은 볼륨을 미리 초기화하여 즉시 최대 성능 제공

### 다른 옵션이 부적합한 이유

| 옵션 | 문제점 |
|-----|--------|
| Step Functions로 AMI 교체 | 자동화에는 유용하지만 초기화 속도 개선 안 됨 |
| DLM + Lambda | 주기적 관리에 적합, 초기화 속도 최적화 아님 |
| EventBridge + 백업 정책 | 신속한 초기화와 무관 |

---

## 3. 마이그레이션 도구 비교

### 데이터 마이그레이션 도구

| 도구 | 용도 | 대역폭 | 오프라인 |
|-----|------|--------|---------|
| **DataSync** | NAS/파일 서버 → AWS | 온라인 | X |
| **Snowball Edge** | 대용량 오프라인 전송 | 오프라인 | O |
| **Transfer Family** | SFTP/FTPS → S3 | 온라인 | X |
| **Database Migration Service** | DB 마이그레이션 | 온라인 | X |

### 선택 기준
- **온라인 전송 가능 + 지속적 동기화 필요**: DataSync
- **네트워크 대역폭 부족 + 대용량**: Snowball
- **데이터베이스 마이그레이션**: DMS

---

## 핵심 영어 표현

- "Use AWS DataSync with Direct Connect for seamless, incremental migration of large-scale NAS data without downtime."
- "Enable Amazon EBS Fast Snapshot Restore to minimize initialization wait time when provisioning EC2 instances at scale."

---

## 관련 영어 질문

- Which AWS service should I use to migrate large-scale NAS data without downtime?
- How can I minimize the initialization wait time when launching a large number of EC2 instances in an Auto Scaling group?