# 🌳 트리 (Tree) 자료구조

## 1. 트리의 기본 개념

### 1.1 정의
트리는 노드(node)들이 계층적으로 연결된 비선형 자료구조입니다. 각 노드는 부모-자식 관계를 가지며, 사이클이 없는 연결 구조를 형성합니다.

### 1.2 기본 용어
```mermaid
graph TD
    A[Root] --> B[Parent]
    A --> C[Parent]
    B --> D[Child]
    B --> E[Child]
    C --> F[Child]
    C --> G[Leaf]
```

- **루트(Root):** 트리의 최상위 노드
- **부모(Parent):** 직접 연결된 상위 노드
- **자식(Child):** 직접 연결된 하위 노드
- **리프(Leaf):** 자식이 없는 노드
- **깊이(Depth):** 루트에서 특정 노드까지의 경로 길이
- **높이(Height):** 트리의 최대 깊이

## 2. 트리의 종류

### 2.1 이진 트리 (Binary Tree)
```java
class BinaryTree<T> {
    class Node {
        T data;
        Node left;
        Node right;
        
        Node(T data) {
            this.data = data;
            this.left = null;
            this.right = null;
        }
    }
    
    Node root;
    
    // 노드 삽입
    public void insert(T data) {
        root = insertRec(root, data);
    }
    
    private Node insertRec(Node node, T data) {
        if (node == null) {
            return new Node(data);
        }
        // 삽입 로직 구현
        return node;
    }
}
```

### 2.2 이진 검색 트리 (Binary Search Tree)
```java
class BST<T extends Comparable<T>> {
    class Node {
        T data;
        Node left, right;
        
        Node(T data) {
            this.data = data;
        }
    }
    
    Node root;
    
    public void insert(T data) {
        root = insertRec(root, data);
    }
    
    private Node insertRec(Node root, T data) {
        if (root == null) {
            return new Node(data);
        }
        
        if (data.compareTo(root.data) < 0) {
            root.left = insertRec(root.left, data);
        } else if (data.compareTo(root.data) > 0) {
            root.right = insertRec(root.right, data);
        }
        
        return root;
    }
}
```

### 2.3 AVL 트리
```java
class AVLTree<T extends Comparable<T>> {
    class Node {
        T data;
        Node left, right;
        int height;
        
        Node(T data) {
            this.data = data;
            height = 1;
        }
    }
    
    private int height(Node node) {
        return node == null ? 0 : node.height;
    }
    
    private int getBalance(Node node) {
        return node == null ? 0 : height(node.left) - height(node.right);
    }
    
    private Node rightRotate(Node y) {
        Node x = y.left;
        Node T2 = x.right;
        
        x.right = y;
        y.left = T2;
        
        y.height = Math.max(height(y.left), height(y.right)) + 1;
        x.height = Math.max(height(x.left), height(x.right)) + 1;
        
        return x;
    }
}
```

## 3. 트리 순회 (Tree Traversal)

### 3.1 순회 방식
```python
class Node:
    def __init__(self, data):
        self.data = data
        self.left = None
        self.right = None

def inorder(root):
    if root:
        inorder(root.left)
        print(root.data, end=' ')
        inorder(root.right)

def preorder(root):
    if root:
        print(root.data, end=' ')
        preorder(root.left)
        preorder(root.right)

def postorder(root):
    if root:
        postorder(root.left)
        postorder(root.right)
        print(root.data, end=' ')
```

### 3.2 레벨 순회
```python
from collections import deque

def levelOrder(root):
    if not root:
        return
        
    queue = deque([root])
    
    while queue:
        node = queue.popleft()
        print(node.data, end=' ')
        
        if node.left:
            queue.append(node.left)
        if node.right:
            queue.append(node.right)
```

## 4. 트리의 응용

### 4.1 파일 시스템
```mermaid
graph TD
    A[/root] --> B[/home]
    A --> C[/usr]
    B --> D[/user1]
    B --> E[/user2]
    C --> F[/bin]
    C --> G[/lib]
```

### 4.2 조직도
```mermaid
graph TD
    A[CEO] --> B[CTO]
    A --> C[CFO]
    B --> D[개발팀장]
    B --> E[인프라팀장]
    C --> F[재무팀장]
    C --> G[회계팀장]
```

## 5. 트리 구현 시 고려사항

### 5.1 균형 유지
- 삽입/삭제 시 트리 균형 확인
- 회전 연산을 통한 균형 조정
- 높이 차이 모니터링

### 5.2 메모리 관리
- 노드 삭제 시 메모리 해제
- 참조 관리
- 순환 참조 방지

## 6. 성능 분석

### 6.1 시간 복잡도
- **검색:** O(log n) - 균형 잡힌 경우
- **삽입:** O(log n) - 균형 잡힌 경우
- **삭제:** O(log n) - 균형 잡힌 경우
- **순회:** O(n)

### 6.2 공간 복잡도
- **기본:** O(n)
- **균형 트리:** O(n)
- **편향 트리:** O(n)

## 📌 기억해두면 좋은 영어 표현

- **Tree Traversal:** 트리 순회
- **Balanced Tree:** 균형 잡힌 트리
- **Binary Search Tree:** 이진 검색 트리
- **Root Node:** 루트 노드
- **Leaf Node:** 리프 노드
- **Tree Rotation:** 트리 회전
- **Tree Balancing:** 트리 균형 잡기

## ❓ 영어로 질문하기

- **한글:** 이진 검색 트리의 균형을 어떻게 유지하나요?
- **영어:** "How do you maintain balance in a binary search tree?"

- **한글:** 트리 순회의 다양한 방법은 무엇인가요?
- **영어:** "What are the different methods of tree traversal?"

- **한글:** 트리 자료구조의 실제 응용 사례는 무엇인가요?
- **영어:** "What are the practical applications of tree data structures?"

## 💡 도움되는 정보

1. **학습 방향:**
    - 기본 트리 구조의 완벽한 이해
    - 다양한 트리 유형 구현 능력
    - 트리 순회 알고리즘 숙달
    - 균형 트리 구현 기술 습득

2. **실무 적용:**
    - 파일 시스템 설계
    - 데이터베이스 인덱싱
    - UI 컴포넌트 구조화
    - 검색 엔진 구현

3. **문제 해결 능력:**
    - 트리 관련 알고리즘 문제 풀이
    - 최적화 기법 연구
    - 실제 사례 분석
    - 성능 개선 방법론

4. **기술 스택:**
    - 자료구조 라이브러리 활용
    - 트리 시각화 도구
    - 디버깅 도구
    - 성능 측정 도구