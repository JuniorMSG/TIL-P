## ✅ **정답: 동기(Synchronous) vs 비동기(Asynchronous)**

### **기본 개념** ✓

**동기 (Synchronous):**
- 호출 후 **결과를 기다림** ✓
- 작업이 끝나야 다음 작업 진행
- **순차적 실행**

**비동기 (Asynchronous):**
- 호출 후 **결과를 기다리지 않음** ✓
- 작업 완료 여부와 관계없이 다음 작업 진행
- **병렬적 실행**

---

### **비유로 이해하기** ☕

**동기 (Synchronous):**
```
카페에서 커피 주문
→ 커피 나올 때까지 카운터 앞에서 대기
→ 커피 받음
→ 자리로 이동

(커피 받을 때까지 아무것도 못 함)
```

**비동기 (Asynchronous):**
```
카페에서 커피 주문
→ 진동벨 받고 자리로 이동
→ 폰 보거나 책 읽음 (다른 작업)
→ 진동벨 울리면 커피 받으러 감

(커피 기다리는 동안 다른 일 가능)
```

---

### **코드 예시**

**동기 방식:**
```javascript
console.log('1. 시작');

const result = fetchData();  // 데이터 받을 때까지 대기 ⏸️
console.log('2. 데이터:', result);

console.log('3. 끝');

// 출력 순서: 1 → 2 → 3 (순차적)
```

**비동기 방식:**
```javascript
console.log('1. 시작');

fetchData().then(result => {
    console.log('3. 데이터:', result);
});

console.log('2. 끝');

// 출력 순서: 1 → 2 → 3 (2가 먼저!)
```

---

### **실무 예시**

**동기:**
```
- 파일 읽기 (readFileSync)
- 데이터베이스 쿼리 (동기 방식)
- 계산 작업
→ 간단하지만 느림
```

**비동기:**
```
- AJAX 요청
- setTimeout / setInterval
- Promise / async-await
- 파일 읽기 (readFile)
- 이벤트 리스너
→ 복잡하지만 빠름
```

---

### **비교표**

| 구분 | 동기 | 비동기 |
|------|------|--------|
| **대기** | 결과 기다림 ✓ | 결과 안 기다림 ✓ |
| **실행** | 순차적 | 병렬적 |
| **블로킹** | Blocking | Non-blocking |
| **장점** | 코드 이해 쉬움 | 성능 좋음 |
| **단점** | 느림 | 코드 복잡 (콜백 지옥) |
| **사용** | 간단한 작업 | I/O, 네트워크 |

---

### **추가: Blocking vs Non-blocking**

자주 같이 나오는 개념:

**Blocking (동기와 유사):**
- 제어권을 넘기고 대기
- 작업 완료까지 다른 일 못 함

**Non-blocking (비동기와 유사):**
- 제어권 유지
- 작업 완료 여부와 무관하게 다른 일 진행

---

### **JavaScript 비동기 처리 발전**

```javascript
// 1. Callback (콜백 지옥)
getData(function(a) {
    getMoreData(a, function(b) {
        getMoreData(b, function(c) {
            // 😱 콜백 지옥
        });
    });
});

// 2. Promise
getData()
    .then(a => getMoreData(a))
    .then(b => getMoreData(b))
    .then(c => console.log(c));

// 3. Async/Await (가장 최신)
async function process() {
    const a = await getData();
    const b = await getMoreData(a);
    const c = await getMoreData(b);
    console.log(c);
}
```
