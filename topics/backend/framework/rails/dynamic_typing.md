<!-- TOC -->

* [동적 타이핑 (Dynamic Typing)](#동적-타이핑-dynamic-typing)
    * [📚 요약](#-요약)
    * [🔍 심층 탐구](#-심층-탐구)
    * [💻 실습 코드](#-실습-코드)
    * [📊 성능/결과 분석 (장단점 요약)](#-성능결과-분석-장단점-요약)
    * [🔗 참고 자료](#-참고-자료)
    * [💡 깨달은 점](#-깨달은-점)

<!-- TOC -->

## 동적 타이핑 (Dynamic Typing)

### 📚 요약

동적 타이핑은 변수의 데이터 타입(자료형)이 **컴파일 시점(Compile Time)**이 아닌, 프로그램이 **실행되는 시점(Runtime)**에 결정되고 변경될 수 있는 방식을 의미합니다. Ruby는 대표적인 동적 타입 언어로, 변수를 선언할 때 타입을 명시할 필요가 없으며, 같은 변수에 다른 타입의 값을 자유롭게 할당할 수 있습니다. 이는 코드 작성의 유연성을 높여주지만, 타입 관련 오류가 실행 중에 발생할 수 있다는
특징이 있습니다.

### 🔍 심층 탐구

1. **동적 타이핑이란? (What is Dynamic Typing?)**
    * **핵심 아이디어:** 변수 자체가 특정 타입을 갖는 것이 아니라, 변수가 가리키는 *값(객체)*이 타입을 갖습니다. 타입 검사는 코드가 실제로 실행될 때 이루어집니다.
    * **타입 명시 불필요:** 변수를 선언하거나 사용할 때 `int myVar`, `String name`처럼 타입을 미리 지정하지 않습니다.
      ```ruby
      # 타입을 선언하지 않음
      message = "Hello"
      count = 100
      ```
    * **런타임 타입 결정:** 변수에 값이 할당되는 순간, 해당 값(객체)의 타입이 그 변수의 현재 타입으로 결정됩니다. Ruby의 모든 값은 객체이며, 객체는 자신의 클래스(타입) 정보를 가지고 있습니다 (`.class` 메소드로 확인 가능).

2. **런타임 타입 변경 (Runtime Type Changeability)**
    * 동적 타이핑의 가장 큰 특징 중 하나는 실행 도중 변수가 다른 타입의 객체를 가리키도록 변경할 수 있다는 점입니다.
      ```ruby
      my_variable = 10
      puts "Current value: #{my_variable}, Type: #{my_variable.class}" #=> Current value: 10, Type: Integer

      my_variable = "Now I'm a string"
      puts "Current value: #{my_variable}, Type: #{my_variable.class}" #=> Current value: Now I'm a string, Type: String

      my_variable = [1, 2, 3]
      puts "Current value: #{my_variable}, Type: #{my_variable.class}" #=> Current value: [1, 2, 3], Type: Array
      ```

3. **정적 타이핑과의 비교 (vs. Static Typing)**
    * **정적 타이핑 (Static Typing):** Java, C++, C#, Go, Swift 등. 변수의 타입이 컴파일 시점에 결정되고, 일반적으로 변경되지 않습니다. 변수 선언 시 타입을 명시해야 합니다.
        * *장점:*
            * **컴파일 시 오류 발견:** 타입 불일치 오류를 실행 전에 잡을 수 있어 안정성이 높습니다.
            * **코드 가독성 및 유지보수성:** 변수의 타입을 명확히 알 수 있어 코드를 이해하기 쉽고, 리팩토링이 용이합니다.
            * **성능 최적화:** 컴파일러가 타입 정보를 활용하여 최적화할 여지가 많습니다.
        * *단점:*
            * **유연성 부족:** 타입 변환이 번거롭거나 제한적일 수 있습니다.
            * **상용구 코드 (Boilerplate):** 타입 선언 등으로 코드가 길어질 수 있습니다.
    * **동적 타이핑 (Dynamic Typing):** Ruby, Python, JavaScript, PHP 등.
        * *장점:*
            * **유연성 및 생산성:** 타입 선언 없이 빠르게 코드를 작성하고 변경할 수 있습니다. 프로토타이핑에 유리합니다.
            * **코드 간결성:** 타입 관련 코드가 줄어듭니다.
            * **메타프로그래밍 용이:** 런타임에 코드 구조를 변경하는 메타프로그래밍 기법을 활용하기 좋습니다.
        * *단점:*
            * **런타임 오류:** 타입 관련 오류 (`TypeError`, `NoMethodError` 등)가 실행 중에 발생할 수 있습니다.
            * **디버깅 어려움:** 오류의 원인이 타입 문제일 경우 추적이 어려울 수 있습니다.
            * **성능:** 런타임 타입 체크 등으로 인해 정적 타입 언어보다 느릴 수 있습니다. (최신 구현에서는 많이 개선됨)

4. **런타임 오류: `NoMethodError`**
    * 동적 타이핑 환경에서 흔히 발생하는 오류 중 하나입니다. 변수가 특정 타입의 객체를 가리킬 것으로 예상했지만, 실제로는 다른 타입의 객체가 할당되어 해당 객체에 없는 메소드를 호출하려고 할 때 발생합니다.
      ```ruby
      def process_data(data)
        # data가 문자열일 것으로 기대하고 upcase 호출
        puts data.upcase
      end

      process_data("hello world") #=> HELLO WORLD (정상 작동)
      # process_data(123)         #=> 런타임 에러 발생! (NoMethodError: undefined method `upcase' for 123:Integer)
      ```
    * 이러한 오류 가능성 때문에 동적 타입 언어에서는 테스트 코드의 중요성이 더욱 강조됩니다.

5. **메타프로그래밍과의 연관성 (Relation to Metaprogramming)**
    * Ruby의 강력한 메타프로그래밍 기능(런타임에 클래스나 메소드를 정의/수정하는 능력)은 동적 타이핑과 밀접하게 관련되어 있습니다. 타입이 런타임에 결정되므로, 실행 중에 코드의 구조 자체를 동적으로 변경하는 것이 자연스럽습니다. Rails의 ActiveRecord 같은 라이브러리는 이러한 특징을 적극 활용합니다.

6. **Rails 개발에서의 영향 (Impact on Rails Development)**
    * **빠른 개발 속도:** 타입 선언 없이 빠르게 모델, 뷰, 컨트롤러를 작성할 수 있습니다.
    * **유연한 코드:** 컨트롤러 액션에서 다양한 타입의 데이터를 뷰로 전달하거나, 콜백 등에서 유연하게 로직을 처리할 수 있습니다.
    * **덕 타이핑 활용:** 동적 타이핑은 덕 타이핑을 쉽게 구현할 수 있는 기반을 제공하여, 코드의 결합도를 낮추고 재사용성을 높이는 데 기여합니다. (예: `render @object`)

### 💻 실습 코드

1. **변수 타입 확인 및 변경**

   ```ruby
   # 변수 선언 (타입 명시 없음)
   item = "Laptop"
   price = 1500.99
   quantity = 2

   puts "Item: #{item} (#{item.class})"       #=> Item: Laptop (String)
   puts "Price: #{price} (#{price.class})"     #=> Price: 1500.99 (Float)
   puts "Quantity: #{quantity} (#{quantity.class})" #=> Quantity: 2 (Integer)

   puts "--- Changing type of 'item' ---"
   item = { name: "Laptop", price: 1500.99 } # Hash 타입으로 변경
   puts "Item: #{item} (#{item.class})"       #=> Item: {:name=>"Laptop", :price=>1500.99} (Hash)
   ```

2. **`NoMethodError` 발생 예시**

   ```ruby
   def calculate_total(price, quantity)
     # price가 숫자 타입일 것으로 기대
     total = price * quantity
     puts "Total price: #{total}"
   rescue TypeError, NoMethodError => e
     puts "Error calculating total: #{e.message}"
     puts "Price type: #{price.class}, Quantity type: #{quantity.class}"
   end

   calculate_total(10.5, 3)   #=> Total price: 31.5 (정상)
   calculate_total("10.5", 3) #=> Error calculating total: String can't be coerced into Integer (TypeError)
                              #=> Price type: String, Quantity type: Integer

   # 만약 quantity가 곱셈(*)을 지원하지 않는 객체라면 NoMethodError 발생 가능
   class MyObject; end
   calculate_total(10.5, MyObject.new) #=> Error calculating total: MyObject can't be coerced into Float (TypeError) 또는 상황에 따라 NoMethodError
                                       #=> Price type: Float, Quantity type: MyObject
   ```

### 📊 성능/결과 분석 (장단점 요약)

* **장점:**
    * **개발 속도 및 생산성 향상:** 타입 선언 등 상용구 코드가 줄어 빠르게 프로토타입을 만들고 개발할 수 있습니다.
    * **높은 유연성:** 코드 변경 및 확장이 용이하며, 덕 타이핑과 같은 유연한 패턴 사용을 촉진합니다.
* **단점:**
    * **런타임 오류 가능성:** 타입 관련 오류가 실행 중에 발생하여 예기치 못한 프로그램 중단으로 이어질 수 있습니다. (테스트로 커버 필요)
    * **코드 이해 및 유지보수 어려움:** 변수의 타입을 추론해야 하므로 코드 가독성이 떨어질 수 있고, 대규모 프로젝트에서 리팩토링이 더 어려울 수 있습니다.
    * **잠재적 성능 저하:** 런타임 타입 체크 등으로 인해 정적 타입 언어보다 성능상 불리할 수 있습니다. (하지만 실제 성능은 구현 및 최적화 수준에 따라 다름)
* **결론:** 동적 타이핑은 개발의 유연성과 속도를 높여주는 강력한 특징이지만, 안정성 측면에서는 트레이드오프가 존재합니다. 따라서 Ruby/Rails 개발자는 이러한 특성을 이해하고, 견고한 테스트와 명확한 코드 작성 관례를 통해 단점을 보완하는 노력이 필요합니다.

### 🔗 참고 자료

* **Ruby `class` method documentation:** [https://ruby-doc.org/core-3.1.2/Object.html#method-i-class](https://ruby-doc.org/core-3.1.2/Object.html#method-i-class) (버전은 사용 환경에 맞게 확인)
* **Wikipedia - Type system (Dynamic typing section):
  ** [https://en.wikipedia.org/wiki/Type_system#Dynamic_type_checking_and_runtime_type_information](https://en.wikipedia.org/wiki/Type_system#Dynamic_type_checking_and_runtime_type_information)
* **(검색 추천)** "Dynamic vs Static Typing", "Ruby Dynamic Typing pros and cons" 관련 글

### 💡 깨달은 점

* 동적 타이핑이 Ruby의 메타프로그래밍이나 Rails의 DSL(Domain Specific Language) 같은 강력한 기능들을 가능하게 하는 배경이라는 점이 흥미롭다.
* 변수에 타입이 있는 게 아니라, 변수가 가리키는 객체(값)에 타입이 있다는 개념이 중요하다.
* 동적 타이핑 때문에 Ruby 코드가 간결해지고 빠르게 작성할 수 있지만, 그만큼 테스트 코드를 꼼꼼하게 짜야 한다는 것을 다시 느꼈다.