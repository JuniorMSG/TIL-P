<!-- TOC -->
* [💾 캐싱 (Caching)](#-캐싱-caching)
  * [학습 목표](#학습-목표)
  * [🧭 네비게이션](#-네비게이션)
    * [1. 📚 기본 개념](#1--기본-개념)
    * [2. 🔄 캐싱 전략](#2--캐싱-전략)
    * [3. 🛠️ 구현 및 운영](#3--구현-및-운영)
    * [4. 🧰 도구 및 솔루션](#4--도구-및-솔루션)
  * [문서 구조](#문서-구조)
  * [캐싱 학습 맵](#캐싱-학습-맵)
<!-- TOC -->

# 💾 캐싱 (Caching)

## 학습 목표

* 백엔드 시스템 성능 최적화를 위한 캐싱 기술 이해
* 다양한 캐싱 전략의 장단점 파악 및 적절한 선택 능력 배양
* 실제 서비스 환경에서 발생하는 캐싱 관련 문제 해결 역량 개발
* 캐싱 도구 및 관리형 서비스의 특성 이해와 활용 능력 향상

## 🧭 네비게이션

### 1. 📚 기본 개념

* **[캐싱의 필요성](/backend/caching/00_the_need_for_caching.md)**
    * 캐싱 학습의 배경과 동기
    * 시스템 성능 향상과 비용 절감 효과
    * 효과적인 캐싱의 핵심 원칙

* **[캐싱 소개](/backend/caching/01_introduction.md)**
    * 캐싱의 정의와 작동 원리
    * 캐싱의 이점과 제한사항
    * 캐싱 적용의 주요 시나리오
    * 캐싱의 종류 (메모리, 디스크, 분산 캐시 등)

### 2. 🔄 캐싱 전략

* **[다양한 캐싱 전략](/backend/caching/02_strategies.md)**
    * Cache-Aside (Lazy Loading) 패턴
    * Read-Through / Write-Through 패턴
    * Write-Behind (Write-Back) 패턴
    * 전략별 장단점과 적용 시나리오

* **[구현 세부사항](/backend/caching/03_implementation_details.md)**
    * 캐시 데이터 구조 설계
    * TTL(Time-To-Live) 설정 전략
    * 캐시 제거(Eviction) 정책
    * 키 네이밍 규칙과 모범 사례

* **[데이터 일관성](/backend/caching/04_consistency.md)**
    * 캐시와 원본 데이터 간 불일치 원인
    * 일관성 유지를 위한 전략
    * 동시성 이슈와 해결 방안
    * 이벤트 기반 캐시 무효화

### 3. 🛠️ 구현 및 운영

* **[일반적인 이슈](/backend/caching/05_common_issues.md)**
    * 캐시 붕괴(Cache Stampede) 문제
    * 캐시 관통(Cache Penetration)
    * 데이터 유실과 복구 전략
    * 캐시 폭발(Cache Avalanche)

* **[패턴 및 안티패턴](/backend/caching/06_patterns_anti_patterns.md)**
    * 효과적인 캐싱 설계 패턴
    * 피해야 할 캐싱 안티패턴
    * 성능 측정 및 모니터링 방법
    * 캐싱 시스템 디버깅 전략

### 4. 🧰 도구 및 솔루션

* **[캐싱 도구](/backend/caching/07_tools.md)**
    * Redis 심층 분석
    * Memcached 특징과 활용
    * 데이터베이스 쿼리 캐싱
    * 도구 선택 시 고려사항

* **[관리형 캐싱 솔루션](/backend/caching/08_managed_caching_solutions.md)**
    * AWS ElastiCache 서비스
    * Azure Cache for Redis
    * 관리형 서비스 vs 자체 구축
    * 클라우드 환경에서의 최적화 전략

## 문서 구조

```
caching/
├── README.md                        # 캐싱 개요 및 네비게이션
├── 00_the_need_for_caching.md       # 캐싱 학습 배경과 필요성
├── 01_introduction.md               # 캐싱 기본 개념 소개
├── 02_strategies.md                 # 캐싱 전략 (패턴)
├── 03_implementation_details.md     # 구현 세부사항
├── 04_consistency.md                # 데이터 일관성 문제와 해결방안
├── 05_common_issues.md              # 일반적인 캐싱 문제점
├── 06_patterns_anti_patterns.md     # 캐싱 패턴과 안티패턴
├── 07_tools.md                      # 캐싱 도구 (Redis, Memcached 등)
└── 08_managed_caching_solutions.md  # 관리형 캐싱 서비스
```

## 캐싱 학습 맵

```mermaid
graph TD
    A[캐싱 학습] --> B[기본 개념]
    A --> C[캐싱 전략]
    A --> D[구현 및 운영]
    A --> E[도구 및 솔루션]
    
    B --> B1[캐싱의 필요성<br>00_the_need_for_caching.md]
    B --> B2[캐싱 소개<br>01_introduction.md]
    
    C --> C1[캐싱 전략<br>02_strategies.md]
    C --> C2[구현 세부사항<br>03_implementation_details.md]
    C --> C3[데이터 일관성<br>04_consistency.md]
    
    D --> D1[일반적인 이슈<br>05_common_issues.md]
    D --> D2[패턴 및 안티패턴<br>06_patterns_anti_patterns.md]
    
    E --> E1[캐싱 도구<br>07_tools.md]
    E --> E2[관리형 솔루션<br>08_managed_caching_solutions.md]
    
    C1 --> F1[Cache-Aside]
    C1 --> F2[Read/Write-Through]
    C1 --> F3[Write-Behind]
    
    D1 --> G1[Cache Stampede]
    D1 --> G2[Cache Penetration]
    D1 --> G3[Cache Avalanche]
    
    E1 --> H1[Redis]
    E1 --> H2[Memcached]
    
    E2 --> I1[AWS ElastiCache]
    E2 --> I2[Azure Cache for Redis]
    
    classDef focus fill:#f96,stroke:#333,stroke-width:2px;
    class A,B,C,D,E focus;
```
