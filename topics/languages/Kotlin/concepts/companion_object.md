# Kotlin의 companion object: 패턴과 사용 시점

## companion object가 구현하는 패턴

Kotlin의 companion object는 주로 다음과 같은 디자인 패턴을 구현하는 데 사용됩니다:

1. **정적 멤버 패턴**: Java의 static 멤버와 유사한 기능을 제공합니다.

2. **싱글톤 패턴**: 클래스당 하나의 인스턴스만 존재하는 패턴을 구현합니다.

3. **팩토리 메서드 패턴**: 객체 생성을 캡슐화하는 팩토리 메서드를 구현할 때 사용합니다.

4. **유틸리티 클래스 패턴**: 관련 기능을 그룹화하는 유틸리티 메서드 모음을 제공합니다.

## companion object를 사용하는 시점

### 1. 클래스와 관련된 상수 정의

```kotlin
class ApiService {
    companion object {
        const val BASE_URL = "https://api.example.com"
        const val TIMEOUT_MS = 5000
    }
}

// 사용: ApiService.BASE_URL
```

### 2. 객체 생성을 위한 팩토리 메서드 제공

```kotlin
class User private constructor(val name: String, val email: String) {
    companion object {
        fun createUser(name: String, email: String): User {
            // 유효성 검사 등의 로직 수행
            require(email.contains("@")) { "Invalid email format" }
            return User(name, email)
        }
        
        fun fromJson(json: String): User {
            // JSON에서 사용자 객체 생성 로직
            // ...
            return User("name", "email")
        }
    }
}

// 사용: User.createUser("John", "john@example.com")
```

### 3. 자원 공유 및 재사용

```kotlin
class DateParser {
    fun parseDate(dateString: String): LocalDate {
        return LocalDate.parse(dateString, FORMATTER)
    }
    
    companion object {
        private val FORMATTER = DateTimeFormatter.ofPattern("yyyy-MM-dd")
    }
}
```

### 4. 확장 함수 대상으로 사용

```kotlin
class FileProcessor {
    companion object {}
}

// companion object를 확장
fun FileProcessor.Companion.readTextFile(path: String): String {
    return File(path).readText()
}

// 사용: FileProcessor.readTextFile("data.txt")
```

### 5. 인터페이스 구현

```kotlin
interface JsonParser {
    fun parse(json: String): Any
}

class User(val name: String) {
    companion object : JsonParser {
        override fun parse(json: String): User {
            // JSON 파싱 로직
            return User("John")
        }
    }
}

// 사용: User.parse("{\"name\":\"John\"}")
```

## 사용 시 고려사항

1. **성능 최적화**: 자주 생성되는 객체(DateTimeFormatter, Pattern 등)를 재사용할 때

2. **코드 구조화**: 클래스와 논리적으로 관련된 기능을 그룹화할 때

3. **의존성 주입 용이성**: 테스트에서 모의 객체로 대체하기 쉽게 만들 때

4. **네임스페이스 관리**: 관련 기능을 클래스 네임스페이스 아래 그룹화할 때

companion object는 단순히 Java의 static 대체가 아니라, 더 강력하고 유연한 기능을 제공하는 Kotlin의 고유한 특성입니다. 클래스와 관련된 공유 상태나 동작을 캡슐화하는 데 이상적인
방법입니다.

### 기억해두면 좋은 영어표현

- "Companion objects encapsulate class-level functionality" (companion object는 클래스 수준의 기능을 캡슐화합니다)
- "It's a more powerful alternative to static members in Java" (Java의 정적 멤버에 대한 더 강력한 대안입니다)
- "Use companion objects when you need shared state or behavior across instances" (인스턴스 간에 공유 상태나 동작이 필요할 때 companion
  object를 사용하세요)

### 한글 질문의 영어 표현

원문: "companion object는 어떤 패턴의 일종이고 언제 사용하는거야?"
영어 표현: "What design patterns does a companion object implement, and when should it be used?"