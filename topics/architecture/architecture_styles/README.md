<!-- TOC -->
* [🏛️ 아키텍처 스타일 (Architecture Styles)](#-아키텍처-스타일-architecture-styles)
  * [개요](#개요)
  * [📚 콘텐츠 목록](#-콘텐츠-목록)
  * [아키텍처 스타일 비교](#아키텍처-스타일-비교)
  * [아키텍처 선택 가이드](#아키텍처-선택-가이드)
  * [학습 경로](#학습-경로)
  * [참고 자료](#참고-자료)
<!-- TOC -->

# 🏛️ 아키텍처 스타일 (Architecture Styles)

## 개요

소프트웨어 아키텍처 스타일은 시스템의 구조적 조직과 컴포넌트 간 상호작용 패턴을 정의합니다. 적절한 아키텍처 스타일 선택은 시스템의 성능, 확장성, 유지보수성 등 품질 특성에 큰 영향을 미칩니다.

## 📚 콘텐츠 목록

* **[마이크로서비스 아키텍처](microservices.md)**
  * 서비스 분리 원칙
  * 통신 전략
  * 배포 및 확장성
  * 장단점 및 적용 사례

* **[이벤트 기반 아키텍처](event_driven.md)**
  * 이벤트 생산자와 소비자
  * 메시지 버스
  * 비동기 통신 패턴
  * 적용 시나리오 및 고려사항

## 아키텍처 스타일 비교

```mermaid
graph TD
    A[아키텍처 스타일] --> B[마이크로서비스]
    A --> C[이벤트 기반]
    
    B --> B1["서비스 독립성"]
    B --> B2["분산 데이터"]
    B --> B3["확장성"]
    B --> B4["복잡한 운영"]
    
    C --> C1["느슨한 결합"]
    C --> C2["비동기 통신"]
    C --> C3["확장성"]
    C --> C4["이벤트 추적 어려움"]
    
    classDef archi fill:#cfc,stroke:#333,stroke-width:2px;
    class A,B,C archi;
```

## 아키텍처 선택 가이드

* **규모와 복잡성**: 작은 시스템은 모놀리스가, 복잡한 대규모 시스템은 마이크로서비스가 적합할 수 있음
* **팀 구조**: 다수의 독립 팀이 협업하는 경우 마이크로서비스가 효과적
* **비즈니스 도메인**: 명확히 구분되는 바운디드 컨텍스트가 있을 때 마이크로서비스 고려
* **실시간 처리 요구**: 이벤트 중심의 실시간 처리가 필요한 경우 이벤트 기반 아키텍처 고려
* **운영 역량**: 분산 시스템 운영에 필요한 도구와 역량이 있는지 평가

## 학습 경로

1. **기본 개념 이해**: 다양한 아키텍처 스타일의 특징과 장단점 파악
2. **사례 연구**: 실제 기업에서 채택한 아키텍처와 그 결과 분석
3. **아키텍처 결정**: 비기능적 요구사항과 품질 속성 기반으로 아키텍처 선택 방법 학습
4. **구현 전략**: 선택한 아키텍처를 실제로 구현하는 방법과 모범 사례 습득

## 참고 자료

- "Building Microservices" by Sam Newman
- "Enterprise Integration Patterns" by Gregor Hohpe & Bobby Woolf
- "Designing Data-Intensive Applications" by Martin Kleppmann
- "Software Architecture Patterns" by Mark Richards
- [Microsoft Azure Architecture Center](https://docs.microsoft.com/en-us/azure/architecture/)