`# Java 역사: 초기부터 현재까지

> 임베디드 시스템에서 엔터프라이즈 플랫폼으로의 여정

---

## 1. 초기 역사 (1991-1995): Oak에서 Java로

### 1.1 Green Project - 임베디드 시스템을 위한 탄생

맞습니다! Java는 처음에 **임베디드 디바이스**를 위해 만들어졌습니다. 1991년 Sun Microsystems의 James Gosling, Mike Sheridan, Patrick Naughton이 시작한 **Green Project**가 그 시작이었죠.

- **목표**: TV 셋톱박스, 가전제품 등 임베디드 시스템을 위한 언어
- **초기 이름**: **Oak** (James Gosling의 사무실 밖 떡갈나무에서 유래)
- **핵심 컨셉**: "Write Once, Run Anywhere" (WORA) - 플랫폼 독립성
- **문제점**: 셋톱박스 시장이 아직 성숙하지 않아 상용화 실패

### 1.2 인터넷 혁명과 Java의 재탄생

1994-1995년, 웹 브라우저의 등장과 함께 Java는 새로운 기회를 찾았습니다.

- **1995년 5월 23일**: **Java 1.0** 공식 발표 (SunWorld)
- 브라우저에서 실행되는 **Applet**으로 큰 주목을 받음
- Netscape Navigator에 Java 지원 추가
- 슬로건: "The Network is the Computer"

---

## 2. 초기 성장기 (1996-2003): 엔터프라이즈로의 진입

### 2.1 Java 1.1 (1997) - 기반 다지기

- Inner Classes 도입
- JavaBeans 컴포넌트 모델
- **JDBC** (Java Database Connectivity) - 데이터베이스 접근
- **RMI** (Remote Method Invocation) - 분산 컴퓨팅

### 2.2 Java 2 (J2SE 1.2, 1998) - 게임 체인저

이 버전부터 Java는 본격적으로 엔터프라이즈 시장에 진입했습니다.

- **Collections Framework** - List, Set, Map 인터페이스 도입 (우리가 아는 그 컬렉션!)
- Swing GUI 툴킷 - AWT를 대체하는 강력한 GUI
- JIT (Just-In-Time) 컴파일러 - 성능 대폭 향상
- 플랫폼 분리: **J2SE** (Standard), **J2EE** (Enterprise), **J2ME** (Micro)

### 2.3 Java 1.3-1.4 (2000-2002)

**Java 1.3 (2000 - Kestrel):**
- **HotSpot JVM** - 획기적인 성능 개선
- JNDI (Java Naming and Directory Interface)

**Java 1.4 (2002 - Merlin):**
- assert 키워드
- 정규표현식 (java.util.regex)
- **NIO** (New I/O) - 논블로킹 I/O
- Logging API (java.util.logging)

---

## 3. 현대화의 시작 (2004-2013): 언어의 진화

### 3.1 Java 5 (2004 - Tiger) - 역사적 업데이트

Java 5는 언어 자체를 크게 개선한 획기적인 버전입니다.

- **Generics** - 타입 안전성 (`List<String>` 같은 문법)
- **Enhanced for loop** - `for (String s : list)`
- **Autoboxing/Unboxing** - int ↔ Integer 자동 변환
- **Enum** - 열거형 타입
- **Varargs** - 가변 인자 (`String... args`)
- **Annotations** - @Override, @Deprecated 등 (Spring에서 엄청 쓰죠!)
- **Concurrency Utilities** - java.util.concurrent 패키지

### 3.2 Java 6 (2006 - Mustang)

- Scripting API - JavaScript 엔진 내장 (Rhino)
- JDBC 4.0
- 성능 개선과 안정화에 집중

### 3.3 Java 7 (2011 - Dolphin) - 오랜 기다림 끝에

Java 6 이후 5년 만의 메이저 업데이트였습니다. 이 사이에 Oracle이 Sun을 인수(2010)했죠.

- **Try-with-resources** - 자동 리소스 관리
- **Diamond operator** - `List<String> list = new ArrayList<>();`
- **String in switch** - 문자열 스위치문 지원
- **Binary literals** - `0b1010`
- **Underscores in numeric literals** - `1_000_000`
- **Fork/Join Framework** - 병렬 처리 지원

---

## 4. 함수형 프로그래밍 혁명 (2014): Java 8

### 4.1 Java 8 (2014 - Spider) - 패러다임의 전환

**Java 5 이후 가장 큰 변화!** 함수형 프로그래밍 패러다임을 본격 도입했습니다.

#### 왜 이런 변화가 필요했나?

- **멀티코어 시대** - CPU는 더 이상 단순히 빨라지지 않고, 코어 수가 증가
- **빅데이터 시대** - 대량 데이터를 효율적으로 처리해야 함
- **다른 언어의 영향** - Scala, JavaScript, Haskell 등의 함수형 기능 인기
- **개발자 생산성** - 더 간결하고 읽기 쉬운 코드 작성

#### 주요 기능

- **Lambda Expressions** - `(a, b) -> a + b`
- **Stream API** - 컬렉션 데이터를 선언적으로 처리
- **Optional** - null 안전성
- **Default Methods** - 인터페이스에 구현 메서드 추가 가능
- **Method References** - `String::toUpperCase`
- **Functional Interfaces** - @FunctionalInterface, Function, Predicate, Consumer 등
- **Date/Time API** - java.time 패키지 (LocalDate, LocalDateTime 등)
- **CompletableFuture** - 비동기 프로그래밍

---

## 5. 모던 Java 시대 (2017-현재): 빠른 릴리스 주기

### 5.1 릴리스 전략 변경

2017년부터 Oracle은 릴리스 전략을 대폭 변경했습니다:

- **6개월마다 새 버전 릴리스** (3월, 9월)
- **3년마다 LTS (Long-Term Support) 버전** - 장기 지원
- LTS 버전: **Java 8, 11, 17, 21**

### 5.2 주요 버전별 특징

#### Java 9 (2017)
- **Module System (Project Jigsaw)** - 대규모 애플리케이션 모듈화
- **JShell** - REPL (Read-Eval-Print Loop)
- **Factory Methods for Collections** - `List.of()`, `Set.of()`, `Map.of()`

#### Java 10 (2018)
- **Local Variable Type Inference** - var 키워드 (Kotlin 영향)

#### Java 11 (2018, LTS)
- **HTTP Client API** - 표준 HTTP 클라이언트
- **String 메서드 개선** - `isBlank()`, `lines()`, `strip()`, `repeat()`
- Lambda에서 var 사용 가능

#### Java 12-13 (2019)
- **Switch Expressions (Preview)** - 값을 반환하는 switch
- **Text Blocks (Preview)** - 여러 줄 문자열 (triple quotes)

#### Java 14 (2020)
- **Records (Preview)** - 불변 데이터 클래스 (Kotlin data class와 유사)
- **Pattern Matching for instanceof (Preview)**
- **Helpful NullPointerExceptions** - NPE 메시지 개선

#### Java 15-16 (2020-2021)
- **Text Blocks (최종)**
- **Records (최종)**
- **Pattern Matching for instanceof (최종)**
- **Sealed Classes (Preview)** - 상속 제어 (Kotlin sealed class)

#### Java 17 (2021, LTS) - 현재 권장 버전
- **Sealed Classes (최종)**
- **Pattern Matching for switch (Preview)**
- 강력한 캡슐화 - JDK 내부 API 접근 제한
- macOS/AArch64 지원

#### Java 18-20 (2022-2023)
- **UTF-8 기본 인코딩**
- **Virtual Threads (Preview)** - Project Loom
- Pattern Matching 개선

#### Java 21 (2023, LTS) - 최신 LTS
- **Virtual Threads (최종)** - 경량 쓰레드로 동시성 프로그래밍 혁신
- **Pattern Matching for switch (최종)**
- **Record Patterns** - 패턴 매칭으로 레코드 분해
- **Sequenced Collections** - 순서가 있는 컬렉션 인터페이스
- **String Templates (Preview)** - 문자열 보간

#### Java 22-23 (2024)
- **Unnamed Variables & Patterns** - _ 언더스코어 사용
- **Statements before super()**
- Foreign Function & Memory API 개선

---

## 6. Java 변화의 주요 동인 (Drivers)

### 6.1 패러다임의 영향

- **함수형 프로그래밍** - Lambda, Stream API, Optional
- **불변성 (Immutability)** - Records, Final by default 지향
- **타입 안전성** - Generics, Pattern Matching, Sealed Classes

### 6.2 다른 언어의 영향

- **Kotlin** - var, data class → Records, null 안전성 → Optional
- **Scala** - 함수형 프로그래밍, Pattern Matching
- **Go** - goroutine → Virtual Threads
- **JavaScript/Python** - var, 간결한 문법

### 6.3 기술적 요구사항

- **멀티코어/병렬 처리** - Stream API, Fork/Join, Virtual Threads
- **클라우드/마이크로서비스** - 빠른 시작 시간, 작은 메모리 풋프린트
- **반응형 프로그래밍** - CompletableFuture, Reactive Streams
- **개발자 생산성** - 보일러플레이트 감소, 간결한 문법

---

## 7. 백엔드 개발자 관점에서 본 Java

### 7.1 Spring Framework와의 관계

- **Java 5 Annotations** → Spring의 @Component, @Autowired 등이 가능해짐
- **Java 8 Lambda** → Spring WebFlux, Reactive Programming
- **Java 17** → Spring Boot 3.0 최소 요구사항
- **Java 21 Virtual Threads** → Spring Boot 3.2+에서 활용 가능

### 7.2 헥사고날/클린 아키텍처에서 유용한 기능

- **Records** - 불변 DTO, Value Object 작성에 완벽
- **Sealed Classes** - 도메인 모델의 타입 계층 제어
- **Optional** - null 안전성, 명시적 옵셔널 처리
- **Stream API** - 도메인 로직의 선언적 표현
- **Pattern Matching** - 타입 체크와 캐스팅을 간결하게

---

## 8. Java 버전별 핵심 요약

| 버전 | 연도 | 핵심 기능 |
|------|------|-----------|
| 1.0 | 1996 | JVM, Applet, WORA 개념 |
| 1.1 | 1997 | JDBC, RMI, Inner Classes |
| 1.2 | 1998 | Collections Framework, Swing, JIT |
| 1.3 | 2000 | HotSpot JVM |
| 1.4 | 2002 | assert, 정규표현식, NIO |
| **5** | **2004** | **Generics, Annotations, Enum, Enhanced for, Autoboxing** |
| 6 | 2006 | 성능 개선, Scripting API |
| 7 | 2011 | Try-with-resources, Diamond operator, String in switch |
| **8 (LTS)** | **2014** | **Lambda, Stream API, Optional, Default Methods, Date/Time API** |
| 9 | 2017 | Module System, JShell, Collection Factory Methods |
| 10 | 2018 | var 키워드 |
| **11 (LTS)** | **2018** | **HTTP Client API, String 메서드 개선** |
| 12-16 | 2019-21 | Records, Text Blocks, Pattern Matching, Sealed Classes |
| **17 (LTS)** | **2021** | **Sealed Classes 최종, 강력한 캡슐화** |
| 18-20 | 2022-23 | UTF-8 기본, Virtual Threads (Preview), Pattern Matching 개선 |
| **21 (LTS)** | **2023** | **Virtual Threads, Pattern Matching for switch, Sequenced Collections** |

---

## 9. 결론: Java의 미래

Java는 임베디드 시스템을 위해 태어났지만, 웹 혁명과 함께 엔터프라이즈 시장을 장악했고, 현재는 클라우드 네이티브 시대에 맞춰 진화하고 있습니다.

### 현재 트렌드

- **더 간결한 문법** - 보일러플레이트 감소 (Records, Pattern Matching)
- **성능 최적화** - Virtual Threads, GC 개선
- **타입 안전성** - Sealed Classes, Pattern Matching
- **클라우드 네이티브** - 빠른 시작, 작은 메모리, 컨테이너 최적화

### 백엔드 개발자에게

Java는 여전히 진화 중입니다. Kotlin을 사용하시면서 Java의 발전 방향을 이해하시면, 두 언어의 장점을 모두 활용할 수 있을 거예요. 특히 헥사고날/클린 아키텍처에서는:

- 불변 객체 (Kotlin data class / Java Records)
- 함수형 프로그래밍 (Lambda, Stream)
- 타입 안전성 (Sealed Classes, Pattern Matching)
- null 안전성 (Optional / Kotlin null safety)

이러한 개념들이 왜 생겼는지, 어떻게 발전해왔는지 이해하면 더 나은 설계를 할 수 있습니다!

---

*참고: 이 문서는 2026년 1월 기준으로 작성되었습니다.*
