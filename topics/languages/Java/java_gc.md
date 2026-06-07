<!-- TOC -->
* [Java Garbage Collection (GC) 완벽 가이드](#java-garbage-collection-gc-완벽-가이드)
  * [1. GC의 정의와 특징](#1-gc의-정의와-특징)
    * [1.1 정의](#11-정의)
    * [1.2 주요 특징](#12-주요-특징)
  * [2. Heap 메모리 구조](#2-heap-메모리-구조)
    * [2.1 전체 구조](#21-전체-구조)
    * [2.2 Young Generation](#22-young-generation)
    * [2.3 Old Generation](#23-old-generation)
  * [3. GC 동작 방식](#3-gc-동작-방식)
    * [3.1 Mark-Sweep-Compact](#31-mark-sweep-compact)
    * [3.2 GC 과정](#32-gc-과정)
  * [4. GC 종류와 특징](#4-gc-종류와-특징)
    * [4.1 Serial GC](#41-serial-gc)
    * [4.2 Parallel GC](#42-parallel-gc)
    * [4.3 G1 GC (Garbage First)](#43-g1-gc-garbage-first)
  * [5. GC 튜닝과 모니터링](#5-gc-튜닝과-모니터링)
    * [5.1 GC 로깅 활성화](#51-gc-로깅-활성화)
    * [5.2 메모리 설정](#52-메모리-설정)
  * [6. 최적화 전략과 모범 사례](#6-최적화-전략과-모범-사례)
    * [6.1 객체 생성 최소화](#61-객체-생성-최소화)
    * [6.2 메모리 누수 방지](#62-메모리-누수-방지)
    * [6.3 안티패턴 피하기](#63-안티패턴-피하기)
  * [7. 실무 팁](#7-실무-팁)
<!-- TOC -->

# Java Garbage Collection (GC) 완벽 가이드

## 1. GC의 정의와 특징

### 1.1 정의
자바 가비지 컬렉션은 JVM이 사용하지 않는 객체를 자동으로 메모리에서 제거하여 메모리 누수를 방지하고, 메모리 관리를 자동화하는 기능입니다.

### 1.2 주요 특징
- **자동 메모리 관리**: 프로그래머가 명시적으로 메모리를 해제하지 않아도 JVM이 자동으로 관리
- **GC 알고리즘**: 다양한 가비지 컬렉션 알고리즘을 사용하여 성능 최적화
- **Stop-the-World**: GC 실행 시 애플리케이션 실행이 잠시 중단되는 현상 발생

## 2. Heap 메모리 구조

### 2.1 전체 구조
```
Heap Memory 구조
┌────────────────────────────────────┐
│           Heap Memory             │
├────────────────┬─────────────────┤
│ Young Generation│  Old Generation │
├────────┬────────┤                │
│  Eden  │Survivor│                │
│        │ S0│ S1 │                │
└────────┴────────┴────────────────┘
```

### 2.2 Young Generation
```java
public class YoungGenExample {
    public void createTemporaryObjects() {
        for (int i = 0; i < 1000; i++) {
            // Eden 영역에 생성되는 임시 객체들
            Object temp = new Object();
        }
    } // 메서드 종료 후 대부분의 객체는 GC 대상이 됨
}
```

1. **Eden Space**
    - 새로운 객체들이 최초로 할당되는 공간
    - Minor GC 발생 시 살아남은 객체는 Survivor 영역으로 이동

2. **Survivor Spaces (S0, S1)**
    - Eden에서 살아남은 객체들이 이동하는 공간
    - From과 To 영역을 번갈아가며 사용
    - 여러 번의 GC 후에도 살아남은 객체는 Old Generation으로 이동

### 2.3 Old Generation
- Young Generation에서 오래 살아남은 객체들이 이동
- Major GC(Full GC) 대상
- Young Generation보다 크기가 더 큼

## 3. GC 동작 방식

### 3.1 Mark-Sweep-Compact
```java
public class GCExample {
    private static class Node {
        Node next;
        Object data;
    }

    public static void main(String[] args) {
        // 1. Marking Phase
        Node root = new Node();
        root.next = new Node();  // 연결된 객체는 마킹됨
        
        // 2. Sweeping Phase
        Node temp = new Node();  // 참조되지 않는 객체는 제거 대상
        temp = null;  // 이 객체는 GC 대상이 됨
    }
}
```

### 3.2 GC 과정
1. **Marking**: 모든 객체를 검사하여 사용 중인 객체를 마킹
2. **Normal Deletion (Sweeping)**: 마킹되지 않은 객체를 제거
3. **Compaction**: 메모리 단편화를 방지하기 위해 남아 있는 객체를 한쪽으로 이동

## 4. GC 종류와 특징

### 4.1 Serial GC
```bash
# Serial GC 사용
java -XX:+UseSerialGC -jar application.jar
```
- 단일 스레드로 GC 수행
- 적은 메모리와 CPU 코어가 적을 때 적합

### 4.2 Parallel GC
```bash
# Parallel GC 사용
java -XX:+UseParallelGC 
     -XX:ParallelGCThreads=4 
     -jar application.jar
```
- 다중 스레드로 GC 수행
- 대규모 데이터 처리에 적합

### 4.3 G1 GC (Garbage First)
```bash
# G1 GC 사용
java -XX:+UseG1GC 
     -XX:MaxGCPauseMillis=200 
     -jar application.jar
```
- 힙을 여러 영역으로 나누어 관리
- 대용량 메모리에 적합

## 5. GC 튜닝과 모니터링

### 5.1 GC 로깅 활성화
```bash
java -verbose:gc 
     -Xloggc:gc.log 
     -XX:+PrintGCDetails 
     -XX:+PrintGCDateStamps 
     -jar application.jar
```

### 5.2 메모리 설정
```bash
# 힙 크기 설정
-Xms4g                  # 초기 힙 크기
-Xmx4g                  # 최대 힙 크기

# GC 정책 설정
-XX:NewRatio=2         # Old:Young 비율 2:1
-XX:SurvivorRatio=8    # Eden:Survivor 비율 8:1
```

## 6. 최적화 전략과 모범 사례

### 6.1 객체 생성 최소화
```java
public class ObjectCreationOptimization {
    // String 객체 생성 최소화
    private static final String CONSTANT = "constant";  // 문자열 풀 사용
    
    public void optimize() {
        // StringBuilder 사용으로 String 객체 생성 최소화
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 1000; i++) {
            sb.append(i);
        }
        String result = sb.toString();
    }
}
```

### 6.2 메모리 누수 방지
```java
public class MemoryLeakPrevention {
    private static final Map<String, Object> cache = new WeakHashMap<>();
    
    public void preventMemoryLeak() {
        // WeakHashMap 사용으로 캐시된 객체가 더 이상 참조되지 않으면 GC 대상이 됨
        cache.put("key", new Object());
        
        // try-with-resources 사용으로 자원 자동 해제
        try (FileInputStream fis = new FileInputStream("file.txt")) {
            // 파일 처리
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### 6.3 안티패턴 피하기
```java
public class GCAntiPatterns {
    // 안티패턴 1: 불필요한 객체 생성
    public String badPractice() {
        String result = "";
        for (int i = 0; i < 1000; i++) {
            result += i;  // 매번 새로운 String 객체 생성
        }
        return result;
    }
    
    // 안티패턴 2: 명시적 GC 호출
    public void forcedGC() {
        System.gc();  // 피해야 할 practice
    }
    
    // 안티패턴 3: 무제한 캐시
    private static final Map<String, Object> unboundedCache = 
        new HashMap<>();  // 메모리 누수 위험
}
```

## 7. 실무 팁

1. **적절한 힙 크기 설정**
    - 애플리케이션 특성에 맞는 적절한 초기/최대 힙 크기 설정
    - 너무 크거나 작은 힙 크기는 성능 저하 초래

2. **GC 모니터링**
    - GC 로그 분석을 통한 메모리 사용 패턴 파악
    - 주기적인 성능 모니터링 수행

3. **객체 생명주기 관리**
    - 불필요한 객체 참조 제거
    - 적절한 범위(scope) 사용

4. **컬렉션 사용 최적화**
    - 적절한 초기 용량 설정
    - 사용하지 않는 객체 참조 제거

GC는 Java의 중요한 메모리 관리 메커니즘이며, 적절한 이해와 튜닝을 통해 애플리케이션의 성능을 최적화할 수 있습니다. 