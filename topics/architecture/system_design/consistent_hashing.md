# Consistent Hashing

> 노드 추가/삭제 시 키 재분배를 1/N 으로 최소화하는 해시 기법.
> 샤딩·분산 캐시·CDN 의 표준.

---

## 왜 필요한가

### 일반 해시 (modulo) 의 문제

```
N 개 노드:
  shard = hash(key) % N

N 변하면 (노드 추가·삭제):
  key=10 → hash(10) % 3 = 1
        → hash(10) % 4 = 2  ← 위치 바뀜

→ 100만 키 중 약 75% 재분배
→ 네트워크·캐시 폭주
```

### 실제 문제

```
Redis Cluster 4대:
  새 노드 1대 추가 시
  - 일반 해시: 80% 재분배 → 폭주
  - Consistent Hash: 20% (1/N) 만 ✅
```

---

## 핵심 아이디어 — Hash Ring

```
0 ~ 2³² 원형 공간
노드와 키 모두 같은 해시 함수로 링 위 배치:

  hash(node_name) → 링 위 위치
  hash(key)       → 링 위 위치

키는 시계방향 가장 가까운 노드에 할당
```

### 그림

```
              ┌───[Node A: 0]───┐
              │                 │
          75 ●                  ● 25
              │                 │
          [Node C]           [Node B]
              │                 │
              └────● 50─────────┘

Key1 (hash=10) → Node B
Key2 (hash=30) → Node C
Key3 (hash=80) → Node A (한 바퀴)
```

→ 시계방향 첫 노드가 키의 주인.

---

## 노드 추가 시

```
Node D 추가 (hash=50):

영향:
  25 ~ 50 사이 키만 Node D 로 이동
  (이전엔 Node C 였음)

→ 다른 노드 영향 X
→ 1/N 만 재분배 ✅
```

---

## 노드 삭제 시

```
Node B 삭제:
  Node B 가 가진 키 → 시계방향 다음 노드(C) 로 이동
  → 다른 노드 영향 X
  → 1/N 만 이동
```

→ **추가·삭제 모두 1/N**. 대칭적.

---

## 가상 노드 (Virtual Node)

### 문제: 불균등 분포

```
3 노드만 링에 배치 시:
  Node A: 0
  Node B: 25
  Node C: 26   ← 우연히 가까움
→ A 가 73% 부담, B·C 거의 텅 빔
```

### 해결: 가상 노드

```
실제 1 노드 = vnode 100~200개로 분산:
  Node A → "A:1", "A:2", ..., "A:150"
  Node B → "B:1", "B:2", ..., "B:150"
  Node C → "C:1", ..., "C:150"

→ 통계적 균등 분포
```

### 가중치 — 자연스럽게
```
강한 서버: vnode 300개
약한 서버: vnode 100개
→ 부하 자동 분산
```

→ **vnode 가 실용성의 핵심**.

---

## 구현 (Java)

```java
class ConsistentHash {
    private TreeMap<Long, String> ring = new TreeMap<>();
    private int vnodeCount = 150;
    
    void addNode(String node) {
        for (int i = 0; i < vnodeCount; i++) {
            long hash = hash(node + ":" + i);
            ring.put(hash, node);
        }
    }
    
    String getNode(String key) {
        long hash = hash(key);
        Map.Entry<Long, String> entry = ring.ceilingEntry(hash);
        if (entry == null) entry = ring.firstEntry();  // 한 바퀴
        return entry.getValue();
    }
}
```

→ **TreeMap (Red-Black Tree) ceilingKey**. O(log N) 조회.

---

## 실무 활용

```
분산 캐시:
  Memcached (Ketama 알고리즘)
  Redis Cluster (slot 기반, 유사 개념)

NoSQL:
  Cassandra
  DynamoDB
  Riak

CDN:
  Cloudflare 등 edge 라우팅

P2P:
  Chord, DHT

Load Balancer:
  Sticky session 보장
```

---

## 다른 알고리즘 비교

| 알고리즘 | 재분배 | 복잡도 | 균등도 |
|---|---|---|---|
| Hash modulo | 약 75% | O(1) | 좋음 |
| **Consistent Hash** | **1/N** | O(log N) | vnode 로 균등 |
| Rendezvous (HRW) | 1/N | O(N) | 매우 균등 |
| Jump Hash (Google) | 1/N | O(log N) | 매우 균등 |
| Maglev (Google) | 거의 0 | O(M) | 매우 균등 |

→ **Consistent Hashing 이 사실상 표준**. Jump/Maglev 특수.

---

## 함정

### 1. Vnode 수 선택
```
적음 (10): 불균등
많음 (1000): 메모리·검색 비용
권장: 100~200 / 노드
```

### 2. 해시 함수
```
좋은: MurmurHash, MD5, SHA-1
나쁜: hashCode() — 분포 불균등
```

### 3. Rebalancing 데이터 이동
```
1/N 이지만 데이터 큼
→ Background 점진 이동
→ 더블 라이트 (Old + New) 기간
```

### 4. Hot Key 별도
```
Consistent Hash 는 키 분배만 해결.
특정 키 폭주는 Replica 다중 복제로.
```

---

## 면접 단골

### Q1. modulo 와 차이?
```
modulo: 75% 재분배
Consistent Hash: 1/N
→ 노드 변경에 강함
```

### Q2. Virtual Node 필요한 이유?
```
노드 적으면 불균등
→ 100~200 vnode 로 통계적 균등 + 가중치
```

### Q3. 어디서 쓰이나?
```
Memcached, Redis Cluster, Cassandra, DynamoDB,
CDN edge, Sticky LB, P2P DHT
```

### Q4. 단점?
```
- O(log N) 조회 (modulo 는 O(1))
- vnode 수 튜닝
- Hot Key 별도
- Rebalancing 이동
```

### Q5. Jump Hash / Maglev 차이?
```
Consistent Hash: 흔함, vnode 필요
Jump Hash: 메모리 X, 균등 ✅
Maglev: O(1) 조회, 약간 다른 trade-off
→ Consistent Hashing 표준
```

---

## 한 줄 정리

```
"Consistent Hashing = 해시 링 위 노드·키 배치.
 노드 변경 시 1/N 재분배.
 가상 노드로 균등·가중치.
 분산 캐시·NoSQL·CDN 표준."
```

---

## 면접 출제 빈도

```
시니어 면접: ★★★ 단골
미들: ★★ 가끔
신입/주니어: ☆ 거의 없음
직접 질문보단 시스템 디자인 중간에 자주 등장
```

---

## 외울 깊이

```
필수:
  - 정의 (Hash Ring + 시계방향)
  - 장점 (1/N 재분배)
  - 가상 노드 (균등·가중치)
  - 사용처 (캐시·NoSQL·CDN)

선택:
  - TreeMap 구현 코드
  - Jump/Maglev 비교
```

---

## 관련

- [README.md](README.md)
- [sharding.md](sharding.md) - 샤딩의 키 분배 방법
- [load_balancer.md](load_balancer.md) - Sticky LB 알고리즘
- [caching_layers.md](caching_layers.md) - 분산 캐시 키 분배
