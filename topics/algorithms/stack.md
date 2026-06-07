---
created: 2026-02-02
updated: 2026-02-02
version: 1
understanding: -
---

## **스택 (Stack)**

### **정의**
후입선출(LIFO, Last-In-First-Out) 원칙을 따르는 선형 자료구조.

---

### **왜 필요한가?**
- **되돌리기(Undo)**: 가장 최근 작업부터 취소해야 할 때
- **함수 호출 관리**: 재귀 호출 시 복귀 주소 저장
- **괄호 매칭**: 열린 괄호와 닫힌 괄호 짝 맞추기
- **수식 계산**: 후위 표기법 계산, 중위→후위 변환

---

### **핵심 개념**

#### 구조
```
    ┌───────┐
    │   3   │  ← top (가장 최근에 들어온 것)
    ├───────┤
    │   2   │
    ├───────┤
    │   1   │  ← bottom (가장 먼저 들어온 것)
    └───────┘
```

#### 주요 연산
| 연산 | 설명 | 시간복잡도 |
|------|------|-----------|
| push(item) | top에 요소 추가 | O(1) |
| pop() | top 요소 제거 및 반환 | O(1) |
| peek() / top() | top 요소 조회 (제거 X) | O(1) |
| isEmpty() | 비어있는지 확인 | O(1) |
| size() | 요소 개수 반환 | O(1) |

#### 동작 원리
```
push(1)     push(2)     push(3)     pop()       pop()
┌───┐       ┌───┐       ┌───┐       ┌───┐       ┌───┐
│   │       │   │       │ 3 │ ←     │   │       │   │
├───┤       ├───┤       ├───┤       ├───┤       ├───┤
│   │       │ 2 │ ←     │ 2 │       │ 2 │ ←     │   │
├───┤       ├───┤       ├───┤       ├───┤       ├───┤
│ 1 │ ←     │ 1 │       │ 1 │       │ 1 │       │ 1 │ ←
└───┘       └───┘       └───┘       └───┘       └───┘
                        return 3    return 2
```

---

### **코드 예시**

#### Java - 배열로 직접 구현
```java
public class ArrayStack<T> {
    private Object[] array;
    private int top;
    private int capacity;

    public ArrayStack(int capacity) {
        this.capacity = capacity;
        this.array = new Object[capacity];
        this.top = -1;  // 비어있음을 표시
    }

    public void push(T item) {
        if (top == capacity - 1) {
            throw new StackOverflowError("스택이 가득 참");
        }
        array[++top] = item;
    }

    @SuppressWarnings("unchecked")
    public T pop() {
        if (isEmpty()) {
            throw new EmptyStackException();
        }
        T item = (T) array[top];
        array[top--] = null;  // 메모리 누수 방지
        return item;
    }

    @SuppressWarnings("unchecked")
    public T peek() {
        if (isEmpty()) {
            throw new EmptyStackException();
        }
        return (T) array[top];
    }

    public boolean isEmpty() {
        return top == -1;
    }

    public int size() {
        return top + 1;
    }
}
```

#### Java - 실무에서 사용
```java
import java.util.ArrayDeque;
import java.util.Deque;

// Stack 클래스 대신 Deque 사용 권장
Deque<Integer> stack = new ArrayDeque<>();

stack.push(1);
stack.push(2);
stack.push(3);

System.out.println(stack.peek());  // 3
System.out.println(stack.pop());   // 3
System.out.println(stack.size());  // 2
```

#### Kotlin
```kotlin
val stack = ArrayDeque<Int>()

stack.addLast(1)  // push
stack.addLast(2)
stack.addLast(3)

println(stack.last())      // peek: 3
println(stack.removeLast()) // pop: 3
println(stack.size)        // 2
```

---

### **실무에서는**

#### 1. 브라우저 뒤로가기
```java
Deque<String> history = new ArrayDeque<>();
history.push("google.com");
history.push("github.com");
history.push("stackoverflow.com");

// 뒤로가기 클릭
String current = history.pop();  // stackoverflow.com 떠남
String previous = history.peek(); // github.com으로 이동
```

#### 2. 괄호 유효성 검사 (코딩테스트 단골)
```java
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();

    for (char c : s.toCharArray()) {
        if (c == '(' || c == '{' || c == '[') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) return false;

            char top = stack.pop();
            if (c == ')' && top != '(') return false;
            if (c == '}' && top != '{') return false;
            if (c == ']' && top != '[') return false;
        }
    }

    return stack.isEmpty();
}
```

#### 3. DFS (깊이 우선 탐색)
```java
public void dfs(int start, boolean[] visited, List<List<Integer>> graph) {
    Deque<Integer> stack = new ArrayDeque<>();
    stack.push(start);

    while (!stack.isEmpty()) {
        int node = stack.pop();

        if (visited[node]) continue;
        visited[node] = true;
        System.out.println("방문: " + node);

        for (int neighbor : graph.get(node)) {
            if (!visited[neighbor]) {
                stack.push(neighbor);
            }
        }
    }
}
```

#### 4. JVM 콜 스택
```
main() 호출
    ┌─────────────┐
    │ method3()   │ ← 현재 실행 중
    ├─────────────┤
    │ method2()   │
    ├─────────────┤
    │ method1()   │
    ├─────────────┤
    │ main()      │
    └─────────────┘

method3() 종료 → pop → method2()로 복귀
```

---

### **주의사항**

#### 1. Java Stack 클래스 사용 금지
```java
// Bad - Vector 상속, 동기화 오버헤드, 레거시
Stack<Integer> stack = new Stack<>();

// Good - Deque 인터페이스 사용
Deque<Integer> stack = new ArrayDeque<>();
```
> Java 공식 문서에서도 Deque 사용을 권장함

#### 2. 빈 스택에서 pop/peek 호출
```java
Deque<Integer> stack = new ArrayDeque<>();
// stack.pop();  // NoSuchElementException 발생!

// 안전하게 사용
if (!stack.isEmpty()) {
    stack.pop();
}

// 또는 null 반환 메서드 사용
Integer value = stack.pollLast();  // 비어있으면 null
```

#### 3. 재귀 깊이 초과 (StackOverflowError)
```java
// 재귀가 너무 깊으면 콜 스택 터짐
public int factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}
factorial(100000);  // StackOverflowError!

// 해결: 반복문 또는 꼬리재귀 최적화
```

---

### **정리**
```
- LIFO: 나중에 들어간 게 먼저 나온다
- 모든 연산 O(1): push, pop, peek 모두 상수 시간
- Java에서는 Stack 대신 ArrayDeque 사용
```

---

### **더 알아보기**
- **큐(Queue)**: FIFO, 스택과 반대 개념
- **덱(Deque)**: 양쪽에서 삽입/삭제 가능
- **콜 스택**: 함수 호출 원리, 재귀 이해의 핵심
- **단조 스택(Monotonic Stack)**: 코딩테스트 고급 패턴