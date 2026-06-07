# 📚 힙 (Heap) 자료구조

## 1. 힙의 기본 개념

### 1.1 정의
힙은 완전 이진 트리를 기본으로 하는 자료구조로, 부모 노드와 자식 노드 간의 대소 관계가 항상 성립하는 특수한 형태의 트리입니다.

### 1.2 힙의 종류
```mermaid
graph TD
    subgraph "최대 힙(Max Heap)"
        A1((50)) --> B1((30))
        A1 --> C1((20))
        B1 --> D1((15))
        B1 --> E1((10))
    end
    
    subgraph "최소 힙(Min Heap)"
        A2((10)) --> B2((30))
        A2 --> C2((20))
        B2 --> D2((35))
        B2 --> E2((40))
    end
```

## 2. 힙의 구현

### 2.1 기본 구조
```python
class Heap:
    def __init__(self):
        self.heap = []
        
    def parent(self, i):
        return (i - 1) // 2
        
    def left_child(self, i):
        return 2 * i + 1
        
    def right_child(self, i):
        return 2 * i + 2
```

### 2.2 최대 힙 구현
```python
class MaxHeap:
    def __init__(self):
        self.heap = []
    
    def insert(self, value):
        self.heap.append(value)
        self._sift_up(len(self.heap) - 1)
    
    def _sift_up(self, index):
        parent = (index - 1) // 2
        
        if index > 0 and self.heap[parent] < self.heap[index]:
            self.heap[parent], self.heap[index] = self.heap[index], self.heap[parent]
            self._sift_up(parent)
    
    def extract_max(self):
        if not self.heap:
            return None
            
        max_value = self.heap[0]
        self.heap[0] = self.heap[-1]
        self.heap.pop()
        
        if self.heap:
            self._sift_down(0)
            
        return max_value
```

### 2.3 최소 힙 구현
```python
class MinHeap:
    def __init__(self):
        self.heap = []
    
    def insert(self, value):
        self.heap.append(value)
        self._sift_up(len(self.heap) - 1)
    
    def _sift_up(self, index):
        parent = (index - 1) // 2
        
        if index > 0 and self.heap[parent] > self.heap[index]:
            self.heap[parent], self.heap[index] = self.heap[index], self.heap[parent]
            self._sift_up(parent)
    
    def extract_min(self):
        if not self.heap:
            return None
            
        min_value = self.heap[0]
        self.heap[0] = self.heap[-1]
        self.heap.pop()
        
        if self.heap:
            self._sift_down(0)
            
        return min_value
```

## 3. 힙 연산

### 3.1 삽입 연산
```python
def insert(self, value):
    # 1. 새 노드를 힙의 마지막에 추가
    self.heap.append(value)
    
    # 2. 힙 속성을 만족할 때까지 위로 이동
    current = len(self.heap) - 1
    while current > 0:
        parent = (current - 1) // 2
        if self.heap[current] < self.heap[parent]:  # 최소 힙의 경우
            self.heap[current], self.heap[parent] = self.heap[parent], self.heap[current]
            current = parent
        else:
            break
```

### 3.2 삭제 연산
```python
def delete_root(self):
    if not self.heap:
        return None
        
    # 1. 루트 값 저장
    root = self.heap[0]
    
    # 2. 마지막 노드를 루트로 이동
    self.heap[0] = self.heap[-1]
    self.heap.pop()
    
    # 3. 힙 속성 복구
    self._heapify_down(0)
    
    return root
```

## 4. 힙의 활용

### 4.1 우선순위 큐
```python
class PriorityQueue:
    def __init__(self):
        self.heap = MinHeap()  # 또는 MaxHeap
    
    def enqueue(self, item, priority):
        self.heap.insert((priority, item))
    
    def dequeue(self):
        return self.heap.extract_min()[1]
```

### 4.2 힙 정렬
```python
def heap_sort(arr):
    def heapify(arr, n, i):
        largest = i
        left = 2 * i + 1
        right = 2 * i + 2
        
        if left < n and arr[left] > arr[largest]:
            largest = left
        
        if right < n and arr[right] > arr[largest]:
            largest = right
            
        if largest != i:
            arr[i], arr[largest] = arr[largest], arr[i]
            heapify(arr, n, largest)
    
    n = len(arr)
    
    # 최대 힙 생성
    for i in range(n // 2 - 1, -1, -1):
        heapify(arr, n, i)
    
    # 힙에서 요소를 하나씩 추출
    for i in range(n-1, 0, -1):
        arr[0], arr[i] = arr[i], arr[0]
        heapify(arr, i, 0)
```

## 5. 성능 분석

### 5.1 시간 복잡도
- **삽입:** O(log n)
- **삭제:** O(log n)
- **검색:** O(1) (최대/최소값)
- **힙 생성:** O(n)

### 5.2 공간 복잡도
- **기본:** O(n)
- **힙 정렬:** O(1) (추가 공간)

## 6. 실제 응용 사례

### 6.1 시스템 설계
```mermaid
graph TD
    A[작업 스케줄러] --> B[우선순위 큐]
    B --> C[프로세스 관리]
    B --> D[이벤트 처리]
    B --> E[네트워크 패킷 처리]
```

### 6.2 구현 예시
```python
class TaskScheduler:
    def __init__(self):
        self.task_queue = PriorityQueue()
    
    def add_task(self, task, priority):
        self.task_queue.enqueue(task, priority)
    
    def execute_next_task(self):
        return self.task_queue.dequeue()
```

## 📌 기억해두면 좋은 영어 표현

- **Heap Property:** 힙 속성
- **Binary Heap:** 이진 힙
- **Sift Up/Down:** 위로/아래로 이동
- **Priority Queue:** 우선순위 큐
- **Heap Sort:** 힙 정렬
- **Complete Binary Tree:** 완전 이진 트리
- **Root Node:** 루트 노드

## ❓ 영어로 질문하기

- **한글:** 최대 힙과 최소 힙의 차이점은 무엇인가요?
- **영어:** "What are the differences between max heap and min heap?"

- **한글:** 힙을 사용하여 우선순위 큐를 어떻게 구현하나요?
- **영어:** "How do you implement a priority queue using a heap?"

- **한글:** 힙 정렬의 시간 복잡도는 얼마인가요?
- **영어:** "What is the time complexity of heap sort?"

## 💡 도움되는 정보

1. **학습 방향:**
    - 힙 자료구조의 기본 개념 이해
    - 다양한 힙 연산 구현 능력
    - 우선순위 큐 활용 방법
    - 힙 정렬 알고리즘 이해

2. **실무 활용:**
    - 작업 스케줄링 시스템
    - 실시간 이벤트 처리
    - 데이터 스트림 처리
    - 메모리 관리

3. **개발 도구:**
    - 힙 구현 라이브러리
    - 성능 분석 도구
    - 디버깅 도구
    - 시각화 도구

4. **핵심 역량:**
    - 자료구조 최적화
    - 알고리즘 설계
    - 시스템 설계
    - 성능 튜닝