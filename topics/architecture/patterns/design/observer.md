<!-- TOC -->
  * [👀 옵저버 패턴 (Observer Pattern) - 파트 1: 개요 및 구조](#-옵저버-패턴-observer-pattern---파트-1-개요-및-구조)
    * [1. 정의 및 목적](#1-정의-및-목적)
    * [2. 핵심 아이디어](#2-핵심-아이디어)
    * [3. 구조 (Participants)](#3-구조-participants)
    * [📊 구조 다이어그램 (Mermaid)](#-구조-다이어그램-mermaid)
  * [👀 옵저버 패턴 (Observer Pattern) - 파트 2: Java 코드 예제](#-옵저버-패턴-observer-pattern---파트-2-java-코드-예제)
    * [1. Observer 인터페이스](#1-observer-인터페이스)
    * [2. Subject 인터페이스 (또는 추상 클래스)](#2-subject-인터페이스-또는-추상-클래스)
    * [3. ConcreteSubject 클래스](#3-concretesubject-클래스)
    * [4. ConcreteObserver 클래스](#4-concreteobserver-클래스)
    * [5. Client (클라이언트) 코드](#5-client-클라이언트-코드)
  * [👀 옵저버 패턴 (Observer Pattern) - 파트 3: 장단점 및 고려사항](#-옵저버-패턴-observer-pattern---파트-3-장단점-및-고려사항)
    * [👍 장점 (Advantages)](#-장점-advantages)
    * [👎 단점 (Disadvantages)](#-단점-disadvantages)
    * [🤔 구현 시 고려사항: Push 모델 vs Pull 모델](#-구현-시-고려사항-push-모델-vs-pull-모델)
    * [☕️ Java의 내장 옵저버 지원 (Deprecated)](#-java의-내장-옵저버-지원-deprecated)
    * [📝 최종 정리 (Key Takeaways)](#-최종-정리-key-takeaways)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## 👀 옵저버 패턴 (Observer Pattern) - 파트 1: 개요 및 구조

### 1. 정의 및 목적

**옵저버 패턴(Observer Pattern)**은 객체 지향 디자인 패턴 중 하나로, **한 객체(Subject, 주체)의 상태가 변경되면 그 객체에 의존하는 다른 객체들(Observers, 관찰자)에게 자동으로 알림이 가고 업데이트**되는 방식의 **일대다(one-to-many) 의존성**을 정의하는 패턴입니다. 주로 분산 이벤트 처리 시스템이나 MVC(Model-View-Controller) 아키텍처 등에서 사용됩니다.

이 패턴의 주요 **목적**은 다음과 같습니다:

*   **객체 간의 느슨한 결합(Loose Coupling)**: 주체(Subject)는 자신을 관찰하는 관찰자(Observer)들의 구체적인 클래스를 알 필요 없이, 오직 Observer 인터페이스에만 의존합니다. 마찬가지로 Observer도 Subject의 구체적인 구현을 알 필요가 없습니다.
*   **자동 알림 및 업데이트**: Subject의 상태 변경 시, 의존하는 Observer들에게 별도의 호출 없이 자동으로 변경 내용이 전파됩니다.
*   **동적인 관계 설정**: 런타임에 Observer를 Subject에 등록하거나 제거할 수 있어 유연한 관계 설정이 가능합니다.
*   **개방-폐쇄 원칙(OCP) 지원**: 새로운 종류의 Observer를 추가하더라도 기존 Subject 코드를 수정할 필요가 없습니다.

### 2. 핵심 아이디어

*   **주체(Subject)**: 상태를 가지며, 상태가 변경될 때 관찰자들에게 알리는 역할을 합니다. 관찰자 목록을 유지하고, 관찰자를 등록(`attach`)하거나 제거(`detach`)하는 메서드, 그리고 상태 변경 시 모든 관찰자에게 알리는 메서드(`notify`)를 제공합니다.
*   **관찰자(Observer)**: 주체의 상태 변화를 감지하고 업데이트하기 위한 인터페이스를 정의합니다. 보통 `update` 메서드를 포함하며, 이 메서드는 주체로부터 호출됩니다.
*   **통지(Notification)**: 주체의 상태가 변경되면, 주체는 등록된 모든 관찰자의 `update` 메서드를 호출하여 변경 사실을 알립니다.

### 3. 구조 (Participants)

옵저버 패턴은 일반적으로 다음 네 가지 주요 구성 요소로 이루어집니다.

1.  **Subject (주체)**
    *   Observer들을 알고 관리하는 **인터페이스 또는 추상 클래스**입니다.
    *   Observer를 등록(`attach`)하고 제거(`detach`)하는 메서드를 정의합니다.
    *   상태 변경 시 Observer들에게 알리는 `notify` 메서드를 정의합니다.
2.  **Observer (관찰자)**
    *   Subject의 변경 사항을 통지받을 객체들의 **공통 인터페이스**입니다.
    *   보통 `update` 메서드를 정의하며, Subject는 이 메서드를 호출하여 변경 사항을 전달합니다.
3.  **ConcreteSubject (구체적인 주체)**
    *   Subject 인터페이스를 **구현하는 실제 클래스**입니다.
    *   관심 대상이 되는 상태(state)를 저장하고 관리합니다.
    *   상태가 변경되면 `notify` 메서드를 호출하여 등록된 Observer들에게 알립니다.
    *   `getState` 메서드를 제공하여 Observer가 상태 정보를 가져갈 수 있도록 할 수도 있습니다.
4.  **ConcreteObserver (구체적인 관찰자)**
    *   Observer 인터페이스를 **구현하는 실제 클래스**입니다.
    *   Subject에 대한 참조를 유지할 수 있습니다(상태를 직접 가져오기 위해).
    *   `update` 메서드를 구현하여 Subject로부터 변경 통지를 받았을 때 수행할 작업을 정의합니다. (예: Subject의 상태와 자신의 상태를 동기화)

### 📊 구조 다이어그램 (Mermaid)

```mermaid
classDiagram
    direction LR
    class Subject {
        <<Interface>>
        # observers: List~Observer~
        + attach(observer: Observer) void
        + detach(observer: Observer) void
        + notify() void
    }
    class ConcreteSubject {
        - state: any
        + getState(): any
        + setState(state: any): void
        + attach(observer: Observer) void
        + detach(observer: Observer) void
        + notify() void
    }
    class Observer {
        <<Interface>>
        + update(subject: Subject) void
        // Or: + update(state: any) void
    }
    class ConcreteObserverA {
        - observerState: any
        + update(subject: Subject) void
    }
    class ConcreteObserverB {
        - observerState: any
        + update(subject: Subject) void
    }

    Subject <|.. ConcreteSubject : implements
    Observer <|.. ConcreteObserverA : implements
    Observer <|.. ConcreteObserverB : implements
    ConcreteSubject o--> "*" Observer : knows/maintains
    ConcreteObserverA ..> ConcreteSubject : observes (optional ref)
    ConcreteObserverB ..> ConcreteSubject : observes (optional ref)

```

**설명:**

*   `Subject`는 `Observer` 목록을 관리하고 등록/제거/알림 메서드를 정의합니다.
*   `ConcreteSubject`는 실제 상태(`state`)를 가지고 있으며, 상태 변경 시 `notify()`를 호출합니다. `notify()`는 등록된 모든 `Observer`의 `update()` 메서드를 호출합니다.
*   `Observer`는 `update()` 메서드를 정의합니다.
*   `ConcreteObserverA`와 `ConcreteObserverB`는 `Observer`를 구현하며, `update()` 메서드 내에서 필요한 작업을 수행합니다. (선택적으로 `ConcreteSubject`의 참조를 가질 수 있습니다.)
*   `ConcreteSubject`는 여러 `Observer`를 가질 수 있습니다 (일대다 관계).

---

## 👀 옵저버 패턴 (Observer Pattern) - 파트 2: Java 코드 예제
간단한 뉴스 발행 시스템을 예로 들어 옵저버 패턴을 구현해 보겠습니다. 뉴스 발행사(Subject)가 새로운 뉴스를 발행하면, 구독자(Observer)들에게 자동으로 뉴스가 전달되는 시나리오입니다.

### 1. Observer 인터페이스

먼저, 모든 구독자(관찰자)가 구현해야 할 공통 인터페이스를 정의합니다. `update` 메서드를 통해 주체(Subject)로부터 변경 알림을 받습니다.

```java
import java.util.ArrayList;
import java.util.List;

// Observer Interface
interface NewsChannel {
    void update(String news); // Subject로부터 뉴스를 받아 업데이트
}
```

### 2. Subject 인터페이스 (또는 추상 클래스)

주체가 가져야 할 기본적인 기능(옵저버 등록, 제거, 알림)을 정의합니다. 여기서는 인터페이스로 정의하겠습니다.

```java
// Subject Interface
interface NewsAgencySubject {
    void attach(NewsChannel channel);   // 옵저버(채널) 등록
    void detach(NewsChannel channel);   // 옵저버(채널) 제거
    void notifyObservers();          // 모든 옵저버에게 알림
}
```

### 3. ConcreteSubject 클래스

`NewsAgencySubject` 인터페이스를 구현하는 실제 뉴스 발행사 클래스입니다. 최신 뉴스를 상태로 가지며, 뉴스가 변경될 때 등록된 구독자들에게 알립니다.

```java
// ConcreteSubject
class ConcreteNewsAgency implements NewsAgencySubject {
    private List<NewsChannel> channels = new ArrayList<>(); // 옵저버 목록
    private String latestNews; // 주체의 상태 (최신 뉴스)

    @Override
    public void attach(NewsChannel channel) {
        System.out.println("Attaching observer: " + channel.getClass().getSimpleName());
        this.channels.add(channel);
    }

    @Override
    public void detach(NewsChannel channel) {
        System.out.println("Detaching observer: " + channel.getClass().getSimpleName());
        this.channels.remove(channel);
    }

    @Override
    public void notifyObservers() {
        System.out.println("Notifying observers with news: \"" + this.latestNews + "\"");
        // 등록된 모든 옵저버에게 update() 메서드 호출
        for (NewsChannel channel : this.channels) {
            channel.update(this.latestNews);
        }
    }

    // 새로운 뉴스를 발행하고 옵저버들에게 알리는 메서드
    public void publishNews(String news) {
        System.out.println("\n=== News Agency: Publishing new article ===");
        this.latestNews = news;
        notifyObservers(); // 상태 변경 후 알림
    }

    // (옵션) 옵저버가 직접 상태를 가져갈 수 있도록 getter 제공
    public String getLatestNews() {
        return latestNews;
    }
}
```

*   **수정**: `update` 메서드 시그니처를 변경하여 Subject 참조를 전달하는 대신, 여기서는 간단하게 `notifyObservers`에서 직접 최신 뉴스를 전달하는 방식으로 구현했습니다. (Subject 참조를 전달하고 Observer가 `getState`를 호출하는 방식도 일반적입니다.)

### 4. ConcreteObserver 클래스

`NewsChannel` 인터페이스를 구현하는 구체적인 구독자 클래스들입니다. `update` 메서드를 통해 뉴스를 수신하고 각자의 방식으로 처리합니다.

```java
// ConcreteObserver A
class EmailNewsChannel implements NewsChannel {
    private String channelName;

    public EmailNewsChannel(String name) {
        this.channelName = name;
    }

    @Override
    public void update(String news) {
        System.out.println("[" + channelName + " - Email] Received News: " + news);
        // 실제로는 이메일 발송 로직 등이 들어갈 수 있음
    }
}

// ConcreteObserver B
class SMSNewsChannel implements NewsChannel {
    private String channelName;

    public SMSNewsChannel(String name) {
        this.channelName = name;
    }

    @Override
    public void update(String news) {
        System.out.println("[" + channelName + " - SMS] Received News: " + news);
        // 실제로는 SMS 발송 로직 등이 들어갈 수 있음
    }
}

// ConcreteObserver C
class AppPushChannel implements NewsChannel {
     private String channelName;

     public AppPushChannel(String name) {
         this.channelName = name;
     }

     @Override
     public void update(String news) {
         System.out.println("[" + channelName + " - App Push] Received News: " + news);
         // 실제로는 앱 푸시 알림 로직 등이 들어갈 수 있음
     }
}
```

### 5. Client (클라이언트) 코드

옵저버 패턴을 사용하는 클라이언트 코드입니다. 주체와 관찰자 객체를 생성하고, 관찰자를 주체에 등록한 후, 주체의 상태를 변경하여 알림이 제대로 동작하는지 확인합니다.

```java
// Client Code
public class NewsSubscriptionDemo {
    public static void main(String[] args) {
        // 1. 주체(뉴스 발행사) 생성
        ConcreteNewsAgency newsAgency = new ConcreteNewsAgency();

        // 2. 관찰자(구독 채널) 생성
        NewsChannel emailChannel = new EmailNewsChannel("Tech Updates");
        NewsChannel smsChannel = new SMSNewsChannel("Breaking News Alerts");
        NewsChannel appChannel = new AppPushChannel("Daily Digest");

        // 3. 주체에 관찰자 등록
        newsAgency.attach(emailChannel);
        newsAgency.attach(smsChannel);
        newsAgency.attach(appChannel);

        // 4. 주체의 상태 변경 (새 뉴스 발행) -> 관찰자들에게 알림 전송
        newsAgency.publishNews("Observer Pattern Explained!");

        // 5. 관찰자 중 하나를 제거
        System.out.println("\n=== Detaching SMS Channel ===");
        newsAgency.detach(smsChannel);

        // 6. 다시 주체의 상태 변경 -> 제거된 관찰자는 알림 받지 못함
        newsAgency.publishNews("Design Patterns are Useful!");
    }
}
```

**실행 결과:**

```
Attaching observer: EmailNewsChannel
Attaching observer: SMSNewsChannel
Attaching observer: AppPushChannel

=== News Agency: Publishing new article ===
Notifying observers with news: "Observer Pattern Explained!"
[Tech Updates - Email] Received News: Observer Pattern Explained!
[Breaking News Alerts - SMS] Received News: Observer Pattern Explained!
[Daily Digest - App Push] Received News: Observer Pattern Explained!

=== Detaching SMS Channel ===
Detaching observer: SMSNewsChannel

=== News Agency: Publishing new article ===
Notifying observers with news: "Design Patterns are Useful!"
[Tech Updates - Email] Received News: Design Patterns are Useful!
[Daily Digest - App Push] Received News: Design Patterns are Useful!
```

**코드 설명:**

*   `NewsSubscriptionDemo` 클래스(클라이언트)는 `ConcreteNewsAgency`(주체)와 여러 `NewsChannel` 구현체(관찰자)를 생성합니다.
*   `attach` 메서드를 사용하여 관찰자들을 주체에 등록합니다.
*   `newsAgency.publishNews(...)`가 호출되면, `ConcreteNewsAgency`는 내부적으로 `latestNews` 상태를 업데이트하고 `notifyObservers()`를 호출합니다.
*   `notifyObservers()`는 등록된 모든 `NewsChannel` 객체의 `update()` 메서드를 호출하여 최신 뉴스를 전달합니다.
*   `detach` 메서드로 `smsChannel`을 제거한 후 다시 뉴스를 발행하면, `smsChannel`의 `update()`는 더 이상 호출되지 않는 것을 확인할 수 있습니다.

---

## 👀 옵저버 패턴 (Observer Pattern) - 파트 3: 장단점 및 고려사항

### 👍 장점 (Advantages)

1.  **느슨한 결합 (Loose Coupling)**:
    *   **Subject와 Observer 간의 결합도 감소**: Subject는 Observer의 구체적인 클래스를 알 필요 없이 `Observer` 인터페이스에만 의존합니다. Observer 역시 Subject의 구체적인 구현을 알 필요가 없습니다 (Pull 모델에서는 알아야 할 수도 있음).
    *   이는 각 부분을 독립적으로 수정하고 재사용하기 쉽게 만듭니다.

2.  **브로드캐스트 통신 (Broadcast Communication)**:
    *   Subject는 자신의 상태 변경을 관심 있는 모든 Observer에게 한 번에 알릴 수 있습니다. 일대다(one-to-many) 관계를 효과적으로 관리합니다.

3.  **동적 관계 설정 (Dynamic Relationships)**:
    *   런타임에 Observer를 Subject에 자유롭게 추가하거나 제거할 수 있습니다. 이는 시스템의 유연성을 높여줍니다.

4.  **개방-폐쇄 원칙 (Open/Closed Principle - OCP)**:
    *   새로운 종류의 Observer를 추가해야 할 때, 기존 Subject나 다른 Observer 코드를 수정할 필요 없이 새로운 Observer 클래스를 구현하고 등록하기만 하면 됩니다. 시스템 확장이 용이합니다.

### 👎 단점 (Disadvantages)

1.  **예상치 못한 업데이트 (Unexpected Updates)**:
    *   Observer는 Subject의 상태 변경 시점을 정확히 알지 못하며, 연속적인 변경이 발생하면 여러 번의 업데이트가 발생할 수 있습니다.
    *   어떤 Observer가 먼저 알림을 받을지에 대한 순서가 보장되지 않는 경우가 많습니다. 순서가 중요하다면 추가적인 메커니즘이 필요합니다.

2.  **성능 문제 발생 가능성 (Potential Performance Issues)**:
    *   Observer가 많거나, `update` 메서드의 로직이 복잡한 경우, Subject의 상태 변경 시 모든 Observer에게 알리는 과정에서 성능 저하가 발생할 수 있습니다.
    *   특히 동기식(Synchronous)으로 알림을 처리하면 Subject의 작업이 지연될 수 있습니다. 비동기(Asynchronous) 처리나 이벤트 큐 등을 고려할 수 있습니다.

3.  **메모리 누수 위험 (Potential Memory Leaks)**:
    *   Observer가 더 이상 필요하지 않을 때 Subject에서 명시적으로 `detach`하지 않으면, Subject가 Observer 객체에 대한 참조를 계속 유지하여 가비지 컬렉션(GC) 대상에서 제외될 수 있습니다. 이는 메모리 누수로 이어질 수 있습니다. (WeakReference 등을 활용하여 완화할 수 있습니다.)

4.  **디버깅의 어려움**:
    *   느슨한 결합과 동적인 관계로 인해, 특정 상태 변경이 어떤 Observer들에게 영향을 미치고 어떤 순서로 동작하는지 추적하기 어려울 수 있습니다.

### 🤔 구현 시 고려사항: Push 모델 vs Pull 모델

Subject가 Observer에게 변경 사항을 알릴 때 데이터를 전달하는 방식에 따라 크게 Push 모델과 Pull 모델로 나눌 수 있습니다.

1.  **Push 모델 (밀어주기 방식)**:
    *   **동작**: Subject가 `notify` 시점에 변경된 상태 정보나 필요한 데이터를 **직접** Observer의 `update` 메서드 파라미터로 전달합니다. (앞선 Java 예제가 이 방식에 해당)
    *   **`update` 메서드 시그니처 예시**: `void update(String news)` 또는 `void update(StateObject state)`
    *   **장점**: Observer는 필요한 정보를 받기 위해 Subject를 다시 호출할 필요가 없어 간단합니다. Subject가 전달할 데이터를 결정합니다.
    *   **단점**: Subject는 모든 Observer에게 필요할 수 있는 모든 데이터를 보내야 할 수 있으며, 특정 Observer에게는 불필요한 데이터까지 전달될 수 있습니다. `Observer` 인터페이스가 특정 데이터 타입에 의존하게 될 수 있습니다.

2.  **Pull 모델 (가져가기 방식)**:
    *   **동작**: Subject는 `notify` 시점에 변경이 발생했다는 **사실만** 알리고, Observer는 알림을 받으면 **스스로** Subject의 `getState`와 같은 메서드를 호출하여 필요한 데이터를 가져옵니다.
    *   **`update` 메서드 시그니처 예시**: `void update(Subject subject)` 또는 단순히 `void update()` (Observer가 Subject 참조를 미리 알고 있을 경우)
    *   **장점**: Observer는 자신이 필요한 데이터만 선택적으로 가져올 수 있습니다. Subject는 Observer가 무엇을 필요로 하는지 신경 쓸 필요가 없습니다. `Observer` 인터페이스가 특정 데이터 타입에 덜 의존적일 수 있습니다.
    *   **단점**: Observer는 필요한 데이터를 가져오기 위해 Subject에 대한 참조를 알아야 하고, 추가적인 메서드 호출이 필요합니다. Subject는 `getState`와 같은 데이터 접근 메서드를 제공해야 합니다. Subject의 상태가 `notify` 호출 시점과 `getState` 호출 시점 사이에 변경될 가능성도 고려해야 합니다.

**선택 기준**:

*   Observer들이 대부분 동일한 데이터를 필요로 하고 데이터 양이 많지 않다면 **Push 모델**이 간단할 수 있습니다.
*   Observer마다 필요한 데이터가 다르거나, 데이터 양이 많거나, Observer가 스스로 필요한 시점에 데이터를 가져가는 것이 더 효율적이라면 **Pull 모델**이 적합할 수 있습니다.
*   두 방식을 혼합하여 사용할 수도 있습니다 (예: 기본적인 변경 정보는 Push로, 상세 정보는 Pull로).

### ☕️ Java의 내장 옵저버 지원 (Deprecated)

Java는 초기에 `java.util.Observable` 클래스와 `java.util.Observer` 인터페이스를 통해 옵저버 패턴을 기본적으로 지원했습니다.

*   `Observable`: Subject 역할의 클래스. `addObserver()`, `deleteObserver()`, `notifyObservers()`, `setChanged()`, `hasChanged()` 등의 메서드를 제공.
*   `Observer`: Observer 역할의 인터페이스. `update(Observable o, Object arg)` 메서드를 정의.

**하지만 `java.util.Observable`과 `java.util.Observer`는 Java 9부터 deprecated 되었으며, 사용이 권장되지 않습니다.**

**주요 문제점:**

1.  **클래스 상속 강제**: `Observable`은 클래스이므로, Subject 역할을 하려는 클래스는 `Observable`을 **상속**해야 합니다. 이는 Java의 단일 상속 제한 때문에 유연성을 떨어뜨립니다 (이미 다른 클래스를 상속 중이면 사용 불가).
2.  **`setChanged()`의 강제성**: `notifyObservers()`를 호출해도 실제로 알림이 가려면 그전에 `setChanged()` 메서드를 호출하여 '변경됨' 상태로 만들어야 합니다. 이 부분을 잊기 쉬워 버그의 원인이 될 수 있습니다.
3.  **스레드 안전성 부족**: `Observable` 클래스의 메서드들이 동기화(synchronized)되어 있긴 하지만, 완전한 스레드 안전성을 보장하지 못하는 경우가 있습니다.
4.  **유연성 부족**: 데이터 전달 방식(Push/Pull) 등을 커스터마이징하기 어렵습니다.

**대안**:

*   **직접 구현**: 앞선 예제처럼 인터페이스 기반으로 직접 구현하는 것이 가장 유연합니다.
*   **`java.beans.PropertyChangeListener`**: Java Beans 스펙의 일부로, 속성(property) 변경을 감지하는 표준적인 옵저버 메커니즘을 제공합니다. GUI 프로그래밍 등에서 많이 사용됩니다.
*   **라이브러리 활용**: RxJava, Project Reactor, Guava EventBus 등 이벤트 처리 및 반응형 프로그래밍 라이브러리들은 더 강력하고 유연한 옵저버/이벤트 기반 메커니즘을 제공합니다.

---

### 📝 최종 정리 (Key Takeaways)

*   옵저버 패턴은 **Subject의 상태 변경을 의존하는 Observer들에게 자동으로 알리는** 일대다 의존성 패턴입니다.
*   **느슨한 결합**, **자동 알림**, **동적 관계 설정**이 주요 장점입니다.
*   **예상치 못한 업데이트**, **성능 문제**, **메모리 누수** 가능성이 단점입니다.
*   데이터 전달 방식에 따라 **Push 모델**과 **Pull 모델** 중 선택하거나 조합하여 구현할 수 있습니다.
*   Java의 내장 `Observable`/`Observer`는 **deprecated**되었으므로 직접 구현하거나 다른 메커니즘(예: `PropertyChangeListener`, 라이브러리) 사용을 권장합니다.

옵저버 패턴은 GUI 이벤트 처리, 모델-뷰 동기화, 실시간 데이터 스트리밍 등 다양한 분야에서 활용되는 중요한 패턴입니다.

---

### 기억해두면 좋은 영어 표현

*   **Loose Coupling**: 느슨한 결합
*   **One-to-many dependency**: 일대다 의존성
*   **State change**: 상태 변경
*   **Notification / Update**: 알림 / 업데이트
*   **Register / Deregister (or Attach / Detach)**: 등록 / 등록 해제
*   **Push Model vs. Pull Model**: 푸시 모델 대 풀 모델
*   **Memory Leak**: 메모리 누수
*   **Deprecated**: 사용되지 않는, 비권장되는

### 영어로 질문한다면?

*   "Could you explain the difference between the Push and Pull models in the Observer pattern and the trade-offs of each?"
    *(옵저버 패턴에서 푸시 모델과 풀 모델의 차이점과 각각의 장단점을 설명해 주시겠어요?)*
*   "What are the potential drawbacks of using the Observer pattern, especially regarding performance and memory management?"
    *(옵저버 패턴 사용 시 발생할 수 있는 잠재적인 단점, 특히 성능 및 메모리 관리 측면에서 어떤 것들이 있나요?)*
*   "Why is Java's built-in `java.util.Observable` class deprecated, and what are the recommended alternatives?"
    *(Java의 내장 `java.util.Observable` 클래스가 왜 deprecated되었고, 권장되는 대안은 무엇인가요?)*

### 도움될 만한 정보

*   **이벤트 기반 아키텍처(EDA) 이해**: 옵저버 패턴은 이벤트 기반 아키텍처의 기본적인 형태 중 하나입니다. Kafka, RabbitMQ와 같은 메시지 큐 시스템이나 MSA(마이크로서비스 아키텍처)에서의 비동기 통신 방식을 이해하는 데 도움이 됩니다. 이러한 시스템들은 더 복잡하고 확장성 있는 옵저버 패턴의 변형으로 볼 수 있습니다.
*   **반응형 프로그래밍 (Reactive Programming)**: RxJava, Reactor, JavaScript의 RxJS 등 반응형 프로그래밍 라이브러리들은 옵저버 패턴을 핵심 개념으로 사용하며, 데이터 스트림을 관찰하고 비동기적으로 처리하는 강력한 기능을 제공합니다. 이러한 기술 스택에 관심이 있다면 옵저버 패턴의 원리를 깊이 이해하는 것이 중요합니다.
*   **라이브러리/프레임워크 내부 동작 이해**: 많은 프레임워크(예: Spring의 ApplicationEventPublisher, JavaScript의 addEventListener)는 내부적으로 옵저버 패턴 또는 유사한 이벤트 리스너 메커니즘을 사용합니다. 패턴을 이해하면 이러한 도구들을 더 효과적으로 활용하고 문제를 해결하는 데 도움이 됩니다.