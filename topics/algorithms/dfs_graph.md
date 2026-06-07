---
created: 2026-03-03
updated: 2026-03-03
version: 1
understanding: ""
---

# DFS - 그래프

## 템플릿

```java
static List<List<Integer>> graph;
static boolean[] visited;

static void dfs(int node) {
    visited[node] = true;
    for (int next : graph.get(node)) {
        if (!visited[next]) dfs(next);
    }
}
```

## 그래프 초기화

```java
graph = new ArrayList<>();
for (int i = 0; i <= N; i++) graph.add(new ArrayList<>());

// 양방향
graph.get(a).add(b);
graph.get(b).add(a);

// 단방향
graph.get(a).add(b);
```

## 패턴별 세부

### 연결 요소 (그룹 개수/크기)

```java
int count = 0;
for (int i = 1; i <= N; i++) {
    if (!visited[i]) {
        dfs(i);
        count++;
    }
}
```

### 경로 탐색 (A→B 도달 가능 여부)

```java
static boolean dfs(int node, int target) {
    if (node == target) return true;
    visited[node] = true;
    for (int next : graph.get(node)) {
        if (!visited[next] && dfs(next, target)) return true;
    }
    return false;
}
```

### 사이클 감지

> 미착수 — 문제 풀고 추가 예정 (BOJ 2668)

### 이분 그래프

> 미착수 — 문제 풀고 추가 예정 (BOJ 1707)

## 풀이 현황

| 문제 | 패턴 | 핵심 포인트 | 상태 |
|------|------|------------|------|
| BOJ 2606 바이러스 | 연결 요소 | 1번 노드 연결 수 | 완료 |
| BOJ 11724 연결 요소의 개수 | 연결 요소 | 전체 그룹 카운트 | 완료 |
| BOJ 1260 DFS와 BFS | 연결 요소 | 정렬 후 DFS+BFS, BufferedReader | 완료 |
| BOJ 1325 효율적인 해킹 | 연결 요소 | 단방향, 모든 노드 DFS O(N×(N+M)) | 완료 |
| BOJ 2668 숫자고르기 | 사이클 감지 | | 미완료 |
| BOJ 1707 이분 그래프 | 이분 그래프 | | 미완료 |
