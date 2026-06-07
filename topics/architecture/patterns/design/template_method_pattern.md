<!-- TOC -->
* [디자인 패턴: 템플릿 메서드 패턴 (Template Method Pattern)](#디자인-패턴-템플릿-메서드-패턴-template-method-pattern)
  * [1. 목적 (Intent)](#1-목적-intent)
  * [2. 구조 (Structure)](#2-구조-structure)
  * [3. 작동 방식 (How it works)](#3-작동-방식-how-it-works)
  * [4. 장점 (Advantages)](#4-장점-advantages)
  * [5. 단점 (Disadvantages)](#5-단점-disadvantages)
  * [6. 사용 예시 (Ruby)](#6-사용-예시-ruby)
  * [7. 관련 패턴 (Related Patterns)](#7-관련-패턴-related-patterns)
* [ETC](#etc)
  * [기억해두면 좋은 영어 표현](#기억해두면-좋은-영어-표현)
  * [영어로 질문한다면?](#영어로-질문한다면)
  * [도움되는 정보](#도움되는-정보)
<!-- TOC -->

# 디자인 패턴: 템플릿 메서드 패턴 (Template Method Pattern)

템플릿 메서드 패턴은 **행동 디자인 패턴(Behavioral Design Pattern)** 중 하나로, **알고리즘의 골격(뼈대)을 상위 클래스(추상 클래스)에서 정의하고, 알고리즘의 특정 단계들을 하위 클래스에서 구현**하도록 하는 패턴입니다.
이를 통해 알고리즘의 구조는 유지하면서 특정 단계의 구현 내용을 서브클래스마다 다르게 할 수 있습니다.

## 1. 목적 (Intent)

* 알고리즘의 **구조는 그대로 유지**하면서 **특정 단계의 구현만** 서브클래스에서 변경하거나 확장할 수 있도록 합니다.
* 여러 클래스에서 **공통으로 사용되는 알고리즘의 중복을 방지**하고 코드 재사용성을 높입니다.
* 알고리즘의 **일관된 실행 흐름**을 강제합니다.

## 2. 구조 (Structure)

템플릿 메서드 패턴은 주로 두 가지 요소로 구성됩니다.

* **`AbstractClass` (추상 클래스):**
* **템플릿 메서드 (`templateMethod()`):** 알고리즘의 전체적인 뼈대를 정의하는 메서드입니다. 이 메서드는 final로 선언되어 서브클래스에서 오버라이딩하는 것을 방지하는 경우가 많습니다. 템플릿 메서드는 내부적으로 여러 단계의 메서드(추상 메서드, 훅 메서드 등)를 정해진 순서대로 호출합니다.
* **추상 메서드 (`primitiveOperation1()`, `primitiveOperation2()` 등):** 서브클래스에서 반드시 구현해야 하는 알고리즘의 특정 단계를 나타내는 메서드입니다.
* **훅 메서드 (`hook()` 등):** 서브클래스에서 선택적으로 오버라이딩하여 알고리즘의 특정 부분을 확장하거나 변경할 수 있는 메서드입니다. 기본 구현을 제공하거나 아무 작업도 하지 않을 수 있습니다.

* **`ConcreteClass` (구체 클래스):**
* `AbstractClass`를 상속받아 **추상 메서드를 구체적으로 구현**합니다.
* 필요에 따라 **훅 메서드를 오버라이딩**하여 알고리즘의 동작을 커스터마이징합니다.

```
+-------------------+        +-------------------+
|   AbstractClass   |<>----->|   ConcreteClass   |
+-------------------+        +-------------------+
| # templateMethod()|        | + primitiveOp1()  |
| # primitiveOp1()  |        | + primitiveOp2()  |
| # primitiveOp2()  |        | + hook()          |
| # hook()          |        +-------------------+
+-------------------+
        ^
        | (implements)
        |
+-------------------+
```


## 3. 작동 방식 (How it works)

1. 클라이언트는 `ConcreteClass`의 인스턴스를 생성하지만, 보통 `AbstractClass` 타입으로 참조합니다.
2. 클라이언트는 `AbstractClass`에 정의된 `templateMethod()`를 호출합니다.
3. `templateMethod()`는 정의된 알고리즘 순서에 따라 내부적으로 추상 메서드와 훅 메서드를 호출합니다.
4. 추상 메서드가 호출되면, 실제로는 클라이언트가 사용 중인 `ConcreteClass` 인스턴스에 구현된 메서드가 실행됩니다.
5. 훅 메서드가 호출되면, `ConcreteClass`에서 오버라이딩했다면 해당 구현이, 아니라면 `AbstractClass`의 기본 구현(또는 빈 구현)이 실행됩니다.
6. 결과적으로 클라이언트는 알고리즘의 전체 구조를 변경하지 않으면서도, `ConcreteClass`에 따라 달라지는 세부 구현을 통해 다양한 결과를 얻을 수 있습니다.

## 4. 장점 (Advantages)

* **코드 중복 감소:** 알고리즘의 공통 구조를 상위 클래스에 모아두므로 중복 코드를 줄일 수 있습니다.
* **일관된 알고리즘 구조:** 서브클래스는 정해진 알고리즘 뼈대 안에서 특정 부분만 구현하므로, 전체적인 알고리즘 흐름의 일관성을 유지할 수 있습니다.
* **확장 용이성:** 새로운 기능을 추가해야 할 때, 기존 코드를 수정하는 대신 새로운 `ConcreteClass`를 만들어 추상 메서드를 구현하면 되므로 개방-폐쇄 원칙(OCP)을 따르기 좋습니다.
* **핵심 로직 보호:** 템플릿 메서드를 `final`로 선언하면 서브클래스가 알고리즘의 전체 구조를 임의로 변경하는 것을 막을 수 있습니다.

## 5. 단점 (Disadvantages)

* **클래스 수 증가:** 알고리즘의 각 변형마다 새로운 `ConcreteClass`가 필요할 수 있어 클래스 수가 늘어날 수 있습니다.
* **상속의 제약:** 상속을 기반으로 하므로, 이미 다른 클래스를 상속받고 있는 경우에는 적용하기 어려울 수 있습니다. (언어에 따라 다중 상속 지원 여부)
* **리스코프 치환 원칙(LSP) 위반 가능성:** 서브클래스에서 부모 클래스의 로직(특히 훅 메서드)을 과도하게 변경하거나 예상치 못한 방식으로 오버라이딩하면 LSP를 위반할 수 있습니다.
* **알고리즘 구조의 경직성:** 템플릿 메서드에서 정의된 알고리즘의 순서나 구조 자체를 변경하기는 어렵습니다.

## 6. 사용 예시 (Ruby)

다양한 종류의 보고서를 생성하는 시나리오를 가정해 봅시다. 보고서 생성 과정은 대체로 비슷하지만(데이터 수집 -> 데이터 분석 -> 결과 포맷팅), 각 단계의 구체적인 내용은 보고서 종류마다 다를 수 있습니다.

```ruby
# AbstractClass: 보고서 생성을 위한 템플릿
class Report
  # 템플릿 메서드: 보고서 생성 알고리즘의 뼈대
  def generate
    data = collect_data
    analyzed_data = analyze_data(data)
    formatted_output = format_results(analyzed_data)
    publish_report(formatted_output)
    hook_after_publish # 훅 메서드 호출
  end

  # 추상 메서드: 서브클래스에서 반드시 구현해야 함
  def collect_data
    raise NotImplementedError, "#{self.class} has not implemented method '#{__method__}'"
  end

  def analyze_data(data)
    raise NotImplementedError, "#{self.class} has not implemented method '#{__method__}'"
  end

  def format_results(analyzed_data)
    raise NotImplementedError, "#{self.class} has not implemented method '#{__method__}'"
  end

  # 기본 구현이 있는 메서드 (필요시 오버라이드 가능)
  def publish_report(output)
    puts "--- Report ---"
    puts output
    puts "--------------"
  end

  # 훅 메서드: 서브클래스에서 선택적으로 오버라이드
  def hook_after_publish
    # 기본적으로 아무것도 안 함
  end
end

# ConcreteClass 1: 월별 판매 보고서
class MonthlySalesReport < Report
  def collect_data
    puts "Collecting monthly sales data..."
    # 실제 데이터 수집 로직
    { month: 'April', sales: 10000 }
  end

  def analyze_data(data)
    puts "Analyzing monthly sales data..."
    # 실제 데이터 분석 로직
    "Total sales for #{data[:month]}: $#{data[:sales]}"
  end

  def format_results(analyzed_data)
    puts "Formatting monthly sales report..."
    # 실제 포맷팅 로직
    "** Monthly Sales Report **\n#{analyzed_data}"
  end

  # 훅 메서드 오버라이딩
  def hook_after_publish
    puts "Sending monthly sales report to managers..."
  end
end

# ConcreteClass 2: 사용자 활동 보고서
class UserActivityReport < Report
  def collect_data
    puts "Collecting user activity data..."
    # 실제 데이터 수집 로직
    { logins: 500, posts: 120 }
  end

  def analyze_data(data)
    puts "Analyzing user activity data..."
    # 실제 데이터 분석 로직
    "Login count: #{data[:logins]}, Post count: #{data[:posts]}"
  end

  def format_results(analyzed_data)
    puts "Formatting user activity report..."
    # 실제 포맷팅 로직
    "## User Activity Report ##\n#{analyzed_data}"
  end

  # publish_report 메서드 오버라이딩 (필요하다면)
  # def publish_report(output)
  #   puts "=== User Activity Report ==="
  #   puts output
  #   puts "=========================="
  # end

  # 훅 메서드는 오버라이딩하지 않음 (기본 동작 사용)
end

# 사용 예시
puts "Generating Monthly Sales Report:"
monthly_report = MonthlySalesReport.new
monthly_report.generate

puts "\nGenerating User Activity Report:"
user_report = UserActivityReport.new
user_report.generate
```

## 7. 관련 패턴 (Related Patterns)

* **전략 패턴 (Strategy Pattern):** 알고리즘의 전체 또는 일부를 **객체(전략 객체)** 로 캡슐화하여 동적으로 교체할 수 있게 합니다. 템플릿 메서드는 **상속**을 사용하여 알고리즘의 일부를 변경하는 반면, 전략 패턴은 **구성(Composition)** 을 사용하여 알고리즘 전체를 교체합니다. 알고리즘의 변형이 많거나, 런타임에 알고리즘을 변경해야 하는 경우 전략 패턴이 더 적합할 수 있습니다.
* **팩토리 메서드 패턴 (Factory Method Pattern):** 객체 생성을 서브클래스에 위임하는 패턴입니다. 템플릿 메서드 내에서 팩토리 메서드를 호출하여 필요한 객체를 생성하는 방식으로 함께 사용될 수 있습니다.

템플릿 메서드 패턴은 프레임워크나 라이브러리에서 공통적인 작업 흐름을 제공하고, 사용자가 특정 부분만 커스터마이징하도록 유도할 때 매우 유용하게 사용됩니다.

---

# ETC

## 기억해두면 좋은 영어 표현

* **Template Method:** 템플릿 메서드 (알고리즘의 뼈대를 정의하는 메서드)
* **Abstract Class:** 추상 클래스
* **Concrete Class:** 구체 클래스
* **Primitive Operation:** 기본 연산 (서브클래스에서 구현해야 하는 추상 메서드)
* **Hook Method / Hook Operation:** 훅 메서드 / 훅 연산 (서브클래스에서 선택적으로 오버라이드하는 메서드)
* **Algorithm Skeleton / Structure:** 알고리즘 골격 / 구조
* **Subclass / Derived Class:** 서브클래스 / 파생 클래스
* **Superclass / Base Class:** 슈퍼클래스 / 기반 클래스
* **Override:** 오버라이드 (메서드 재정의)
* **Inheritance:** 상속
* **Composition:** 구성 (객체를 멤버 변수로 포함하는 방식)
* **Behavioral Pattern:** 행동 패턴

## 영어로 질문한다면?

* "Can you explain the Template Method design pattern?"
* "Provide details about the Template Method pattern, including its structure, pros, cons, and an example."
* "Generate Markdown content describing the Template Method pattern and how it differs from the Strategy pattern."

## 도움되는 정보

* **프레임워크의 단골 패턴:** 많은 프레임워크(예: 웹 프레임워크의 요청 처리 과정, 테스트 프레임워크의 테스트 실행 과정)에서 템플릿 메서드 패턴을 사용하여 개발자가 따라야 할 기본적인 작업 흐름을 제공하고, 특정 단계(예: 비즈니스 로직 처리, 테스트 케이스 작성)만 구현하도록 유도합니다. 이 패턴을 이해하면 프레임워크의 동작 방식을 이해하는 데 도움이 됩니다.
* **코드 중복 제거의 강력한 도구:** 여러 클래스에서 비슷한 순서로 작업을 수행하지만 각 단계의 세부 내용만 다른 경우, 템플릿 메서드 패턴은 코드 중복을 효과적으로 제거하고 유지보수성을 높이는 좋은 해결책이 될 수 있습니다.
* **전략 패턴과의 비교 이해:** 템플릿 메서드 패턴과 전략 패턴은 유사한 문제를 해결하지만 접근 방식(상속 vs 구성)이 다릅니다. 두 패턴의 차이점을 명확히 이해하고 상황에 맞게 선택하는 것이 중요합니다. 면접에서도 자주 비교 질문이 나옵니다.
* **SOLID 원칙과의 관계:** 템플릿 메서드 패턴은 OCP(개방-폐쇄 원칙)를 잘 따르도록 도와줄 수 있습니다. 알고리즘 확장이 필요할 때 기존 코드를 수정하는 대신 새로운 서브클래스를 추가하면 되기 때문입니다. 하지만 LSP(리스코프 치환 원칙)를 위반하지 않도록 서브클래스 구현에 주의해야 합니다.
