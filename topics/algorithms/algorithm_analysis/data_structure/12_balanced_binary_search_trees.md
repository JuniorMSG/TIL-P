# 균형 이진 검색 트리 (Balanced Binary Search Trees)

## 1. AVL 트리

### 1.1 기본 개념

- 모든 노드의 왼쪽과 오른쪽 서브트리의 높이 차가 최대 1
- 자동으로 균형을 유지하는 자가 균형(self-balancing) 이진 검색 트리
- 높이 균형 = |왼쪽 서브트리 높이 - 오른쪽 서브트리 높이| ≤ 1

### 1.2 구현

```python
class AVLNode:
    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None
        self.height = 1

class AVLTree:
    def get_height(self, node):
        if not node:
            return 0
        return node.height
    
    def get_balance(self, node):
        if not node:
            return 0
        return self.get_height(node.left) - self.get_height(node.right)
    
    def right_rotate(self, y):
        x = y.left
        T2 = x.right
        
        x.right = y
        y.left = T2
        
        y.height = max(self.get_height(y.left), 
                      self.get_height(y.right)) + 1
        x.height = max(self.get_height(x.left), 
                      self.get_height(x.right)) + 1
        
        return x
    
    def left_rotate(self, x):
        y = x.right
        T2 = y.left
        
        y.left = x
        x.right = T2
        
        x.height = max(self.get_height(x.left), 
                      self.get_height(x.right)) + 1
        y.height = max(self.get_height(y.left), 
                      self.get_height(y.right)) + 1
        
        return y
```

### 1.3 삽입 연산

```python
def insert(self, root, key):
    # 일반적인 BST 삽입
    if not root:
        return AVLNode(key)
    
    if key < root.key:
        root.left = self.insert(root.left, key)
    elif key > root.key:
        root.right = self.insert(root.right, key)
    else:
        return root  # 중복 키는 허용하지 않음
    
    # 높이 업데이트
    root.height = max(self.get_height(root.left),
                     self.get_height(root.right)) + 1
    
    # 균형 체크 및 재조정
    balance = self.get_balance(root)
    
    # Left Left Case
    if balance > 1 and key < root.left.key:
        return self.right_rotate(root)
    
    # Right Right Case
    if balance < -1 and key > root.right.key:
        return self.left_rotate(root)
    
    # Left Right Case
    if balance > 1 and key > root.left.key:
        root.left = self.left_rotate(root.left)
        return self.right_rotate(root)
    
    # Right Left Case
    if balance < -1 and key < root.right.key:
        root.right = self.right_rotate(root.right)
        return self.left_rotate(root)
    
    return root
```

## 2. 레드-블랙 트리 (Red-Black Tree)

### 2.1 기본 규칙

1. 모든 노드는 빨간색 또는 검은색
2. 루트는 항상 검은색
3. 모든 리프(NIL)는 검은색
4. 빨간 노드의 자식은 모두 검은색
5. 모든 경로에서 검은 노드의 수가 같음

### 2.2 구현

```python
class Color:
    RED = 0
    BLACK = 1

class RBNode:
    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None
        self.parent = None
        self.color = Color.RED

class RedBlackTree:
    def __init__(self):
        self.NIL = RBNode(None)
        self.NIL.color = Color.BLACK
        self.root = self.NIL
```

### 2.3 삽입 및 수정

```python
def insert(self, key):
    node = RBNode(key)
    node.left = self.NIL
    node.right = self.NIL
    
    y = None
    x = self.root
    
    # 삽입 위치 찾기
    while x != self.NIL:
        y = x
        if node.key < x.key:
            x = x.left
        else:
            x = x.right
    
    node.parent = y
    if y == None:
        self.root = node
    elif node.key < y.key:
        y.left = node
    else:
        y.right = node
    
    self._fix_insert(node)

def _fix_insert(self, node):
    while node.parent and node.parent.color == Color.RED:
        if node.parent == node.parent.parent.left:
            y = node.parent.parent.right
            if y.color == Color.RED:
                node.parent.color = Color.BLACK
                y.color = Color.BLACK
                node.parent.parent.color = Color.RED
                node = node.parent.parent
            else:
                if node == node.parent.right:
                    node = node.parent
                    self._left_rotate(node)
                node.parent.color = Color.BLACK
                node.parent.parent.color = Color.RED
                self._right_rotate(node.parent.parent)
        else:
            # 대칭적인 경우
            ...
    
    self.root.color = Color.BLACK
```

## 3. 성능 비교

### 3.1 시간 복잡도

| 연산 | AVL 트리   | 레드-블랙 트리 |
|----|----------|----------|
| 검색 | O(log n) | O(log n) |
| 삽입 | O(log n) | O(log n) |
| 삭제 | O(log n) | O(log n) |

### 3.2 특징 비교

| 특성    | AVL 트리 | 레드-블랙 트리 |
|-------|--------|----------|
| 균형 조건 | 더 엄격   | 덜 엄격     |
| 회전 횟수 | 더 많음   | 더 적음     |
| 검색 성능 | 더 빠름   | 약간 느림    |
| 삽입/삭제 | 더 느림   | 더 빠름     |

## 4. 실제 응용 사례

### 4.1 데이터베이스 인덱싱

```python
class DBIndex:
    def __init__(self):
        self.tree = RedBlackTree()
    
    def add_index(self, key, value):
        self.tree.insert((key, value))
    
    def find_range(self, start_key, end_key):
        results = []
        self._inorder_range(self.tree.root, start_key, end_key, results)
        return results
```

### 4.2 메모리 관리

```python
class MemoryAllocator:
    def __init__(self):
        self.free_blocks = AVLTree()
    
    def allocate(self, size):
        # 최적 적합 블록 찾기
        block = self.free_blocks.find_best_fit(size)
        if block:
            self.free_blocks.delete(block)
            return block
        return None
```

## 5. 구현 최적화

### 5.1 AVL 트리 최적화

```python
class OptimizedAVLTree:
    def __init__(self):
        self.root = None
        self.size = 0
        self.rebalance_count = 0
    
    def insert_bulk(self, keys):
        # 정렬된 배열로 변환하여 한 번에 삽입
        sorted_keys = sorted(keys)
        self.root = self._build_balanced(sorted_keys, 0, len(sorted_keys)-1)
```

### 5.2 레드-블랙 트리 최적화

```python
class OptimizedRBTree:
    def __init__(self):
        self.root = None
        self._cache = {}  # 자주 접근하는 노드 캐싱
    
    def _update_cache(self, key, node):
        if len(self._cache) > 1000:  # 캐시 크기 제한
            self._cache.clear()
        self._cache[key] = node
```

## 6. 활용 예제

### 6.1 우선순위 큐 구현

```python
class PriorityQueue:
    def __init__(self):
        self.tree = AVLTree()
    
    def push(self, priority, item):
        self.tree.insert((priority, item))
    
    def pop(self):
        if not self.tree.root:
            return None
        min_node = self._find_min(self.tree.root)
        value = min_node.key
        self.tree.delete(min_node)
        return value
```

### 6.2 구간 검색

```python
class RangeSearch:
    def __init__(self):
        self.tree = RedBlackTree()
    
    def insert_range(self, start, end):
        self.tree.insert((start, end))
    
    def find_overlapping(self, point):
        return self._search_overlapping(self.tree.root, point)
```

균형 이진 검색 트리는 데이터베이스 시스템, 파일 시스템, 메모리 관리 등 다양한 실제 응용 분야에서 중요한 역할을 합니다. AVL 트리는 더 엄격한 균형을 유지하여 검색 성능이 우수하고, 레드-블랙 트리는 삽입/삭제 연산에서 더 효율적입니다.