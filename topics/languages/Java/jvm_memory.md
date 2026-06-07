<!-- TOC -->
* [JVM(Java Virtual Machine) 및 메모리 구조 완벽 가이드](#jvmjava-virtual-machine-및-메모리-구조-완벽-가이드)
  * [1. JVM 개요](#1-jvm-개요)
    * [1.1 정의](#11-정의)
    * [1.2 주요 특징](#12-주요-특징)
    * [1.3 Java 프로그램 실행 과정](#13-java-프로그램-실행-과정)
  * [2. JVM 구조](#2-jvm-구조)
  * [3. JVM 메모리 구조](#3-jvm-메모리-구조)
    * [3.1 Method Area (메서드 영역)](#31-method-area-메서드-영역)
    * [3.2 Heap Area (힙 영역)](#32-heap-area-힙-영역)
    * [3.3 Stack Area (스택 영역)](#33-stack-area-스택-영역)
    * [3.4 PC Register](#34-pc-register)
    * [3.5 Native Method Stack](#35-native-method-stack)
  * [4. 메모리 관리](#4-메모리-관리)
    * [4.1 객체 생명주기](#41-객체-생명주기)
    * [4.2 메모리 누수 방지](#42-메모리-누수-방지)
  * [5. JVM 튜닝](#5-jvm-튜닝)
    * [5.1 메모리 설정](#51-메모리-설정)
    * [5.2 모니터링 및 프로파일링](#52-모니터링-및-프로파일링)
  * [6. 성능 최적화 팁](#6-성능-최적화-팁)
    * [6.1 메모리 효율적 사용](#61-메모리-효율적-사용)
    * [6.2 스레드 관리](#62-스레드-관리)
  * [7. 모범 사례와 주의사항](#7-모범-사례와-주의사항)
    * [7.1 모범 사례](#71-모범-사례)
    * [7.2 주의사항](#72-주의사항)
<!-- TOC -->

# JVM(Java Virtual Machine) 및 메모리 구조 완벽 가이드

## 1. JVM 개요

### 1.1 정의
JVM은 자바 바이트코드를 실행하는 가상 머신으로, Java 프로그램의 실행 환경을 제공하는 추상 컴퓨팅 머신입니다.

### 1.2 주요 특징
- **플랫폼 독립성**: Write Once, Run Anywhere
- **자동 메모리 관리**: Garbage Collection
- **보안**: 샌드박스 보안 모델

### 1.3 Java 프로그램 실행 과정
```java
// 1. Java 소스 코드
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
    }
}

// 2. 컴파일 후 바이트코드 생성 (.class 파일)
// 3. JVM에서 바이트코드 실행
```

## 2. JVM 구조

```
JVM 아키텍처
┌─────────────────────────────────────┐
│           Class Loader             │
├─────────────────────────────────────┤
│         Runtime Data Areas         │
├──────────┬──────────┬──────────────┤
│  Method  │   Heap   │   Stack     │
│   Area   │         │   Areas      │
├──────────┴──────────┴──────────────┤
│         Execution Engine           │
│  ┌────────────┐ ┌───────────────┐  │
│  │ Interpreter│ │   JIT         │  │
│  │           │ │   Compiler    │  │
│  └────────────┘ └───────────────┘  │
└─────────────────────────────────────┘
```

## 3. JVM 메모리 구조

### 3.1 Method Area (메서드 영역)
```java
public class MethodAreaExample {
    // 클래스 변수 (static 변수)
    static int staticVar = 100;
    
    // 상수
    static final String CONSTANT = "This is constant";
    
    // 메서드
    public void method() {
        // 메서드 코드는 메서드 영역에 저장
    }
}
```

특징:
- 클래스 구조 정보 저장
- static 변수 저장
- 모든 스레드가 공유

### 3.2 Heap Area (힙 영역)
```java
public class HeapExample {
    public void createObjects() {
        // 객체는 힙에 생성됨
        ArrayList<String> list = new ArrayList<>();
        String str = new String("Hello");
        
        // 배열도 힙에 생성
        int[] array = new int[1000];
    }
}
```

구조:
```
Heap Memory
├── Young Generation
│   ├── Eden Space
│   └── Survivor Spaces (S0, S1)
└── Old Generation
```

### 3.3 Stack Area (스택 영역)
```java
public class StackExample {
    public void methodA() {
        int localVar = 50;          // 스택에 저장
        Object obj = new Object();   // 참조는 스택에, 객체는 힙에
        methodB();                   // 새로운 스택 프레임 생성
    }
    
    public void methodB() {
        double value = 10.5;        // 새로운 스택 프레임에 저장
    }
}
```

특징:
- 스레드마다 독립적인 스택 영역 할당
- 메서드 호출 시 스택 프레임 생성
- LIFO(Last In First Out) 구조

### 3.4 PC Register
```java
public class PCRegisterExample extends Thread {
    @Override
    public void run() {
        // 각 스레드마다 PC Register가 현재 실행 중인
        // 명령어의 주소를 가리킴
        method1();
        method2();
    }
}
```

### 3.5 Native Method Stack
```java
public class NativeMethodExample {
    // native 메서드 선언
    public native void nativeMethod();
    
    static {
        // native 라이브러리 로드
        System.loadLibrary("NativeLib");
    }
}
```

## 4. 메모리 관리

### 4.1 객체 생명주기
```java
public class ObjectLifecycle {
    public void lifecycle() {
        // 1. 객체 생성 - 힙 영역에 할당
        Object obj = new Object();
        
        // 2. 객체 사용
        obj.toString();
        
        // 3. 객체 제거
        obj = null;  // GC 대상이 됨
    }
}
```

### 4.2 메모리 누수 방지
```java
public class MemoryLeakPrevention {
    private List<Object> cache = new ArrayList<>();
    
    public void preventLeak() {
        // 1. 컬렉션 클리어
        cache.clear();
        
        // 2. 자원 해제
        try (FileInputStream fis = new FileInputStream("file.txt")) {
            // 파일 처리
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

## 5. JVM 튜닝

### 5.1 메모리 설정
```bash
# JVM 메모리 옵션
-Xms<size>        # 초기 힙 크기
-Xmx<size>        # 최대 힙 크기
-XX:MetaspaceSize # Metaspace 초기 크기
-XX:MaxMetaspaceSize # Metaspace 최대 크기
```

### 5.2 모니터링 및 프로파일링
```java
public class MonitoringExample {
    public static void main(String[] args) {
        // JVM 메모리 정보 출력
        Runtime runtime = Runtime.getRuntime();
        System.out.println("Max Memory: " + runtime.maxMemory());
        System.out.println("Total Memory: " + runtime.totalMemory());
        System.out.println("Free Memory: " + runtime.freeMemory());
    }
}
```

## 6. 성능 최적화 팁

### 6.1 메모리 효율적 사용
```java
public class MemoryOptimization {
    // 1. 문자열 처리
    public String efficientStringConcat() {
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 1000; i++) {
            sb.append(i);
        }
        return sb.toString();
    }
    
    // 2. 컬렉션 초기 용량 설정
    List<String> list = new ArrayList<>(1000);
    
    // 3. 불필요한 객체 생성 방지
    private static final String CONSTANT = "constant";
}
```

### 6.2 스레드 관리
```java
public class ThreadManagement {
    // 스레드 풀 사용
    private ExecutorService executor = 
        Executors.newFixedThreadPool(10);
    
    public void processTask(Runnable task) {
        executor.submit(task);
    }
    
    public void cleanup() {
        executor.shutdown();
    }
}
```

## 7. 모범 사례와 주의사항

### 7.1 모범 사례
```java
public class BestPractices {
    // 1. 리소스 해제
    public void resourceHandling() {
        try (BufferedReader reader = 
             new BufferedReader(new FileReader("file.txt"))) {
            // 파일 처리
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
    
    // 2. 적절한 예외 처리
    public void exceptionHandling() {
        try {
            // 비즈니스 로직
        } catch (Exception e) {
            logger.error("Error occurred", e);
            throw new BusinessException("처리 중 오류 발생", e);
        }
    }
}
```

### 7.2 주의사항
```java
public class Precautions {
    // 1. static 사용 주의
    private static List<Object> globalList; // 메모리 누수 가능성
    
    // 2. 순환 참조 주의
    class A {
        B b;
    }
    class B {
        A a;
    }
    
    // 3. 명시적 GC 호출 금지
    public void badPractice() {
        System.gc(); // 사용 금지
    }
}
```
