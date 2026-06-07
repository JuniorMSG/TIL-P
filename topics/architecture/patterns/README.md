<!-- TOC -->
* [🔧 패턴 (Patterns)](#-패턴-patterns)
  * [개요](#개요)
  * [📚 콘텐츠 목록](#-콘텐츠-목록)
  * [패턴 카테고리 비교](#패턴-카테고리-비교)
  * [패턴 선택 가이드](#패턴-선택-가이드)
  * [학습 경로](#학습-경로)
  * [참고 자료](#참고-자료)
<!-- TOC -->

# 🔧 패턴 (Patterns)

## 개요

소프트웨어 패턴은 반복적으로 발생하는 문제에 대한 검증된 해결책입니다. 패턴을 활용하면 코드의 재사용성과 유지보수성을 높이고, 개발자 간 효율적인 커뮤니케이션을 도모할 수 있습니다.

## 📚 콘텐츠 목록

* **[패턴 소개](introduction.md)**
  * 패턴의 정의와 중요성
  * 패턴의 유형과 분류
  * 패턴 사용의 이점과 한계

* **[아키텍처 패턴](architecture/README.md)**
  * [클린 아키텍처](architecture/clean_architecture.md)
  * [헥사고날 아키텍처](architecture/hexagonal.md)
  * [사가 패턴](architecture/saga_pattern.md)
  * [서버 주도 UI](architecture/server-driven_ui.md)

* **[디자인 패턴](design/README.md)**
  * [싱글톤 패턴](design/singleton.md)
  * [팩토리 패턴](design/factory.md)
  * [옵저버 패턴](design/observer.md)
  * [템플릿 메소드 패턴](design/template_method_pattern.md)

## 패턴 카테고리 비교

```mermaid
graph TD
    A[소프트웨어 패턴] --> B[아키텍처 패턴]
    A --> C[디자인 패턴]
    
    B --> B1["클린 아키텍처"]
    B --> B2["헥사고날 아키텍처"]
    B --> B3["사가 패턴"]
    B --> B4["서버 주도 UI"]
    
    C --> C1["생성 패턴"]
    C --> C2["구조 패턴"]
    C --> C3["행동 패턴"]
    
    C1 --> D1["싱글톤"]
    C1 --> D2["팩토리"]
    C3 --> D3["옵저버"]
    C3 --> D4["템플릿 메소드"]
    
    classDef pattern fill:#e6f7ff,stroke:#333,stroke-width:2px;
    class A,B,C pattern;
```

## 패턴 선택 가이드

* **문제 컨텍스트**: 해결하려는 문제의 특성과 요구사항
* **기존 코드베이스**: 이미 사용 중인 패턴과의 일관성
* **팀 이해도**: 개발팀이 패턴을 이해하고 올바르게 적용할 수 있는지
* **과잉 엔지니어링 방지**: 필요 이상으로 복잡한 패턴은 피하기
* **유지보수성**: 패턴 적용 후의 코드 가독성과 유지보수 용이성 고려

## 학습 경로

1. **패턴 기초 이해**: [패턴 소개](introduction.md)를 통해 기본 개념 학습
2. **패턴 카테고리 파악**: 아키텍처 패턴과 디자인 패턴의 차이점 이해
3. **개별 패턴 학습**: 각 패턴의 구조, 목적, 적용 사례 습득
4. **패턴 적용 연습**: 작은 예제 프로젝트에 다양한 패턴 적용해보기
5. **패턴 조합 활용**: 여러 패턴을 함께 사용하는 방법 습득

## 참고 자료

- "Design Patterns: Elements of Reusable Object-Oriented Software" by Gang of Four
- "Patterns of Enterprise Application Architecture" by Martin Fowler
- "Clean Architecture" by Robert C. Martin
- "Head First Design Patterns" by Eric Freeman & Elisabeth Robson
- [Refactoring Guru - Design Patterns](https://refactoring.guru/design-patterns)