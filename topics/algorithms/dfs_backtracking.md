---
created: 2026-03-03
updated: 2026-03-03
version: 1
understanding: ""
---

# DFS - 백트래킹

핵심: **되돌리기** — visited를 false로 복원하여 다른 경로도 탐색 가능하게 함

## 일반 DFS vs 백트래킹 DFS

```
일반 DFS           백트래킹 DFS
visited = true     visited = true
dfs(next)          if(dfs(next)) return true
(복원 없음)         visited = false   ← 핵심 차이
```

## 템플릿 (조건 만족 여부 탐색)

```java
// 예: 깊이 K의 경로 존재 여부 (BOJ 13023 ABCDE)
static boolean dfs(int node, int depth) {
    visited[node] = true;
    if (depth == K) return true;           // 조건 만족 → 즉시 전파
    for (int next : graph.get(node)) {
        if (!visited[next]) {
            if (dfs(next, depth + 1)) return true;  // boolean 반환으로 위로 전파
        }
    }
    visited[node] = false;                 // 되돌리기
    return false;
}

// 모든 노드에서 시작
for (int i = 0; i < N; i++) {
    if (dfs(i, 1)) { found = true; break; }
}
```

## 핵심 포인트

- **boolean 반환**: 조건 만족 즉시 `return true`로 상위에 전파
- **visited 복원**: 함수 끝에 `visited[node] = false` — 다른 시작점에서 재사용 가능하게
- **모든 노드 시작**: 특정 시작점이 없으면 모든 노드에서 dfs 호출

## 풀이 현황

| 문제 | 핵심 포인트 | 상태 |
|------|------------|------|
| BOJ 13023 ABCDE | 깊이 5 조건, boolean 반환 전파, visited 복원 | 완료 |
