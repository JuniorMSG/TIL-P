# AWS 캐싱 (Caching with ElastiCache & Valkey)

AWS ElastiCache와 Valkey를 활용한 캐싱 전략을 정리한 문서이다.
(2025년 4월 22일 AWS 데이터베이스 교육 내용 기반)

---

## 1. Amazon ElastiCache 개요

**Amazon ElastiCache**는 AWS에서 제공하는 **완전관리형 인메모리 캐시 서비스**이다.

### 주요 특징
- **완전관리형 서비스**: 서버 프로비저닝, 패치, 백업, 장애 조치 등 자동 관리
- **고성능 인메모리 캐시**: 메모리에 데이터 저장으로 매우 빠른 읽기/쓰기 속도
- **호환 엔진 지원**: Redis, Memcached, Valkey (2024년 이후)
- **자동 확장 및 장애 조치**: 클러스터 확장, 장애 감지 및 자동 복구
- **보안 및 모니터링**: VPC 지원, 암호화, IAM 연동, CloudWatch 모니터링

### 활용 예시
- **세션 캐싱**: 사용자 세션 정보 빠른 저장/조회
- **DB 쿼리 결과 캐싱**: 자주 조회되는 DB 결과 캐시로 DB 부하 감소
- **실시간 순위/점수판**: 게임, 실시간 랭킹 시스템
- **메시지 큐, Pub/Sub**: Redis의 Pub/Sub 기능 활용

### 아키텍처 옵션
- **싱글 노드**: 단일 인스턴스만 사용
- **리플리카 구성**: 복제본으로 장애 시 자동 페일오버
- **클러스터(Sharding) 구성**: 데이터를 여러 샤드에 분산 저장

---

## 2. AWS Valkey

**AWS Valkey**는 Redis와 100% 호환되는 오픈소스 인메모리 데이터 저장소이다.

### 왜 Valkey가 등장했나?
- Redis의 라이선스 변경(SSPL)으로 클라우드 벤더들이 자유롭게 서비스하기 어려워짐
- AWS, Google Cloud, Oracle 등이 협력하여 완전한 오픈소스 프로젝트 시작

### Valkey vs Redis

| 항목 | Redis | Valkey |
|-----|-------|--------|
| 라이선스 | Redis Source Available | 오픈소스 (클라우드 친화적) |
| 관리 주체 | Redis Labs | 여러 클라우드 기업/커뮤니티 |
| 호환성 | - | Redis와 100% 호환 |

### AWS에서의 사용
- Amazon ElastiCache에서 Valkey 엔진 선택 가능
- 기존 Redis 워크로드를 거의 수정 없이 이전 가능
- **Valkey 8이 Valkey 7보다 성능 향상됨**

---

## 3. 캐싱이 필요한 이유

### 성능 이점
- **FAST**: 메모리는 SSD보다 최소 50배 빠름
- **PREDICTABLE**: 메모리는 디스크 seek time이 없음

### 비즈니스 영향
- 웹사이트 로드 시간 100ms 지연 → 전환율 7% 감소
- 웹 페이지 로드 시간 2초 지연 → 전환율 40% 감소

### 캐싱 적용 대상
- RDS 서비스의 쿼리 결과
- Elasticsearch 검색 결과
- 느린 서비스라면 캐싱 고려

---

## 4. 캐싱 전략

### Lazy Loading Strategy
```
1. 캐시에서 데이터 읽기
2. 캐시 미스 시 DB에서 조회
3. 조회 결과를 캐시에 저장
```

**장점**
- 불필요한 데이터가 캐시에 쌓이지 않음
- 캐시를 언제든 다시 채울 수 있음
- 즉각적인 이점

**단점**
- 캐시 미스 비용이 높음
- 데이터 "신선도" 문제

### Write-Through Strategy
```
1. 데이터 변경 시 캐시에 먼저 저장
2. Lambda 함수 등으로 캐시 업데이트
```

**장점**
- 데이터가 항상 최신 상태
- 쓰기 지연이 읽기 지연보다 사용자에게 덜 민감

**단점**
- 불필요한 데이터, 캐시 변동(churn)
- 지연 vs 즉시 처리 고민

**실무**: 보통 두 전략을 혼합하여 사용

---

## 5. Client Side Caching

네트워크 지연이 대부분의 지연을 차지할 때 유용하다.

### Tracking Mode
- 특정 키가 변경되면 해당 클라이언트에게만 알림
- Valkey가 클라이언트 단위로 관리

### Broadcast Mode
- 특정 패턴의 키가 변경되면 전체에 알림
- 클라이언트 상관없이 일괄 관리

---

## 6. Best Practices

### Eviction 정책
메모리가 가득 찼을 때 키 자동 제거 정책:

| 정책 | 설명 |
|-----|------|
| `allkeys-lru` | 모든 키 중 가장 오래 사용 안 된 키 제거 |
| `volatile-lru` | TTL이 설정된 키 중 가장 오래 사용 안 된 키 제거 |
| `allkeys-lfu` | 모든 키 중 가장 적게 사용된 키 제거 |
| `volatile-lfu` | TTL이 설정된 키 중 가장 적게 사용된 키 제거 |
| `volatile-ttl` | TTL이 가장 짧은 키 제거 |
| `no-eviction` | 제거 안 함 (메모리 부족 시 에러) |

### TTL (Time to Live)
- TTL은 전역 설정이 아니라 **개별 키에 명시적으로 할당**
- 신선도 요소/만료 시간 지정

### 비용이 큰 명령어 피하기
- **KEYS 대신 SCAN 사용**: KEYS는 블로킹 작업 (ElastiCache에서는 KEYS 차단)
- **DEL 대신 UNLINK 사용**: UNLINK는 비동기 삭제
- **HGETALL 대신 HSCAN 사용**: 대용량 해시에서
- 대용량 컬렉션(Set, Sorted Set, Hash, List) 제한

### LUA 스크립트 주의사항
- LUA 스크립트는 완료될 때까지 블로킹 (최대 5초)
- Redis/Valkey의 "hashtags"를 사용하여 특정 슬롯으로 키 지정

---

## 7. 모니터링

### Cache Hit Rate
- **높은 Hit Rate**: 정상적으로 캐시 활용 중
- **낮은 Hit Rate**: 캐시를 제대로 활용하지 못함 → DB 부담 증가

### Negative Caching
- 캐시 미스는 매우 비용이 큼
- **데이터가 없는 것도 데이터**로 캐싱 고려
- 존재하지 않는 데이터 조회 시에도 "없음"을 캐싱

### Cache Stampede 방지
- 동시에 같은 TTL을 가진 많은 키가 만료되면 문제 발생
- **Jitter**: TTL에 랜덤 값 추가하여 분산
- **PER (Probabilistic Expiration Recomputation)**: 확률적 만료 재계산

---

## 8. 운영 권장사항

1. **일시적인 데이터**가 담기는 캐시로 사용, 내구성 있는 데이터 스토어와 함께 사용
2. 사전에 **애플리케이션과 함께 테스트**
3. 신규 워크로드라면 **Valkey** 고려
4. 효율적인 메모리 활용을 위해 **TTL 사용**
5. 확장성을 위해 **클러스터 모드 활성화** 고려
   - 스케일업은 성능에 큰 영향 없음
   - **스케일아웃**이 더 큰 영향 → 클러스터 모드 필요

### Valkey-GLIDE
- 오픈소스 라이브러리 (Rust Core - Java, Go, Python Wrapping)

---

## 핵심 영어 표현

- "Amazon ElastiCache is a fully managed in-memory caching service."
- "AWS Valkey is an open-source, in-memory data store compatible with the Redis API."
- "Use SCAN instead of KEYS to avoid blocking operations."
- "Negative caching helps prevent expensive cache misses for non-existent data."

---

## 관련 영어 질문

- What is Amazon ElastiCache and what are its main use cases?
- How is AWS Valkey different from Redis?
- What is the best eviction policy for my use case?