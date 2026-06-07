## Q1. Kubernetes를 사용하는 이유는?

### 📌 핵심 답변 (30초)

> "Kubernetes는 **컨테이너 오케스트레이션 플랫폼**으로, 마이크로서비스 아키텍처에서 **자동 배포, 스케일링, 장애 복구**를 제공합니다. 특히 **선언적 구성**을 통해 인프라를 코드로 관리할 수 있고, **클라우드 벤더 독립적**이라는 장점이 있습니다."

---

### 🎯 상세 답변

#### 1. **자동화된 운영 (Automation)**

```yaml
# 선언만 하면 K8s가 알아서 관리
apiVersion: apps/v1
kind: Deployment
spec:
  replicas: 3  # 항상 3개 유지
```

**설명:**
- Pod가 죽으면 자동으로 재시작 (Self-healing)
- 원하는 상태(Desired State)를 선언하면 K8s가 현재 상태를 맞춤
- 수동 개입 최소화

**실무 예시:**
> "새벽 3시에 서버가 죽어도, K8s가 자동으로 재시작해서 장애 시간을 최소화할 수 있습니다."

---

#### 2. **자동 스케일링 (Auto Scaling)**

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
spec:
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

**설명:**
- CPU/메모리 사용률에 따라 자동으로 Pod 증감
- 트래픽 급증 시 자동 확장
- 비용 최적화 (사용량에 따라 축소)

**실무 예시:**
> "블랙프라이데이 같은 이벤트 때 트래픽이 10배 증가해도, HPA가 자동으로 Pod를 늘려서 대응할 수 있습니다."

---

#### 3. **로드 밸런싱 & 서비스 디스커버리**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
spec:
  selector:
    app: payment
  ports:
    - port: 80
      targetPort: 8080
```

**설명:**
- Service를 통한 자동 로드 밸런싱
- DNS 기반 서비스 디스커버리
- IP 변경에 대한 걱정 없음

**실무 예시:**
> "결제 서비스가 10개 Pod로 늘어나도, Service DNS(`payment-service`)로 접근하면 자동으로 로드 밸런싱됩니다."

---

#### 4. **무중단 배포 (Rolling Update)**

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
```

**설명:**
- 점진적 배포로 다운타임 제거
- 문제 발생 시 자동 롤백
- Blue-Green, Canary 배포 지원

**실무 예시:**
> "새 버전 배포 시 한 번에 하나씩 교체해서, 사용자는 서비스 중단을 느끼지 못합니다."

---

#### 5. **멀티 클라우드 & 이식성 (Portability)**

```
동일한 YAML
├── AWS EKS
├── GCP GKE
├── Azure AKS
└── On-Premise
```

**설명:**
- 클라우드 벤더 종속성 제거
- 동일한 매니페스트로 어디서든 실행
- 하이브리드 클라우드 구성 가능

**실무 예시:**
> "AWS에서 개발하고 GCP로 마이그레이션할 때, K8s 매니페스트만 그대로 사용하면 됩니다."

---

#### 6. **리소스 효율성**

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"
```

**설명:**
- CPU/메모리 할당량 관리
- 노드 리소스 최적 활용
- 비용 절감

**실무 예시:**
> "100개 서비스를 물리 서버 10대에서 효율적으로 운영할 수 있습니다."

---

### 💼 실무 관점 답변

> "저희 회사에서는 **마이크로서비스 20개**를 운영 중인데, K8s 도입 전에는 각 서비스마다 수동으로 배포하고 모니터링해야 했습니다. K8s 도입 후:
>
> 1. **배포 시간**: 2시간 → 5분
> 2. **장애 복구**: 수동 30분 → 자동 30초
> 3. **인프라 비용**: 30% 절감 (Auto Scaling)
> 4. **개발자 생산성**: 운영 작업 80% 감소
>
> 특히 **GitOps(ArgoCD)**와 결합해서 Git Push만으로 자동 배포되는 환경을 구축했습니다."

---

## Q2. Kubernetes에 올리면 안 좋은 것과 이유는?

### 📌 핵심 답변 (30초)

> "K8s는 **Stateless 애플리케이션**에 최적화되어 있습니다. **Stateful 애플리케이션**(데이터베이스, 파일 스토리지), **단순한 배치 작업**, **레거시 모놀리식 애플리케이션**은 K8s의 복잡성 대비 이점이 적어서 권장하지 않습니다."

---

### ❌ 1. Stateful 애플리케이스 (Database, Cache)

#### 왜 안 좋은가?

```yaml
# StatefulSet은 복잡함
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: mysql
spec:
  serviceName: mysql
  replicas: 3
  volumeClaimTemplates:  # 각 Pod마다 별도 볼륨
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

**문제점:**

| 항목 | 문제 | 설명 |
|------|------|------|
| **데이터 영속성** | 복잡한 볼륨 관리 | PV/PVC, StorageClass 설정 필요 |
| **백업/복구** | 어려움 | 스냅샷, PITR 구현 복잡 |
| **성능** | 네트워크 오버헤드 | 스토리지 I/O 병목 |
| **장애 복구** | 데이터 정합성 | Split-brain 문제 |
| **운영 복잡도** | 높음 | Replication, Sharding 관리 |

**실무 예시:**
```
❌ K8s에 MySQL 운영
  - StatefulSet 설정 복잡
  - 백업 스크립트 별도 작성
  - 디스크 장애 시 수동 복구
  - 성능 튜닝 어려움

✅ Managed Service 사용 (AWS RDS)
  - 자동 백업/복구
  - 읽기 전용 복제본 자동 생성
  - 모니터링 내장
  - 버튼 클릭으로 스케일업
```

**대안:**
- **AWS RDS, Aurora** (MySQL/PostgreSQL)
- **AWS ElastiCache** (Redis)
- **MongoDB Atlas** (MongoDB)
- **Cloud SQL** (GCP)

**면접 답변:**
> "MySQL을 K8s에 올려본 경험이 있는데, StatefulSet과 PV 관리가 복잡했습니다. 특히 백업/복구와 성능 튜닝이 어려워서, 결국 **AWS RDS로 마이그레이션**했습니다. K8s는 애플리케이션 레이어에 집중하고, 데이터 레이어는 Managed Service를 사용하는 게 효율적이었습니다."

---

### ❌ 2. 단순한 배치 작업 (Simple Cron Jobs)

#### 왜 안 좋은가?

```yaml
# K8s CronJob - 오버엔지니어링
apiVersion: batch/v1
kind: CronJob
metadata:
  name: simple-backup
spec:
  schedule: "0 2 * * *"
  jobTemplate:
    spec:
      template:
        spec:
          containers:
            - name: backup
              image: backup:1.0
              command: ["/bin/sh", "-c", "pg_dump > backup.sql"]
          restartPolicy: OnFailure
```

**vs 단순한 Cron**

```bash
# 서버에서 crontab
0 2 * * * /usr/local/bin/backup.sh
```

**문제점:**

| K8s CronJob | 단순 Cron | 승자 |
|-------------|-----------|------|
| YAML 작성 필요 | 한 줄 | ✅ Cron |
| 이미지 빌드/푸시 | 스크립트만 | ✅ Cron |
| 리소스 할당 관리 | 불필요 | ✅ Cron |
| 로그 확인 복잡 | 간단 | ✅ Cron |

**실무 예시:**
```
❌ K8s CronJob
  - Docker 이미지 빌드
  - Registry에 푸시
  - YAML 작성/배포
  - kubectl logs로 확인

✅ 서버 Cron
  - 스크립트 작성
  - crontab 등록
  - /var/log/cron 확인
```

**언제 K8s CronJob을 쓸까?**
- 복잡한 의존성 (여러 서비스 호출)
- 스케일링 필요 (병렬 처리)
- 클라우드 리소스 접근 필요

**면접 답변:**
> "단순히 매일 새벽 DB 백업하는 작업은 서버의 crontab으로 충분합니다. K8s CronJob은 **여러 마이크로서비스를 호출하는 복잡한 배치**나, **대량 데이터 병렬 처리**가 필요할 때 사용합니다."

---

### ❌ 3. 레거시 모놀리식 애플리케이션

#### 왜 안 좋은가?

```
┌─────────────────────────────────┐
│  Legacy Monolith (10년 된 Java) │
│  - 하드코딩된 설정 파일            │
│  - 로컬 파일 시스템 의존           │
│  - 세션 기반 인증                 │
│  - Stateful 아키텍처              │
└─────────────────────────────────┘
         ↓ K8s 배포 시도
         ❌ 문제 발생
```

**문제점:**

1. **설정 관리**
```java
// 하드코딩된 설정
String dbUrl = "jdbc:mysql://192.168.1.100:3306/db";
// K8s에서는 환경 변수로 주입해야 함
```

2. **로컬 파일 의존**
```java
// 로컬 디스크에 파일 저장
File upload = new File("/var/uploads/file.pdf");
// Pod 재시작 시 파일 손실!
```

3. **세션 기반 인증**
```java
// 메모리에 세션 저장
HttpSession session = request.getSession();
// 다른 Pod로 라우팅 시 세션 손실!
```

4. **수직 스케일링 전제**
```
모놀리스: 서버 1대를 크게 (16 Core, 64GB)
K8s: 작은 Pod 여러 개 (2 Core, 4GB × 10)
→ 아키텍처 불일치
```

**실무 예시:**
```
❌ 레거시 모놀리스를 K8s에 올린 경우
  - 파일 업로드 후 다운로드 안 됨 (다른 Pod)
  - 로그인 후 다시 로그인 요구 (세션 손실)
  - 설정 변경 시 이미지 재빌드 필요
  - 메모리 사용량 예측 불가

✅ 리팩토링 후 올리기
  - 파일 → S3 저장
  - 세션 → Redis 저장
  - 설정 → ConfigMap/Secret
  - 마이크로서비스로 분리
```

**면접 답변:**
> "10년 된 Spring 모놀리스를 K8s에 올려본 경험이 있는데, **파일 업로드/세션 관리**에서 문제가 발생했습니다. 결국:
>
> 1. **파일 저장소**: 로컬 디스크 → S3
> 2. **세션 관리**: 메모리 → Redis
> 3. **설정 관리**: 프로퍼티 파일 → ConfigMap
>
> 이렇게 **Cloud Native하게 리팩토링**한 후 K8s에 올렸습니다. 레거시는 먼저 현대화가 필요합니다."

---

### ❌ 4. 고성능 컴퓨팅 (HPC)

#### 왜 안 좋은가?

```yaml
# GPU 필요한 ML 학습
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: ml-training
      resources:
        limits:
          nvidia.com/gpu: 4  # GPU 4개 필요
```

**문제점:**

| 항목 | K8s | 전용 HPC 클러스터 | 승자 |
|------|-----|-------------------|------|
| **GPU 스케줄링** | 제한적 | 최적화됨 | HPC |
| **네트워크 성능** | 오버헤드 | RDMA, InfiniBand | HPC |
| **리소스 독점** | 어려움 | 쉬움 | HPC |
| **비용** | 높음 | 효율적 | HPC |

**대안:**
- **AWS SageMaker** (ML 학습)
- **Google AI Platform**
- **Azure ML**
- **Slurm** (HPC 전용)

**면접 답변:**
> "딥러닝 모델 학습 같은 HPC 작업은 K8s보다 **SageMaker** 같은 전용 플랫폼이 낫습니다. K8s는 GPU 스케줄링이 제한적이고, 네트워크 오버헤드가 있어서 학습 시간이 더 오래 걸립니다."

---

### ❌ 5. 트래픽이 거의 없는 내부 도구

#### 왜 안 좋은가?

```
사내 Wiki (하루 방문자 10명)
  ↓
K8s 클러스터 구축
  - Master Node × 3
  - Worker Node × 3
  - 모니터링 스택
  - 로깅 스택
→ 오버킬!
```

**비용 비교:**

| 방식 | 월 비용 | 관리 시간 |
|------|---------|----------|
| **K8s 클러스터** | $500+ | 20시간 |
| **단일 EC2** | $50 | 2시간 |
| **Heroku/Vercel** | $25 | 0시간 |

**대안:**
- **Heroku** (간단한 앱)
- **Vercel** (정적 사이트)
- **단일 EC2/VM** (내부 도구)

**면접 답변:**
> "사내 문서 관리 도구 같은 **저트래픽 애플리케이션**은 K8s가 과합니다. 단일 EC2에 Docker Compose로 충분하고, 관리 비용도 훨씬 적습니다. K8s는 **트래픽이 많고 스케일링이 필요한 서비스**에 사용해야 합니다."

---

## 📊 요약 테이블

| 애플리케이션 유형 | K8s 적합도 | 이유 | 대안 |
|------------------|-----------|------|------|
| **Stateless API** | ⭐⭐⭐⭐⭐ | 완벽 | - |
| **마이크로서비스** | ⭐⭐⭐⭐⭐ | 완벽 | - |
| **Database** | ⭐⭐ | 복잡함 | RDS, Aurora |
| **Cache** | ⭐⭐ | 복잡함 | ElastiCache |
| **단순 Cron** | ⭐ | 오버킬 | crontab |
| **레거시 모놀리스** | ⭐ | 부적합 | 리팩토링 후 |
| **HPC/ML** | ⭐⭐ | 비효율 | SageMaker |
| **저트래픽 도구** | ⭐ | 과함 | Heroku, EC2 |

---

## 🎯 면접 모범 답변 (종합)

### Q: K8s를 사용하는 이유는?

> "K8s는 **마이크로서비스 아키텍처**에서 필수적인 도구입니다. 주요 이유는:
>
> 1. **자동화**: Self-healing, Auto-scaling으로 운영 부담 감소
> 2. **무중단 배포**: Rolling Update로 다운타임 제거
> 3. **이식성**: 멀티 클라우드 지원으로 벤더 종속성 제거
> 4. **리소스 효율**: 동적 스케일링으로 비용 최적화
>
> 저희 팀에서는 K8s 도입 후 **배포 시간 95% 단축**, **장애 복구 자동화**, **인프라 비용 30% 절감** 효과를 봤습니다."

### Q: K8s에 올리면 안 좋은 것은?

> "K8s는 만능이 아닙니다. 다음은 권장하지 않습니다:
>
> 1. **Stateful 애플리케이션** (DB, Cache)
     >    - 복잡한 볼륨 관리, 백업/복구 어려움
>    - **대안**: AWS RDS, ElastiCache
>
> 2. **단순한 배치 작업**
     >    - 오버엔지니어링
>    - **대안**: crontab, Lambda
>
> 3. **레거시 모놀리스**
     >    - 파일/세션 의존성 문제
>    - **대안**: Cloud Native 리팩토링 후 배포
>
> 4. **저트래픽 내부 도구**
     >    - 비용 대비 효과 낮음
>    - **대안**: 단일 EC2, Heroku
>
> **핵심은 K8s의 복잡성 대비 이점을 따져보는 것**입니다. 스케일링과 고가용성이 필요한 Stateless 애플리케이션에 K8s를 사용하고, 데이터 레이어는 Managed Service를 활용하는 게 Best Practice입니다."

---

## 💡 추가 꿀팁

### 면접관이 좋아하는 답변 패턴

1. **경험 기반** → "저희 팀에서는..."
2. **수치 제시** → "배포 시간 2시간 → 5분"
3. **트레이드오프 언급** → "K8s는 복잡하지만..."
4. **대안 제시** → "대신 RDS를 사용했습니다"
5. **Best Practice** → "Stateless는 K8s, Stateful은 Managed"

이렇게 답변하면 **실무 경험 + 기술 이해도 + 의사결정 능력**을 모두 어필할 수 있습니다! 🚀