## 📚 스택 (Stack)

스택은 **마지막에 들어온 데이터가 가장 먼저 나가는 (Last-In, First-Out, LIFO)** 특징을 가지는 선형 자료구조입니다. 마치 접시를 쌓아 올리고, 사용할 때는 가장 위에 있는 접시부터 꺼내는 모습과 유사합니다. 
데이터의 삽입(Push)과 삭제(Pop)가 한쪽 끝, 즉 **탑(Top)** 에서만 이루어집니다.

### 핵심 개념

* **LIFO (Last-In, First-Out):** 가장 나중에 삽입된 데이터가 가장 먼저 제거되는 원칙입니다.
* **Top:** 스택의 가장 위에 있는 데이터(가장 마지막에 삽입된 데이터)를 가리키는 위치 또는 그 데이터 자체를 의미합니다. 모든 삽입과 삭제는 Top에서 발생합니다.
* **Push:** 스택의 Top에 새로운 데이터를 추가하는 연산입니다.
* **Pop:** 스택의 Top에서 데이터를 제거하고 반환하는 연산입니다.
* **Peek (또는 Top):** 스택의 Top에 있는 데이터를 제거하지 않고 확인(조회)하는 연산입니다.

### 특징

1. **LIFO 구조:** 데이터 접근 순서가 정해져 있습니다.
2. **단방향 입출력:** 데이터의 삽입과 삭제가 오직 Top에서만 가능합니다.
3. **접근 제한:** Top을 통하지 않고는 스택 중간의 데이터에 직접 접근하거나 수정할 수 없습니다.

### 기본 연산 및 시간 복잡도

스택은 일반적으로 배열(또는 동적 배열)이나 연결 리스트를 사용하여 구현됩니다. 어떤 구현 방식을 사용하든 주요 연산의 시간 복잡도는 매우 효율적입니다.

| 연산           | 설명                      | 시간 복잡도  | 비고                                                        |
|:-------------|:------------------------|:--------|:----------------------------------------------------------|
| **Push**     | 스택의 Top에 데이터 삽입         | \[O(1)] | 배열/리스트 기반 시 공간 부족하면 재할당 비용(\[O(N)]) 발생 가능 (분할 상환 \[O(1)]) |
| **Pop**      | 스택의 Top에서 데이터 삭제 및 반환   | \[O(1)] |                                                           |
| **Peek/Top** | 스택의 Top 데이터 확인 (삭제 안 함) | \[O(1)] |                                                           |
| **isEmpty**  | 스택이 비어 있는지 확인           | \[O(1)] |                                                           |
| **Size**     | 스택에 저장된 데이터 개수 확인       | \[O(1)] |                                                           |

* 배열 기반 동적 배열(예: Python 리스트) 사용 시, `append` (Push)와 `pop` (Pop) 연산은 분할 상환 분석(Amortized Analysis)을 통해 평균적으로 \[O(1)]입니다.

### 구현 방법

1. **배열 (Array) 또는 동적 배열 (Dynamic Array, 예: Python `list`):**
    * **장점:** 구현이 간단하고, 데이터가 메모리에 연속적으로 저장되어 캐시 효율성이 좋을 수 있습니다. Python `list`는 동적 크기 조절도 지원합니다.
    * **단점:** 정적 배열은 크기가 고정되고, 동적 배열은 크기 재할당 시 오버헤드가 발생할 수 있습니다.
2. **연결 리스트 (Linked List):**
    * **장점:** 크기 제한이 없고, 삽입/삭제 연산이 항상 \[O(1)]을 보장합니다 (재할당 비용 없음).
    * **단점:** 각 노드마다 포인터를 위한 추가 메모리가 필요하고, 데이터가 흩어져 있어 캐시 효율성이 떨어질 수 있습니다.

### 장점

* **단순한 구조:** 구현 및 사용이 매우 간단합니다.
* **빠른 연산 속도:** 주요 연산(Push, Pop, Peek)이 \[O(1)]으로 매우 빠릅니다.
* **데이터 역순 처리 용이:** 데이터를 저장한 순서의 역순으로 처리해야 할 때 유용합니다.

### 단점

* **제한적인 접근:** 오직 Top을 통해서만 데이터에 접근할 수 있어, 스택 중간의 데이터를 검색하거나 수정하기 어렵습니다 (\[O(N)] 소요).
* **크기 제한 가능성:** 고정 크기 배열로 구현 시 스택 오버플로우(Stack Overflow)가 발생할 수 있습니다.

### 활용 사례

스택은 다양한 컴퓨터 과학 분야에서 중요하게 활용됩니다.

* **함수 호출 스택 (Call Stack):** 프로그램에서 함수가 호출될 때 호출 정보(반환 주소, 지역 변수 등)를 저장하고, 함수가 반환될 때 제거하는 데 사용됩니다. 재귀(Recursion) 호출 시 깊이를 제어하는 데 핵심적인 역할을 합니다.
* **웹 브라우저의 뒤로 가기/앞으로 가기:** 방문한 페이지의 URL을 스택에 저장하여 뒤로 가기 기능을 구현할 수 있습니다 (실제 브라우저는 더 복잡한 구조 사용 가능).
* **괄호 검사 (Syntax Parsing):** 코드나 수식에서 괄호( `()`, `{}`, `[]` )의 짝이 맞는지 검사하는 데 사용됩니다. 여는 괄호를 만나면 스택에 Push하고, 닫는 괄호를 만나면 스택에서 Pop하여 짝이 맞는지 확인합니다.
* **후위 표기법 (Postfix Notation) 계산:** 연산자를 피연산자 뒤에 쓰는 후위 표기법 수식을 계산할 때 스택이 유용하게 사용됩니다.
* **깊이 우선 탐색 (Depth-First Search, DFS):** 그래프나 트리 탐색 시 방문할 노드를 저장하는 데 사용됩니다.
* **실행 취소 (Undo) 기능:** 텍스트 편집기 등에서 사용자의 작업을 스택에 저장하여 이전 상태로 되돌리는 Undo 기능을 구현할 수 있습니다.

### Python 예시 (`list` 사용)

파이썬에서는 내장 `list` 타입을 사용하여 스택을 간단하게 구현할 수 있습니다. 리스트의 `append()` 메소드가 Push 역할을, `pop()` 메소드가 Pop 역할을 수행합니다.

```python
# 스택으로 사용할 리스트 생성
stack = []

# Push 연산 (append) - O(1) amortized
stack.append(10)
stack.append(20)
stack.append(30)
print("Stack after pushes:", stack)  #=> Stack after pushes: [10, 20, 30]

# Peek 연산 (마지막 요소 접근) - O(1)
if stack: # 스택이 비어있지 않은지 확인
    top_element = stack[-1]
    print("Top element (peek):", top_element) #=> Top element (peek): 30
else:
    print("Stack is empty, cannot peek.")

# Pop 연산 - O(1)
if stack: # 스택이 비어있지 않은지 확인
    popped_element = stack.pop()
    print("Popped element:", popped_element) #=> Popped element: 30
    print("Stack after pop:", stack)      #=> Stack after pop: [10, 20]
else:
    print("Stack is empty, cannot pop.")

# 스택이 비어있는지 확인 (isEmpty) - O(1)
is_empty = not bool(stack) # 또는 len(stack) == 0
print("Is stack empty?", is_empty) #=> Is stack empty? False

# 스택 크기 확인 (Size) - O(1)
stack_size = len(stack)
print("Stack size:", stack_size) #=> Stack size: 2

# 스택 비우기
while stack:
    stack.pop()
print("Stack after emptying:", stack) #=> Stack after emptying: []
print("Is stack empty now?", not bool(stack)) #=> Is stack empty now? True
```

---

## 📌 기억해두면 좋은 영어 표현

* **Stack:** 스택
* **LIFO (Last-In, First-Out):** 후입선출
* **Top:** 탑 (스택의 가장 윗부분)
* **Push:** (스택에 데이터를) 넣다, 밀어넣다
* **Pop:** (스택에서 데이터를) 꺼내다, 빼내다
* **Peek:** (스택의 Top 데이터를) 엿보다, 확인하다
* **isEmpty:** 비어있는지 여부
* **Size:** 크기
* **Stack Overflow:** 스택 오버플로우 (스택 공간 초과)
* **Stack Underflow:** 스택 언더플로우 (빈 스택에서 Pop 시도)
* **Call Stack:** 함수 호출 스택
* **Recursion:** 재귀

---

## ❓ 영어로 질문하기

* **한글:** 스택 자료구조의 핵심 원리인 LIFO는 무엇을 의미하나요?
* **영어:** **"What does LIFO (Last-In, First-Out), the core principle of the stack data structure, mean?"**
* **한글:** 스택의 Push와 Pop 연산은 왜 일반적으로 \[O(1)] 시간 복잡도를 갖나요?
* **영어:** **"Why do the Push and Pop operations in a stack typically have an \[O(1)] time complexity?"**
* **한글:** 스택은 실제 프로그래밍에서 어떤 경우에 유용하게 사용될 수 있나요? 몇 가지 예를 들어주세요.
* **영어:** **"In what real-world programming scenarios can a stack be useful? Could you provide some examples?"**

---

## 🚀 도움되는 정보

* **기본 자료구조 이해:** 스택은 큐와 함께 가장 기본적인 선형 자료구조 중 하나입니다. 이들의 개념, 특징, 연산, 시간 복잡도를 명확히 이해하는 것은 CS 기본기를 평가하는 데 중요합니다.
* **코딩 테스트 단골:** 스택은 괄호 검사, 후위 표기법 계산, 특정 알고리즘(DFS) 구현 등 다양한 유형의 코딩 테스트 문제에서 활용됩니다. 스택을 적절한 상황에 활용하고 구현할 수 있는 능력은 필수적입니다.
* **알고리즘과의 연계:** 특히 깊이 우선 탐색(DFS) 알고리즘을 이해하고 구현할 때 스택의 역할은 매우 중요합니다. 재귀를 이용한 DFS 구현도 내부적으로는 시스템의 함수 호출 스택을 사용합니다.
* **문제 해결 능력:** 특정 문제 상황에서 "이 문제는 스택을 사용하면 효율적으로 풀 수 있겠다"라고 판단하는 능력이 중요합니다. 예를 들어, '가장 최근의 상태'나 '역순 처리'가 필요한 문제에서 스택을 떠올릴 수 있어야 합니다.
* **구현 방법 비교:** 배열/리스트 기반 스택과 연결 리스트 기반 스택의 장단점을 이해하고, 특정 상황에 더 적합한 구현 방식을 선택하는 이유를 설명할 수 있으면 좋습니다.