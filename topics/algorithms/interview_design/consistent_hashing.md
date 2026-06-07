# Consistent Hashing

> 분산 시스템에서 노드 추가/삭제 시 **키 재분배를 최소화**하는 해싱 기법.

## 왜 필요한가

```
일반 해시: hash(key) % N (N = 노드 수)
  → 노드 1개 추가/삭제 → N 바뀜 → 거의 모든 키 재분배

Consistent Hash: 해시 링 위에 노드와 키 배치
  → 노드 추가/삭제 시 인접 노드만 영향
  → 평균 1/N 키만 재분배
```

## 핵심 아이디어 — Hash Ring

```
0 ~ 2^32 원형 공간에 노드 배치.
키도 같은 공간에 해싱.
키는 시계방향으로 가장 가까운 노드에 할당.

      [Node A]
       /    \
[Key 3]      [Key 1]
   |            |
[Node C] --- [Node B]
       \    /
      [Key 2]
```

## 가상 노드 (Virtual Node)

```
실제 노드 1개를 100~200개의 가상 노드로 링에 분산 배치.
→ 부하 분산 균등하게.
→ 노드 사양이 다르면 가상 노드 수로 가중치 조절.
```

## 복잡도

```
조회: O(log V) — V = 가상 노드 수 (TreeMap 등 사용)
노드 추가/삭제: 1/N 키만 영향
```

## 구현 (선택 학습)

> 면접 단골이지만 8주 커리큘럼 외부. 시스템 디자인 트랙에서 등장.

## 실무

- 분산 캐시 (Memcached, Redis Cluster)
- DynamoDB 파티셔닝
- CDN 노드 라우팅
- P2P 시스템 (Chord, BitTorrent)

## 참고

- *Designing Data-Intensive Applications* — Chapter 6
- Amazon DynamoDB 논문
