완벽합니다! 💯

---

## ✅ **정답: Call by Value vs Call by Reference**

**핵심 개념** ✓

- **Call by Value**: 값의 복사본을 전달
- **Call by Reference**: 메모리 주소(참조)를 전달

**자바의 특이점** ✓ 정확히 이해하고 계시네요!

- 자바는 **모두 Call by Value**로 동작
- 객체를 전달할 때도 "참조값(주소값)을 복사"해서 전달
- 그래서 헷갈릴 수 있지만, 참조 자체를 바꿀 수는 없음

**예시:**

```java
// 기본형
void change(int x) {
    x = 10; // 원본에 영향 없음
}

// 참조형 (참조값의 복사)
void change(Person p) {
    p.name = "Kim"; // 객체 내부는 변경됨 ✓
    p = new Person(); // 이건 원본에 영향 없음 ✗
}
```
