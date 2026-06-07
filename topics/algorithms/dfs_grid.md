---
created: 2026-03-03
updated: 2026-03-03
version: 1
understanding: ""
---

# DFS - 그리드

## 템플릿

```java
static int[] dx = {-1, 1, 0, 0};  // 상하좌우
static int[] dy = {0, 0, -1, 1};
static int[][] grid;
static boolean[][] visited;

static int dfs(int x, int y) {
    visited[x][y] = true;
    int area = 1;  // 현재 칸 포함
    for (int i = 0; i < 4; i++) {
        int nx = x + dx[i], ny = y + dy[i];
        if (nx >= 0 && nx < N && ny >= 0 && ny < M
            && grid[nx][ny] == 1 && !visited[nx][ny]) {
            area += dfs(nx, ny);
        }
    }
    return area;
}
```

## 8방향 탐색 (대각선 포함)

```java
static int[] dx = {-1, -1, -1, 0, 0, 1, 1, 1};
static int[] dy = {-1, 0, 1, -1, 1, -1, 0, 1};
```

## 좌표계 주의

```
모눈종이/지도 문제: 아래가 0, 위가 N-1
입력 순서: grid[N-1-y][x] 로 저장하거나, 입력 그대로 쓰되 y 방향 주의
```

## 반복 DFS (높이/조건 별로 반복)

```java
// 예: 안전 영역 (2468) - 높이별로 반복
for (int h = 0; h <= maxH; h++) {
    visited = new boolean[N][N];
    int count = 0;
    for (int i = 0; i < N; i++) {
        for (int j = 0; j < N; j++) {
            if (grid[i][j] > h && !visited[i][j]) {
                dfs(i, j, h);
                count++;
            }
        }
    }
}
```

## 풀이 현황

| 문제 | 핵심 포인트 | 상태 |
|------|------------|------|
| BOJ 1926 그림 | 영역 개수 + 최대 넓이 | 완료 |
| BOJ 1012 유기농 배추 | 테스트케이스 + 좌표 입력 | 완료 |
| BOJ 2667 단지번호붙이기 | 영역 크기 정렬 출력 | 완료 |
| BOJ 2583 영역 구하기 | 모눈종이 좌표계 (아래가 0) | 완료 |
| BOJ 2468 안전 영역 | 높이 반복 + DFS, O(높이 × N×M) | 완료 |
| BOJ 4963 섬의 개수 | **8방향** (대각선 포함) | 미완료 |
