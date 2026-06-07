# 📊 그래프 (Graph) 자료구조

## 1. 그래프의 기본 개념

### 1.1 정의
그래프는 정점(Vertex)과 간선(Edge)으로 이루어진 자료구조로, 객체 간의 관계를 표현하는 데 사용됩니다.

### 1.2 그래프의 구성요소
```mermaid
graph LR
    A((V1)) -- E1 --- B((V2))
    B -- E2 --- C((V3))
    C -- E3 --- D((V4))
    A -- E4 --- D
    B -- E5 --- D
```

- **정점(Vertex):** 노드(Node)라고도 함
- **간선(Edge):** 정점을 연결하는 선
- **차수(Degree):** 하나의 정점에 연결된 간선의 수
- **경로(Path):** 정점 간의 연결 순서
- **사이클(Cycle):** 시작점으로 돌아오는 경로

## 2. 그래프의 종류

### 2.1 방향성에 따른 분류
```mermaid
graph TD
    subgraph 무방향 그래프
    A((1)) --- B((2))
    B --- C((3))
    end
    
    subgraph 방향 그래프
    D((1)) --> E((2))
    E --> F((3))
    end
```

### 2.2 가중치에 따른 분류
```mermaid
graph LR
    subgraph 가중치 그래프
    A((A)) -- 5 --- B((B))
    B -- 3 --- C((C))
    C -- 7 --- D((D))
    end
```

## 3. 그래프 구현 방법

### 3.1 인접 행렬
```python
class GraphMatrix:
    def __init__(self, vertices):
        self.V = vertices
        self.graph = [[0] * vertices for _ in range(vertices)]
    
    def add_edge(self, v1, v2, weight=1):
        self.graph[v1][v2] = weight
        self.graph[v2][v1] = weight  # 무방향 그래프의 경우
```

### 3.2 인접 리스트
```python
from collections import defaultdict

class GraphList:
    def __init__(self):
        self.graph = defaultdict(list)
    
    def add_edge(self, v1, v2):
        self.graph[v1].append(v2)
        self.graph[v2].append(v1)  # 무방향 그래프의 경우
```

## 4. 그래프 탐색 알고리즘

### 4.1 깊이 우선 탐색 (DFS)
```python
def dfs(graph, start, visited=None):
    if visited is None:
        visited = set()
    
    visited.add(start)
    print(start, end=' ')
    
    for next_vertex in graph[start]:
        if next_vertex not in visited:
            dfs(graph, next_vertex, visited)
```

### 4.2 너비 우선 탐색 (BFS)
```python
from collections import deque

def bfs(graph, start):
    visited = set([start])
    queue = deque([start])
    
    while queue:
        vertex = queue.popleft()
        print(vertex, end=' ')
        
        for neighbor in graph[vertex]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)
```

## 5. 주요 그래프 알고리즘

### 5.1 최단 경로 알고리즘
```python
# Dijkstra's Algorithm
def dijkstra(graph, start):
    distances = {vertex: float('infinity') for vertex in graph}
    distances[start] = 0
    unvisited = set(graph)
    
    while unvisited:
        current = min(unvisited, key=lambda vertex: distances[vertex])
        unvisited.remove(current)
        
        for neighbor, weight in graph[current].items():
            distance = distances[current] + weight
            if distance < distances[neighbor]:
                distances[neighbor] = distance
```

### 5.2 최소 신장 트리
```python
# Kruskal's Algorithm
def kruskal(graph):
    edges = []
    for v1 in graph:
        for v2, weight in graph[v1].items():
            edges.append((weight, v1, v2))
    
    edges.sort()
    parent = {vertex: vertex for vertex in graph}
    mst = []
    
    def find(vertex):
        if parent[vertex] != vertex:
            parent[vertex] = find(parent[vertex])
        return parent[vertex]
    
    for weight, v1, v2 in edges:
        root1, root2 = find(v1), find(v2)
        if root1 != root2:
            parent[root2] = root1
            mst.append((v1, v2, weight))
    
    return mst
```

## 6. 그래프의 응용

### 6.1 실제 응용 사례
```mermaid
graph TD
    A[소셜 네트워크] --> B[친구 관계]
    A --> C[추천 시스템]
    D[교통 네트워크] --> E[최단 경로]
    D --> F[교통 흐름]
    G[컴퓨터 네트워크] --> H[라우팅]
    G --> I[네트워크 토폴로지]
```

### 6.2 구현 예시
```python
class SocialNetwork:
    def __init__(self):
        self.connections = defaultdict(set)
    
    def add_friend(self, user1, user2):
        self.connections[user1].add(user2)
        self.connections[user2].add(user1)
    
    def get_friends(self, user):
        return self.connections[user]
    
    def suggest_friends(self, user):
        friends_of_friends = set()
        for friend in self.connections[user]:
            friends_of_friends.update(self.connections[friend])
        return friends_of_friends - {user} - self.connections[user]
```

## 7. 성능 분석

### 7.1 시간 복잡도
- **인접 행렬:**
   - 공간: O(V²)
   - 간선 추가/제거: O(1)
   - 정점 순회: O(V)

- **인접 리스트:**
   - 공간: O(V + E)
   - 간선 추가/제거: O(1)
   - 정점 순회: O(V + E)

### 7.2 공간 복잡도
- **DFS:** O(V)
- **BFS:** O(V)
- **Dijkstra:** O(V + E log V)
- **Kruskal:** O(E log E)

## 📌 기억해두면 좋은 영어 표현

- **Vertex/Node:** 정점/노드
- **Edge:** 간선
- **Adjacent:** 인접한
- **Path:** 경로
- **Cycle:** 순환
- **Directed Graph:** 방향 그래프
- **Weighted Graph:** 가중치 그래프

## ❓ 영어로 질문하기

- **한글:** 그래프에서 최단 경로를 어떻게 찾나요?
- **영어:** "How do you find the shortest path in a graph?"

- **한글:** 그래프의 순환을 어떻게 감지하나요?
- **영어:** "How do you detect cycles in a graph?"

- **한글:** BFS와 DFS의 주요 차이점은 무엇인가요?
- **영어:** "What are the main differences between BFS and DFS?"

## 💡 도움되는 정보

1. **학습 방향:**
   - 기본 그래프 이론 이해
   - 다양한 그래프 알고리즘 구현
   - 실제 문제 해결 능력 개발
   - 최적화 기법 학습

2. **실무 활용:**
   - 네트워크 설계
   - 추천 시스템 구현
   - 경로 최적화
   - 소셜 네트워크 분석

3. **개발 도구:**
   - 그래프 시각화 라이브러리
   - 네트워크 분석 도구
   - 성능 측정 도구
   - 디버깅 도구

4. **핵심 역량:**
   - 알고리즘 최적화
   - 대규모 데이터 처리
   - 분산 시스템 이해
   - 성능 튜닝 능력