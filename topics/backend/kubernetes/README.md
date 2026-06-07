## 📚 Kubernetes 설정 파일 종류

---

## 1️⃣ **Deployment** (`deployment.yaml`)

**애플리케이션을 어떻게 배포할지 정의**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hexagonal-payment
  namespace: payment
spec:
  replicas: 3                    # Pod 몇 개 띄울지
  selector:
    matchLabels:
      app: hexagonal-payment
  template:
    metadata:
      labels:
        app: hexagonal-payment
    spec:
      containers:
      - name: hexagonal-payment
        image: hexagonal-payment:0.0.1-SNAPSHOT
        ports:
        - containerPort: 10001
        resources:
          requests:              # 최소 필요 리소스
            memory: "512Mi"
            cpu: "250m"
          limits:                # 최대 사용 가능 리소스
            memory: "1Gi"
            cpu: "500m"
        livenessProbe:           # 살아있는지 체크
          httpGet:
            path: /actuator/health/liveness
            port: 10001
        readinessProbe:          # 트래픽 받을 준비됐는지 체크
          httpGet:
            path: /actuator/health/readiness
            port: 10001
```

**역할:**
- Pod 생성/관리
- 롤링 업데이트
- 자동 재시작
- 스케일링

---

## 2️⃣ **Service** (`service.yaml`)

**Pod들에게 네트워크 접근 방법 제공**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hexagonal-payment-service
  namespace: payment
spec:
  type: ClusterIP              # 클러스터 내부에서만 접근
  selector:
    app: hexagonal-payment     # 이 label의 Pod들에게 트래픽 전달
  ports:
  - name: http
    port: 80                   # Service 포트
    targetPort: 10001          # Pod 포트
    protocol: TCP
```

**Service 타입:**

| 타입 | 설명 | 사용 예시 |
|------|------|-----------|
| **ClusterIP** | 클러스터 내부에서만 접근 | 내부 API, DB |
| **NodePort** | 노드의 특정 포트로 외부 노출 | 개발/테스트 |
| **LoadBalancer** | 클라우드 LB 생성 | 프로덕션 외부 서비스 |
| **ExternalName** | DNS CNAME 매핑 | 외부 서비스 연결 |

---

## 3️⃣ **ConfigMap** (`configmap.yaml`)

**환경 변수, 설정 파일 저장 (민감하지 않은 정보)**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: hexagonal-payment-config
  namespace: payment
data:
  SPRING_PROFILES_ACTIVE: "k8s"
  SPRING_DATASOURCE_URL: "jdbc:mysql://mysql:3306/payment"
  SPRING_DATASOURCE_USERNAME: "payment_user"
  SPRING_DATA_REDIS_HOST: "redis"
  SPRING_DATA_REDIS_PORT: "6379"
  JAVA_OPTS: "-Xmx768m -Xms512m"
```

**사용 방법:**
```yaml
# Deployment에서 참조
env:
- name: SPRING_PROFILES_ACTIVE
  valueFrom:
    configMapKeyRef:
      name: hexagonal-payment-config
      key: SPRING_PROFILES_ACTIVE
```

---

## 4️⃣ **Secret** (`secret.yaml`)

**민감한 정보 저장 (암호화됨)**

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: hexagonal-payment-secret
  namespace: payment
type: Opaque
data:
  SPRING_DATASOURCE_PASSWORD: cGFzc3dvcmQxMjM=  # base64 인코딩
  SPRING_DATA_REDIS_PASSWORD: cmVkaXNwYXNz
```

**ConfigMap vs Secret:**

| | ConfigMap | Secret |
|---|-----------|--------|
| **용도** | 일반 설정 | 민감 정보 |
| **저장 방식** | 평문 | Base64 인코딩 |
| **예시** | DB URL, 포트 | 비밀번호, API Key |

---

## 5️⃣ **Ingress** (`ingress.yaml`)

**외부에서 클러스터 내부 서비스로 HTTP/HTTPS 라우팅**

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hexagonal-payment-ingress
  namespace: payment
spec:
  rules:
  - host: payment.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: hexagonal-payment-service
            port:
              number: 80
```

**역할:**
- 도메인 기반 라우팅
- SSL/TLS 종료
- 경로 기반 라우팅

---

## 6️⃣ **Namespace** (`namespace.yaml`)

**리소스를 논리적으로 그룹화**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: payment
```

**사용 이유:**
- 환경 분리 (dev, staging, prod)
- 팀별 분리
- 리소스 쿼터 적용

---

## 7️⃣ **PersistentVolume (PV)** & **PersistentVolumeClaim (PVC)**

**영구 저장소**

```yaml
# PVC - 저장소 요청
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
  namespace: payment
spec:
  accessModes:
  - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

**사용 예시:**
- DB 데이터
- 로그 파일
- 업로드 파일

---

## 📊 전체 구조

```
┌─────────────────────────────────────┐
│         Ingress (외부 진입점)         │
│   payment.example.com → Service     │
└─────────────────┬───────────────────┘
                  │
┌─────────────────▼───────────────────┐
│      Service (로드밸런서)            │
│   ClusterIP: 10.96.0.1:80           │
└─────────────────┬───────────────────┘
                  │
        ┌─────────┼─────────┐
        │         │         │
┌───────▼──┐ ┌───▼─────┐ ┌─▼────────┐
│  Pod 1   │ │  Pod 2  │ │  Pod 3   │
│  :10001  │ │  :10001 │ │  :10001  │
└──────────┘ └─────────┘ └──────────┘
     │            │            │
     └────────────┼────────────┘
                  │
        ┌─────────▼─────────┐
        │   ConfigMap       │
        │   Secret          │
        └───────────────────┘
```

---

## 🎯 배포 순서

```bash
1. Namespace 생성
2. ConfigMap 생성
3. Secret 생성
4. PVC 생성 (필요시)
5. Deployment 생성
6. Service 생성
7. Ingress 생성 (필요시)
```

---

## 📝 기억해두면 좋은 영어 표현

- **Deployment**: 배포 단위, 애플리케이션 실행 정의
- **Service**: 네트워크 엔드포인트, 로드밸런서
- **ConfigMap**: Configuration data storage
- **Secret**: Sensitive data storage (encrypted)
- **Ingress**: HTTP/HTTPS routing layer
- **Namespace**: Logical resource grouping
- **PVC**: Persistent storage claim
- **Liveness probe**: Health check for restart
- **Readiness probe**: Traffic readiness check

---

## 🎯 영어로 질문한다면

- "What's the difference between ConfigMap and Secret in Kubernetes?"
- "How do I expose my service externally using Ingress?"
- "What are the best practices for setting resource limits in Deployment?"
- "How can I mount a ConfigMap as a volume in my pod?"

---

## 💼 이직에 도움되는 정보

**K8s 경험 어필 포인트:**
1. **리소스 관리**: Deployment의 requests/limits 튜닝 경험
2. **네트워킹**: Service, Ingress를 활용한 트래픽 라우팅
3. **보안**: Secret 관리, RBAC 설정
4. **모니터링**: Liveness/Readiness probe 설정
5. **스토리지**: PV/PVC를 활용한 상태 관리
6. **CI/CD**: GitOps, ArgoCD 등과 연계

**면접 대비 질문:**
- "Rolling update와 Blue-Green deployment의 차이는?"
- "Pod가 CrashLoopBackOff 상태일 때 어떻게 디버깅하나요?"
- "HPA(Horizontal Pod Autoscaler)를 설정해본 경험이 있나요?"