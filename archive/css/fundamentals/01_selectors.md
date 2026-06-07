# CSS Selectors Guide

## 📌 목차
1. [기본 선택자](#기본-선택자)
2. [결합자](#결합자)
3. [가상 클래스](#가상-클래스)
4. [가상 요소](#가상-요소)
5. [속성 선택자](#속성-선택자)
6. [선택자 우선순위](#선택자-우선순위)

## 기본 선택자
```css
/* 전체 선택자 */
* {
    margin: 0;
    padding: 0;
}

/* 태그 선택자 */
div {
    background-color: white;
}

/* 클래스 선택자 */
.container {
    width: 100%;
}

/* ID 선택자 */
#header {
    height: 60px;
}
```

## 결합자
```css
/* 자손 선택자 (공백) */
div span {
    color: blue;
}

/* 자식 선택자 (>) */
div > span {
    font-weight: bold;
}

/* 인접 형제 선택자 (+) */
h1 + p {
    margin-top: 20px;
}

/* 일반 형제 선택자 (~) */
h1 ~ p {
    color: gray;
}
```

## 가상 클래스
```css
/* 마우스 오버 상태 */
button:hover {
    background-color: #eee;
}

/* 활성화 상태 */
button:active {
    transform: scale(0.98);
}

/* 포커스 상태 */
input:focus {
    border-color: blue;
}

/* n번째 자식 */
li:nth-child(2n) {
    background-color: #f5f5f5;
}

/* 첫번째와 마지막 요소 */
li:first-child {
    border-top: none;
}

li:last-child {
    border-bottom: none;
}
```

## 가상 요소
```css
/* 첫 글자 */
p::first-letter {
    font-size: 2em;
}

/* 첫 줄 */
p::first-line {
    color: blue;
}

/* 요소 앞/뒤 콘텐츠 추가 */
.quote::before {
    content: "「";
}

.quote::after {
    content: "」";
}
```

## 속성 선택자
```css
/* 특정 속성을 가진 요소 */
input[type="text"] {
    border: 1px solid #ddd;
}

/* 특정 값으로 시작하는 속성 */
a[href^="https://"] {
    color: green;
}

/* 특정 값으로 끝나는 속성 */
a[href$=".pdf"] {
    color: red;
}

/* 특정 값을 포함하는 속성 */
img[alt*="logo"] {
    max-width: 100px;
}
```

## 선택자 우선순위

### 우선순위 점수 계산
1. `!important` : 최우선
2. 인라인 스타일 : 1000점
3. ID 선택자 : 100점
4. 클래스/속성/가상 클래스 : 10점
5. 태그/가상 요소 : 1점
6. 전체 선택자 : 0점

```css
/* 우선순위 예시 */
#header .nav li.active {
    /* 100 + 10 + 1 + 10 = 121점 */
}

.nav .list li {
    /* 10 + 10 + 1 = 21점 */
}

li {
    /* 1점 */
}
```

## 💡 실용적인 팁
1. **클래스 사용 권장**
    - ID보다는 클래스 선택자 사용
    - 재사용성과 유지보수성 향상

2. **선택자 최적화**
   ```css
   /* 비효율적 */
   div.container div.content div.title { }

   /* 효율적 */
   .content-title { }
   ```

3. **BEM 명명 규칙 예시**
   ```css
   .block { }
   .block__element { }
   .block--modifier { }
   ```

## 🎯 예제
```html
<div class="card">
    <h2 class="card__title">제목</h2>
    <p class="card__content">내용</p>
    <button class="card__button">더보기</button>
</div>
```

```css
.card {
    padding: 20px;
    border: 1px solid #ddd;
}

.card__title {
    font-size: 1.5em;
    margin-bottom: 10px;
}

.card__content {
    line-height: 1.5;
}

.card__button:hover {
    background-color: #007bff;
    color: white;
}
```

## 📚 참고 자료
- [MDN CSS Selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors)
- [W3Schools CSS Selectors Reference](https://www.w3schools.com/cssref/css_selectors.asp)

### 🌟 오늘의 영어 표현
- CSS selector: CSS 선택자
- Descendant selector: 자손 선택자
- Adjacent sibling: 인접 형제
- Pseudo-class: 가상 클래스
- Attribute selector: 속성 선택자

### 🤔 기술 질문 예시
Q: "How do you select elements with specific attributes in CSS?"
A: "CSS에서 특정 속성을 가진 요소를 선택하려면 속성 선택자를 사용합니다. 예를 들어 `input[type="text"]`와 같이 작성할 수 있습니다."