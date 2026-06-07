## 🔗 연결 리스트 (Linked List)

연결 리스트는 데이터를 **노드(Node)** 라는 단위로 저장하며, 각 노드가 **다음 노드를 가리키는 포인터(Pointer 또는 참조)** 를 통해 연결되는 선형 자료구조입니다. 배열과 달리 데이터들이 **메모리 상에 연속적으로 위치하지 않아도** 됩니다.

### 핵심 개념

* **노드 (Node):** 데이터를 저장하는 부분(`data` 필드)과 다음 노드를 가리키는 주소(참조)를 저장하는 부분(`next` 필드)으로 구성됩니다.
* **포인터 / 참조 (Pointer / Reference):** 다음 노드의 메모리 주소를 가리키는 역할을 합니다. 연결 리스트의 핵심 요소입니다.
* **헤드 (Head):** 리스트의 가장 첫 번째 노드를 가리키는 포인터입니다. 헤드를 통해 리스트 전체에 접근할 수 있습니다. 리스트가 비어있으면 헤드는 `None` (또는 `null`)을 가리킵니다.
* **테일 (Tail):** 리스트의 가장 마지막 노드를 가리키는 포인터입니다. (구현에 따라 테일 포인터를 유지할 수도 있고 안 할 수도 있습니다.)

### 특징

1. **비연속적인 메모리 할당 (Non-contiguous Memory Allocation):** 노드들은 메모리 곳곳에 흩어져 있을 수 있습니다. 포인터를 통해 논리적인 순서를 유지합니다.
2. **동적 크기 (Dynamic Size):** 필요에 따라 노드를 추가하거나 삭제하여 리스트의 크기를 쉽게 조절할 수 있습니다. 배열처럼 미리 크기를 정할 필요가 없습니다.
3. **순차 접근 (Sequential Access):** 특정 위치의 노드에 접근하려면 반드시 헤드부터 시작하여 포인터를 따라 순차적으로 이동해야 합니다. 배열처럼 인덱스를 이용한 직접 접근(\[O(1)])이 불가능합니다.
4. **쉬운 삽입 및 삭제:** 특정 위치에 노드를 삽입하거나 삭제할 때, 해당 위치 주변 노드들의 포인터만 변경하면 되므로 배열보다 효율적입니다 (특히 리스트 중간에서의 작업).

### 종류

* **단일 연결 리스트 (Singly Linked List):** 각 노드가 다음 노드만 가리키는 가장 기본적인 형태입니다.
* **이중 연결 리스트 (Doubly Linked List):** 각 노드가 다음 노드뿐만 아니라 이전 노드도 가리키는 포인터(`prev`)를 가집니다. 양방향 탐색이 가능하고, 특정 노드 삭제 시 이전 노드를 쉽게 찾을 수 있는 장점이 있습니다.
* **원형 연결 리스트 (Circular Linked List):** 마지막 노드의 포인터가 첫 번째 노드(헤드)를 가리키는 형태입니다.

### 기본 연산 및 시간 복잡도 (단일 연결 리스트 기준)

| 연산                 | 설명                                     | 시간 복잡도 (최악)                                      | 비고                                                            |
|:-------------------|:---------------------------------------|:-------------------------------------------------|:--------------------------------------------------------------|
| **접근 (Access)**    | 특정 인덱스(k번째)의 노드 값 읽기                   | \[O(k)\] 또는 \[O(N)\]                             | 헤드부터 k번 이동해야 함                                                |
| **탐색 (Search)**    | 특정 값을 가진 노드를 찾기                        | \[O(N)\]                                         | 헤드부터 순차적으로 비교하며 찾아야 함                                         |
| **삽입 (Insertion)** | **맨 앞에 추가 (`prepend`)**                | \[O(1)\]                                         | 새로운 노드가 헤드를 가리키고, 헤드를 새 노드로 변경                                |
|                    | **맨 뒤에 추가 (`append`)** (테일 포인터 없을 시)   | \[O(N)\]                                         | 마지막 노드를 찾기 위해 전체 순회 필요                                        |
|                    | **맨 뒤에 추가 (`append`)** (테일 포인터 있을 시)   | \[O(1)\]                                         | 테일 포인터를 이용해 즉시 추가 가능                                          |
|                    | **중간(특정 노드 뒤)에 삽입** (삽입할 위치의 노드를 알 때)  | \[O(1)\]                                         | 포인터 두 개만 변경하면 됨                                               |
| **삭제 (Deletion)**  | **맨 앞 노드 삭제**                          | \[O(1)\]                                         | 헤드를 다음 노드로 변경                                                 |
|                    | **맨 뒤 노드 삭제** (테일 포인터 없을 시, 단일 연결 리스트) | \[O(N)\]                                         | 마지막 노드와 그 이전 노드를 찾아야 함                                        |
|                    | **중간(특정 값) 노드 삭제** (삭제할 노드를 찾은 후)      | \[O(1)\] (단, 이전 노드를 알아야 함) / \[O(N)\] (찾는 과정 포함) | 삭제할 노드의 이전 노드가 다음 노드를 가리키도록 포인터 변경 (이전 노드 찾는 과정 필요 시 \[O(N)]) |

* *N*은 리스트에 있는 노드의 총 개수를 의미합니다.

### 장점

* **효율적인 삽입 및 삭제:** 리스트 중간에서의 삽입/삭제 연산이 포인터 조작만으로 가능하여 \[O(1)\] (위치를 이미 알 경우) 또는 \[O(N)\] (위치를 찾아야 할 경우)으로 배열의 \[O(N)\]보다 효율적일 수 있습니다.
* **동적 크기 조절:** 필요한 만큼 노드를 추가/삭제할 수 있어 메모리 사용이 유연합니다. 배열처럼 크기 재할당 과정이 필요 없습니다.

### 단점

* **느린 접근 및 탐색 속도:** 특정 위치의 노드에 접근하거나 특정 값을 탐색하려면 헤드부터 순차적으로 이동해야 하므로 \[O(N)\] 시간이 걸립니다. 배열의 \[O(1)\] 접근보다 느립니다.
* **추가 메모리 공간 필요:** 데이터 외에도 다음 노드를 가리키는 포인터를 저장하기 위한 추가적인 메모리 공간이 필요합니다. (이중 연결 리스트는 포인터 2개 필요)
* **캐시 비효율성:** 노드들이 메모리에 흩어져 있을 수 있어, 연속된 메모리를 순차적으로 읽는 배열에 비해 캐시 지역성(cache locality)이 떨어져 성능에 영향을 줄 수 있습니다.

### 활용 사례

* 삽입과 삭제가 빈번하게 발생하는 데이터 관리
* 크기를 예측하기 어려운 데이터를 저장할 때
* 스택(Stack), 큐(Queue) 자료구조 구현
* 해시 테이블(Hash Table)의 충돌 해결 방법 중 하나인 체이닝(Chaining)
* 음악 플레이어의 재생 목록, 웹 브라우저의 뒤로/앞으로 가기 기능 (이중 연결 리스트 활용)
* 메모리 관리 시스템 (가용 메모리 블록 관리 등)

### Python 예시 (단일 연결 리스트 구현)

```python
class Node:
    """연결 리스트의 노드를 나타내는 클래스"""
    def __init__(self, data):
        self.data = data  # 노드가 저장하는 데이터
        self.next = None  # 다음 노드를 가리키는 포인터 (초기값은 None)

class LinkedList:
    """단일 연결 리스트 클래스"""
    def __init__(self):
        self.head = None  # 리스트의 시작(헤드) 노드 (초기값은 None)

    def print_list(self):
        """리스트의 모든 노드 데이터를 출력"""
        current_node = self.head
        while current_node:
            print(current_node.data, end=" -> ")
            current_node = current_node.next
        print("None")

    def append(self, data):
        """리스트의 맨 뒤에 노드 추가 (O(N) - 테일 포인터 없을 시)"""
        new_node = Node(data)
        if self.head is None: # 리스트가 비어있으면 새 노드가 헤드
            self.head = new_node
            return

        last_node = self.head
        while last_node.next: # 마지막 노드를 찾기 위해 순회
            last_node = last_node.next
        last_node.next = new_node # 마지막 노드의 next가 새 노드를 가리키도록 함

    def prepend(self, data):
        """리스트의 맨 앞에 노드 추가 (O(1))"""
        new_node = Node(data)
        new_node.next = self.head # 새 노드의 next가 현재 헤드를 가리키도록 함
        self.head = new_node      # 리스트의 헤드를 새 노드로 변경

    def insert_after_node(self, prev_node_data, data):
        """주어진 데이터를 가진 노드 뒤에 새 노드 삽입 (O(N) - 찾는 과정 포함)"""
        current_node = self.head
        while current_node and current_node.data != prev_node_data:
            current_node = current_node.next

        if current_node is None:
            print(f"Error: Node with data {prev_node_data} not found.")
            return

        new_node = Node(data)
        new_node.next = current_node.next # 새 노드의 next가 이전 노드의 다음 노드를 가리킴
        current_node.next = new_node      # 이전 노드의 next가 새 노드를 가리킴

    def delete_node(self, key):
        """주어진 키(데이터)를 가진 노드 삭제 (O(N))"""
        current_node = self.head

        # 삭제할 노드가 헤드 노드인 경우
        if current_node and current_node.data == key:
            self.head = current_node.next
            current_node = None # 메모리 해제 (Python 가비지 컬렉터가 처리)
            return

        # 삭제할 노드의 이전 노드를 찾음
        prev_node = None
        while current_node and current_node.data != key:
            prev_node = current_node
            current_node = current_node.next

        # 키를 찾지 못한 경우
        if current_node is None:
            print(f"Error: Node with key {key} not found.")
            return

        # 이전 노드의 next를 삭제할 노드의 다음 노드로 연결
        prev_node.next = current_node.next
        current_node = None # 메모리 해제

    def search(self, key):
        """주어진 키(데이터)를 가진 노드가 있는지 탐색 (O(N))"""
        current_node = self.head
        while current_node:
            if current_node.data == key:
                return True
            current_node = current_node.next
        return False

# 연결 리스트 사용 예시
llist = LinkedList()
llist.append(10)
llist.append(20)
llist.append(30)
llist.prepend(5)
llist.insert_after_node(20, 25)
llist.print_list() #=> 5 -> 10 -> 20 -> 25 -> 30 -> None

llist.delete_node(20)
llist.print_list() #=> 5 -> 10 -> 25 -> 30 -> None

print(f"Is 25 in the list? {llist.search(25)}") #=> Is 25 in the list? True
print(f"Is 99 in the list? {llist.search(99)}") #=> Is 99 in the list? False
```

---

## 📌 기억해두면 좋은 영어 표현

* **Linked List:** 연결 리스트
* **Node:** 노드
* **Data:** 데이터
* **Pointer / Reference:** 포인터 / 참조
* **Next (Pointer):** 다음 (포인터)
* **Previous (Pointer):** 이전 (포인터, 이중 연결 리스트)
* **Head:** 헤드 (리스트의 시작)
* **Tail:** 테일 (리스트의 끝)
* **Singly Linked List:** 단일 연결 리스트
* **Doubly Linked List:** 이중 연결 리스트
* **Circular Linked List:** 원형 연결 리스트
* **Traversal / Iterate:** 순회
* **Insertion:** 삽입
* **Append:** (맨 뒤에) 추가하다
* **Prepend:** (맨 앞에) 추가하다
* **Deletion:** 삭제
* **Search:** 탐색
* **Non-contiguous Memory:** 비연속적인 메모리
* **Dynamic Size:** 동적 크기
* **Sequential Access:** 순차 접근

---

## ❓ 영어로 질문하기

* **한글:** 배열과 연결 리스트의 가장 큰 차이점은 무엇인가요? 특히 삽입/삭제 연산 관점에서 설명해주세요.
* **영어:** **"What is the main difference between an array and a linked list, especially in terms of insertion and deletion operations?"**
* **한글:** 연결 리스트에서 특정 노드를 찾는 데 \[O(N)\] 시간이 걸리는 이유는 무엇인가요?
* **영어:** **"Why does searching for a specific node in a linked list take \[O(N)\] time?"**
* **한글:** 단일 연결 리스트와 이중 연결 리스트는 어떤 장단점을 가지나요?
* **영어:** **"What are the advantages and disadvantages of singly linked lists versus doubly linked lists?"**

---

## 🚀 도움되는 정보 
* **배열과의 비교는 필수:** 기술 면접에서 연결 리스트는 거의 항상 배열과 비교되어 질문됩니다. 각 자료구조의 메모리 구조, 접근/삽입/삭제 연산의 시간 복잡도 차이, 그리고 어떤 상황에 어떤 자료구조가 더 적합한지에 대해 명확하게 설명할 수 있어야 합니다.
* **구현 능력:** 간단한 연결 리스트(특히 단일 연결 리스트)의 기본 연산(삽입, 삭제, 탐색)을 코드로 직접 구현해보는 연습이 중요합니다. 코딩 테스트나 화이트보드 코딩 면접에서 요구될 수 있습니다. 포인터(참조)를 다루는 로직을 정확히 이해하고 구현하는 것이 핵심입니다.
* **개념 이해:** 연결 리스트의 종류(단일, 이중, 원형)와 각각의 특징, 장단점을 이해하고 있어야 합니다. 특히 이중 연결 리스트가 어떤 경우에 유용한지(예: 양방향 탐색, 특정 노드 삭제 용이성) 설명할 수 있으면 좋습니다.
* **응용 사례:** 연결 리스트가 실제로 어떻게 사용되는지(스택/큐 구현, 해시 테이블 체이닝 등) 알고 있으면, 자료구조에 대한 깊이 있는 이해를 보여줄 수 있습니다.
* **시간/공간 복잡도 분석:** 각 연산의 시간 복잡도가 왜 그렇게 되는지(예: 왜 맨 앞 삽입은 \[O(1)\]이고 중간 탐색은 \[O(N)\]인지) 설명할 수 있어야 합니다. 또한, 포인터를 위한 추가 공간 복잡도(\[O(N)])에 대해서도 인지하고 있어야 합니다.