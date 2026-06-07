<!-- TOC -->
  * [🏭 팩토리 메서드 패턴 (Factory Method Pattern) - 파트 1: 개요 및 구조](#-팩토리-메서드-패턴-factory-method-pattern---파트-1-개요-및-구조)
    * [1. 정의 및 목적](#1-정의-및-목적)
    * [2. 핵심 아이디어](#2-핵심-아이디어)
    * [3. 구조 (Participants)](#3-구조-participants)
    * [📊 구조 다이어그램 (Mermaid)](#-구조-다이어그램-mermaid)
  * [🏭 팩토리 메서드 패턴 (Factory Method Pattern) - 파트 2: Java 코드 예제](#-팩토리-메서드-패턴-factory-method-pattern---파트-2-java-코드-예제)
    * [1. Product (제품) 인터페이스](#1-product-제품-인터페이스)
    * [2. ConcreteProduct (구체적인 제품) 클래스](#2-concreteproduct-구체적인-제품-클래스)
    * [3. Creator (생성자) 추상 클래스](#3-creator-생성자-추상-클래스)
    * [4. ConcreteCreator (구체적인 생성자) 클래스](#4-concretecreator-구체적인-생성자-클래스)
    * [5. Client (클라이언트) 코드](#5-client-클라이언트-코드)
  * [🏭 팩토리 메서드 패턴 (Factory Method Pattern) - 파트 3: 장단점 및 적용](#-팩토리-메서드-패턴-factory-method-pattern---파트-3-장단점-및-적용)
    * [👍 장점 (Advantages)](#-장점-advantages)
    * [👎 단점 (Disadvantages)](#-단점-disadvantages)
    * [✅ 적용 시기 (When to Use)](#-적용-시기-when-to-use)
    * [🔗 다른 패턴과의 관계](#-다른-패턴과의-관계)
    * [📝 최종 정리 (Key Takeaways)](#-최종-정리-key-takeaways)
    * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
    * [영어로 질문한다면?](#영어로-질문한다면)
    * [도움될 만한 정보](#도움될-만한-정보)
<!-- TOC -->

## 🏭 팩토리 메서드 패턴 (Factory Method Pattern) - 파트 1: 개요 및 구조

### 1. 정의 및 목적

**팩토리 메서드 패턴(Factory Method Pattern)**은 객체 지향 디자인 패턴 중 하나로, **객체를 생성하는 인터페이스(메서드)를 정의**하고, **어떤 클래스의 인스턴스를 생성할지에 대한 결정은 서브클래스(자식 클래스)가 내리도록** 하는 패턴입니다. 즉, 인스턴스화 로직을 서브클래스로 "미루는(defer)" 것입니다.

이 패턴의 주요 **목적**은 다음과 같습니다:

*   **객체 생성 코드와 사용 코드의 분리**: 클라이언트 코드가 구체적인 Product 클래스에 직접 의존하지 않고, Creator 클래스의 인터페이스(팩토리 메서드)를 통해 객체를 생성하도록 합니다.
*   **결합도 감소**: Creator와 ConcreteProduct 간의 직접적인 의존성을 제거하여 시스템의 유연성과 확장성을 높입니다.
*   **개방-폐쇄 원칙(OCP) 준수**: 새로운 종류의 Product를 추가해야 할 때, 기존 Creator 코드를 수정하는 대신 새로운 ConcreteCreator를 추가하여 확장할 수 있습니다.

### 2. 핵심 아이디어

*   **생성 위임(Delegation)**: 부모 클래스(Creator)는 객체 생성을 위한 메서드(`factoryMethod`)의 시그니처만 정의하거나 기본 구현을 제공합니다.
*   **서브클래스 결정(Subclass Decision)**: 실제 어떤 구체적인 객체(ConcreteProduct)를 생성할지는 Creator를 상속받는 자식 클래스(ConcreteCreator)가 `factoryMethod`를 오버라이드하여 결정합니다.

### 3. 구조 (Participants)

팩토리 메서드 패턴은 일반적으로 다음 네 가지 주요 구성 요소로 이루어집니다.

1.  **Product (제품)**
   *   팩토리 메서드가 생성할 객체들의 **공통 인터페이스 또는 추상 클래스**입니다.
   *   Creator는 Product 인터페이스 타입으로 객체를 참조합니다.
2.  **ConcreteProduct (구체적인 제품)**
   *   Product 인터페이스를 **구현하는 실제 클래스**들입니다.
   *   `factoryMethod`에 의해 실제로 생성되는 객체입니다.
3.  **Creator (생성자)**
   *   `factoryMethod`를 **선언**하는 추상 클래스 또는 인터페이스입니다. 이 메서드는 Product 타입의 객체를 반환합니다.
   *   Creator는 `factoryMethod`를 호출하여 Product 객체를 생성하고 사용하는 로직(`someOperation`)을 포함할 수 있습니다. (이 경우 템플릿 메서드 패턴과 유사하게 동작)
   *   `factoryMethod`에 대한 기본 구현을 제공할 수도 있습니다.
4.  **ConcreteCreator (구체적인 생성자)**
   *   Creator 클래스를 **상속받아 `factoryMethod`를 오버라이드(구현)**합니다.
   *   특정 ConcreteProduct 객체를 생성하여 반환하는 책임을 집니다.

### 📊 구조 다이어그램 (Mermaid)

```mermaid
classDiagram
    direction LR
    class Client {
        + run(creator: Creator) void
    }
    class Creator {
        <<Abstract>>
        # factoryMethod() : Product
        + someOperation() : void
    }
    class ConcreteCreatorA {
        + factoryMethod() : Product
    }
    class ConcreteCreatorB {
        + factoryMethod() : Product
    }
    class Product {
        <<Interface>>
        + operation() : void
    }
    class ConcreteProductA {
        + operation() : void
    }
    class ConcreteProductB {
        + operation() : void
    }

    Client --> Creator : uses
    Creator <|-- ConcreteCreatorA : extends
    Creator <|-- ConcreteCreatorB : extends
    ConcreteCreatorA ..> ConcreteProductA : creates
    ConcreteCreatorB ..> ConcreteProductB : creates
    Creator -> Product : uses («factoryMethod»)
    Product <|.. ConcreteProductA : implements
    Product <|.. ConcreteProductB : implements
```

**설명:**

*   `Client`는 `Creator`의 인터페이스(`someOperation`)를 사용합니다.
*   `Creator`는 추상 메서드 `factoryMethod()`를 정의하고, 이 메서드를 사용하여 `Product` 객체를 얻습니다.
*   `ConcreteCreatorA`와 `ConcreteCreatorB`는 `Creator`를 상속받아 `factoryMethod()`를 구현하여 각각 `ConcreteProductA`와 `ConcreteProductB`를 생성합니다.
*   `ConcreteProductA`와 `ConcreteProductB`는 `Product` 인터페이스를 구현합니다.

---


---

## 🏭 팩토리 메서드 패턴 (Factory Method Pattern) - 파트 2: Java 코드 예제

간단한 문서(Document) 생성 시스템을 예로 들어 팩토리 메서드 패턴을 구현해 보겠습니다. 사용자는 PDF 문서 또는 Word 문서를 생성할 수 있습니다.

### 1. Product (제품) 인터페이스

먼저, 모든 문서 유형이 구현해야 할 공통 인터페이스를 정의합니다.

```java
// Product Interface
interface Document {
    void open();
    void close();
    void save();
}
```

### 2. ConcreteProduct (구체적인 제품) 클래스

`Document` 인터페이스를 구현하는 구체적인 문서 클래스들을 만듭니다.

```java
// ConcreteProduct A
class PdfDocument implements Document {
    @Override
    public void open() {
        System.out.println("Opening PDF document...");
    }

    @Override
    public void close() {
        System.out.println("Closing PDF document...");
    }

    @Override
    public void save() {
        System.out.println("Saving PDF document...");
    }
}

// ConcreteProduct B
class WordDocument implements Document {
    @Override
    public void open() {
        System.out.println("Opening Word document...");
    }

    @Override
    public void close() {
        System.out.println("Closing Word document...");
    }

    @Override
    public void save() {
        System.out.println("Saving Word document...");
    }
}
```

### 3. Creator (생성자) 추상 클래스

문서 생성을 위한 추상 팩토리 메서드(`createDocument`)를 선언하는 추상 클래스를 정의합니다. 또한, 이 팩토리 메서드를 사용하여 문서를 생성하고 여는 일반적인 로직(`newDocument`)을 포함할 수 있습니다.

```java
// Creator Abstract Class
abstract class DocumentCreator {

    // <<< The Factory Method >>>
    // 서브클래스가 구현해야 할 추상 팩토리 메서드
    public abstract Document createDocument();

    // 팩토리 메서드를 사용하여 Product 객체를 생성하고 사용하는 로직
    public void newDocument() {
        // 팩토리 메서드를 호출하여 특정 문서 객체를 얻음
        Document doc = createDocument();
        // 생성된 문서 객체의 메서드를 사용
        System.out.println("Creator: Document created. Opening the document.");
        doc.open();
    }

    // 다른 공통 로직들도 포함될 수 있음...
    public void closeDocument(Document doc) {
         if (doc != null) {
             System.out.println("Creator: Closing the document.");
             doc.close();
         }
    }
}
```

### 4. ConcreteCreator (구체적인 생성자) 클래스

`DocumentCreator`를 상속받아 `createDocument` 메서드를 구현하여 특정 `ConcreteProduct`를 생성하는 클래스들을 만듭니다.

```java
// ConcreteCreator A
class PdfDocumentCreator extends DocumentCreator {
    // PdfDocument 객체를 생성하도록 factoryMethod를 오버라이드
    @Override
    public Document createDocument() {
        System.out.println("PdfDocumentCreator: Creating a new PdfDocument.");
        return new PdfDocument();
    }
}

// ConcreteCreator B
class WordDocumentCreator extends DocumentCreator {
    // WordDocument 객체를 생성하도록 factoryMethod를 오버라이드
    @Override
    public Document createDocument() {
        System.out.println("WordDocumentCreator: Creating a new WordDocument.");
        return new WordDocument();
    }
}
```

### 5. Client (클라이언트) 코드

클라이언트는 특정 `ConcreteCreator`를 사용하여 `DocumentCreator`의 인터페이스(`newDocument`)를 호출합니다. 클라이언트는 `PdfDocument`나 `WordDocument` 같은 구체적인 클래스를 직접 알 필요가 없습니다.

```java
// Client Code
public class Application {
    private DocumentCreator creator;
    private Document currentDocument; // 생성된 문서를 저장할 변수 추가

    // 애플리케이션 설정(예: 환경 설정, 사용자 입력 등)에 따라
    // 사용할 Creator를 결정하고 설정
    public void initialize(String docType) {
        if ("PDF".equalsIgnoreCase(docType)) {
            this.creator = new PdfDocumentCreator();
            System.out.println("Application: Initialized with PdfDocumentCreator.");
        } else if ("Word".equalsIgnoreCase(docType)) {
            this.creator = new WordDocumentCreator();
            System.out.println("Application: Initialized with WordDocumentCreator.");
        } else {
            throw new IllegalArgumentException("Unknown document type: " + docType);
        }
    }

    // Creator의 인터페이스를 사용
    public void createAndOpenDocument() {
        if (this.creator == null) {
            System.out.println("Application: Please initialize the creator first.");
            return;
        }
        // Creator의 newDocument 메서드는 내부적으로 factory method를 호출
        this.creator.newDocument();
        // 필요하다면 생성된 문서를 저장하여 다른 작업 수행 가능
        // (예제 단순화를 위해 newDocument 내에서만 사용)
    }

     // 생성된 문서를 받아 닫는 예시 메서드
     public void closeCurrentDocument() {
         // 실제 애플리케이션에서는 newDocument에서 반환된 Document 객체를
         // 필드에 저장해두고 사용할 수 있습니다.
         // 여기서는 설명을 위해 Creator의 closeDocument 메서드를 호출하는 예시를 보여줍니다.
         // 실제로는 생성된 Document 객체를 직접 전달해야 합니다.
         System.out.println("Application: Requesting document closure (example).");
         // this.creator.closeDocument(this.currentDocument); // 실제 구현 시
     }


    public static void main(String[] args) {
        Application app = new Application();

        // PDF 생성기로 초기화하고 문서 생성/열기
        app.initialize("PDF");
        app.createAndOpenDocument();
        // app.closeCurrentDocument(); // 필요 시 닫기 로직 호출

        System.out.println("\n---------------------------\n");

        // Word 생성기로 초기화하고 문서 생성/열기
        app.initialize("Word");
        app.createAndOpenDocument();
        // app.closeCurrentDocument(); // 필요 시 닫기 로직 호출
    }
}
```

**실행 결과:**

```
Application: Initialized with PdfDocumentCreator.
Creator: Document created. Opening the document.
PdfDocumentCreator: Creating a new PdfDocument.
Opening PDF document...

---------------------------

Application: Initialized with WordDocumentCreator.
Creator: Document created. Opening the document.
WordDocumentCreator: Creating a new WordDocument.
Opening Word document...
```

**코드 설명:**

*   `Application` 클래스(클라이언트)는 `DocumentCreator` 타입의 `creator` 변수를 가집니다.
*   `initialize` 메서드에서 입력(`docType`)에 따라 적절한 `ConcreteCreator`(`PdfDocumentCreator` 또는 `WordDocumentCreator`)를 생성하여 `creator` 변수에 할당합니다.
*   `createAndOpenDocument` 메서드는 `creator.newDocument()`를 호출합니다. 이때 실제 호출되는 `newDocument`는 동일하지만, 그 내부에서 호출되는 `createDocument()` 팩토리 메서드는 `creator` 변수가 참조하는 실제 객체(`PdfDocumentCreator` 또는 `WordDocumentCreator`)에 따라 달라집니다.
*   결과적으로 클라이언트는 어떤 종류의 문서가 생성되는지 구체적으로 알 필요 없이, `DocumentCreator`의 인터페이스만을 통해 필요한 작업을 수행할 수 있습니다.

---

## 🏭 팩토리 메서드 패턴 (Factory Method Pattern) - 파트 3: 장단점 및 적용

### 👍 장점 (Advantages)

1.  **생성자와 제품 간의 결합도 감소 (Loose Coupling)**:
    *   Creator 클래스는 구체적인 ConcreteProduct 클래스에 대해 알 필요가 없습니다. 오직 Product 인터페이스(또는 추상 클래스)에만 의존합니다.
    *   클라이언트 코드 역시 Creator 인터페이스에만 의존하므로, 새로운 제품이 추가되어도 클라이언트 코드는 변경될 필요가 없습니다.

2.  **단일 책임 원칙 (Single Responsibility Principle - SRP)**:
    *   제품(Product) 생성과 관련된 코드를 한 곳(각 ConcreteCreator의 `factoryMethod`)에 집중시킬 수 있습니다.
    *   Creator 클래스는 제품 생성 방법을 제외한 다른 책임(예: 제품 사용 로직)에 집중할 수 있습니다.

3.  **개방-폐쇄 원칙 (Open/Closed Principle - OCP)**:
    *   새로운 종류의 제품(ConcreteProduct)을 시스템에 추가해야 할 때, 기존의 Creator나 다른 Product 코드를 수정할 필요가 없습니다.
    *   새로운 ConcreteProduct 클래스와 이를 생성하는 새로운 ConcreteCreator 클래스를 추가하기만 하면 시스템을 확장할 수 있습니다.

4.  **유연성 및 확장성**:
    *   서브클래스(ConcreteCreator)는 어떤 구체적인 제품(ConcreteProduct)을 생성할지 자유롭게 결정할 수 있습니다.
    *   팩토리 메서드는 단순히 객체를 생성하는 것 외에도, 객체 재사용(예: 객체 풀링)이나 생성 전후의 추가 로직(로깅, 초기화 등)을 구현하는 데 사용될 수 있습니다.

5.  **코드의 가독성 및 유지보수성 향상**:
    *   객체 생성 로직이 명확하게 분리되어 있어 코드를 이해하고 유지보수하기가 더 쉬워집니다.

### 👎 단점 (Disadvantages)

1.  **클래스 수 증가**:
    *   패턴을 구현하기 위해 Creator 인터페이스/추상 클래스와 다수의 ConcreteCreator 서브클래스를 만들어야 합니다.
    *   제품 종류가 많아질수록 클래스 수가 급격히 늘어나 코드베이스가 복잡해질 수 있습니다. (이는 심플 팩토리와 비교했을 때 더 두드러지는 단점일 수 있습니다.)

2.  **구조의 복잡성**:
    *   단순한 객체 생성의 경우, 팩토리 메서드 패턴을 도입하는 것이 오히려 구조를 불필요하게 복잡하게 만들 수 있습니다. 심플 팩토리나 직접 생성 방식이 더 적합할 수 있습니다.

3.  **Creator 상속 필요**:
    *   팩토리 메서드를 사용하려면 일반적으로 Creator 클래스를 상속받아야 합니다. 기존 클래스 계층 구조에 Creator 역할을 통합하기 어려울 수 있습니다. (Java 8 이후 인터페이스의 default 메서드를 활용하면 일부 완화될 수 있습니다.)

### ✅ 적용 시기 (When to Use)

팩토리 메서드 패턴은 다음과 같은 상황에서 유용하게 사용될 수 있습니다.

1.  **어떤 구체적인 객체를 생성해야 할지 클래스가 미리 알 수 없을 때**:
    *   클래스가 자신이 생성해야 하는 객체의 타입을 예측할 수 없고, 이 결정을 서브클래스나 클라이언트에게 위임하고 싶을 때 사용합니다. (예: 프레임워크 개발 시)

2.  **클래스가 생성할 객체를 서브클래스에서 지정하도록 하고 싶을 때**:
    *   라이브러리나 프레임워크의 일부로 클래스를 제공하면서, 사용자가 특정 부분을 확장하여 자신만의 객체를 생성하도록 허용하고 싶을 때 적합합니다.

3.  **객체 생성 책임을 여러 보조 서브클래스 중 하나에게 위임하고, 어떤 서브클래스가 그 책임을 지는지에 대한 정보를 지역화(localize)하고 싶을 때**:
    *   각 ConcreteCreator가 특정 ConcreteProduct 생성에 대한 지식과 책임을 갖도록 분리할 수 있습니다.

4.  **생성할 객체의 타입이 자주 변경되거나 추가될 가능성이 높을 때**:
    *   OCP를 통해 시스템의 확장성을 확보해야 하는 경우에 유용합니다.

### 🔗 다른 패턴과의 관계

*   **추상 팩토리 패턴 (Abstract Factory Pattern)**:
    *   추상 팩토리는 **관련된 객체들의 군(family)**을 생성하는 인터페이스를 제공하는 데 중점을 둡니다. 예를 들어, GUI 팩토리가 버튼, 텍스트 필드, 창 등 관련된 UI 요소들을 함께 생성하는 경우입니다.
    *   추상 팩토리 패턴은 종종 내부적으로 **팩토리 메서드를 사용하여** 각 개별 제품 객체를 생성합니다. 즉, 추상 팩토리 클래스의 메서드들이 팩토리 메서드 역할을 할 수 있습니다.
    *   팩토리 메서드는 단일 객체 생성에 초점을 맞추는 반면, 추상 팩토리는 여러 종류의 연관된 객체 생성에 초점을 맞춥니다.

*   **템플릿 메서드 패턴 (Template Method Pattern)**:
    *   팩토리 메서드는 종종 **템플릿 메서드 패턴의 일부로 사용**됩니다. Creator 클래스의 어떤 메서드(템플릿 메서드)가 알고리즘의 골격을 정의하고, 그 안에서 객체 생성이 필요한 단계에서 `factoryMethod`를 호출하는 방식입니다. `factoryMethod`는 서브클래스에서 구현되는 '가변 단계(hook)'에 해당합니다. (Java 예제의 `newDocument` 메서드가 템플릿 메서드 역할과 유사합니다.)

*   **심플 팩토리 (Simple Factory)**:
    *   심플 팩토리는 엄밀히 말해 GoF 디자인 패턴은 아니지만, 널리 사용되는 관용구입니다. 객체 생성을 전담하는 별도의 클래스(종종 static 메서드 사용)를 두는 방식입니다.
    *   팩토리 메서드는 **상속**을 통해 객체 생성을 서브클래스에 위임하는 반면, 심플 팩토리는 보통 **조건문**(if/else, switch)을 사용하여 생성할 객체를 결정하고, 클라이언트는 이 팩토리 클래스에 직접 의존합니다.
    *   팩토리 메서드가 OCP 측면에서 더 유연하지만, 구조는 더 복잡할 수 있습니다.

---

### 📝 최종 정리 (Key Takeaways)

*   팩토리 메서드 패턴은 **객체 생성 로직을 서브클래스로 분리**하여 유연성과 확장성을 높이는 생성 패턴입니다.
*   **상속**을 통해 구현되며, Creator는 Product 인터페이스에만 의존하여 **결합도를 낮춥니다**.
*   **OCP**를 잘 지원하여 새로운 제품 유형 추가 시 기존 코드 변경을 최소화합니다.
*   패턴 적용 시 **클래스 수 증가**와 구조 복잡성 증가 가능성을 고려해야 합니다.
*   어떤 객체를 생성할지 **런타임에 서브클래스가 결정**해야 하거나, **프레임워크/라이브러리에서 확장점**을 제공해야 할 때 특히 유용합니다.

---

### 기억해두면 좋은 영어 표현

*   **Defer instantiation to subclasses**: 인스턴스화를 서브클래스에 위임하다
*   **Hook method**: (템플릿 메서드 패턴 등에서) 서브클래스가 재정의할 수 있도록 제공되는 메서드 (팩토리 메서드가 이 역할을 할 수 있음)
*   **Parallel class hierarchies**: 평행 클래스 계층 구조 (Creator 계층과 Product 계층이 함께 확장되는 경향)
*   **Framework**: 프레임워크 (팩토리 메서드가 자주 사용되는 컨텍스트)
*   **Extensibility**: 확장성

### 영어로 질문한다면?

*   "Could you summarize the pros and cons of the Factory Method pattern, and in which specific scenarios is it most beneficial to apply it?"
    *(팩토리 메서드 패턴의 장단점을 요약하고, 어떤 특정 시나리오에서 이 패턴을 적용하는 것이 가장 유익한지 설명해 주시겠어요?)*
*   "How does the Factory Method pattern promote the Open/Closed Principle compared to a Simple Factory?"
    *(팩토리 메서드 패턴은 심플 팩토리에 비해 어떻게 개방-폐쇄 원칙을 더 잘 준수하나요?)*
*   "Can you explain the relationship between the Factory Method pattern and the Template Method pattern with an example?"
    *(팩토리 메서드 패턴과 템플릿 메서드 패턴의 관계를 예시와 함께 설명해 주실 수 있나요?)*

### 도움될 만한 정보

*   **디자인 패턴 이해도**: 많은 기술 면접에서 객체 지향 설계 능력과 디자인 패턴 이해도를 중요하게 평가합니다. 팩토리 메서드, 추상 팩토리, 싱글턴, 전략, 옵저버 등 주요 패턴의 개념, 장단점, 적용 시기를 명확히 설명할 수 있도록 준비하는 것이 좋습니다.
*   **실제 적용 경험**: 면접 시 단순히 패턴을 아는 것을 넘어, 실제 프로젝트에서 특정 패턴을 왜 사용했고 어떤 이점이 있었는지, 혹은 사용하지 않았다면 그 이유는 무엇인지 구체적인 경험을 바탕으로 설명할 수 있으면 좋은 평가를 받을 수 있습니다. "이 문제를 해결하기 위해 팩토리 메서드 패턴을 적용하여 객체 생성 로직을 분리했고, 덕분에 새로운 문서 타입 추가 시 기존 코드 수정 없이 확장할 수 있었습니다." 와 같이 설명할 수 있습니다.
*   **코드 리뷰 및 리팩토링**: 기존 코드에서 디자인 패턴을 적용하여 개선하거나, 잘못 사용된 패턴을 리팩토링한 경험은 문제 해결 능력과 코드 품질에 대한 관심을 보여주는 좋은 사례가 될 수 있습니다.