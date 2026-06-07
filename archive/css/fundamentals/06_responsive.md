# CSS Responsive Design Guide

## 📌 목차
1. [반응형 디자인 기본 개념](#반응형-디자인-기본-개념)
2. [미디어 쿼리](#미디어-쿼리)
3. [반응형 유닛](#반응형-유닛)
4. [반응형 레이아웃 패턴](#반응형-레이아웃-패턴)
5. [이미지와 미디어](#이미지와-미디어)

## 반응형 디자인 기본 개념

### Viewport 설정
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

### 기본 원칙
1. 모바일 퍼스트 (Mobile First)
2. 유동적인 그리드 (Fluid Grid)
3. 유연한 이미지 (Flexible Images)
4. 미디어 쿼리 (Media Queries)

## 미디어 쿼리

### 기본 구문
```css
/* 기본 미디어 쿼리 구조 */
@media screen and (조건) {
    /* CSS 규칙 */
}
```

### 주요 브레이크포인트
```css
/* 모바일 퍼스트 접근 */
/* 기본 스타일 (모바일) */

/* 태블릿 */
@media screen and (min-width: 768px) {
    /* 태블릿 스타일 */
}

/* 데스크톱 */
@media screen and (min-width: 1024px) {
    /* 데스크톱 스타일 */
}

/* 대형 스크린 */
@media screen and (min-width: 1200px) {
    /* 대형 스크린 스타일 */
}
```

### 복합 미디어 쿼리
```css
/* 가로/세로 모드 */
@media screen and (orientation: landscape) {
    /* 가로 모드 스타일 */
}

/* 범위 지정 */
@media screen and (min-width: 768px) and (max-width: 1023px) {
    /* 태블릿 전용 스타일 */
}
```

## 반응형 유닛

### 상대적 단위
```css
.container {
    /* 뷰포트 기준 */
    width: 90vw;
    height: 100vh;
    
    /* 상대적 폰트 크기 */
    font-size: 1rem;
    line-height: 1.5;
    
    /* 부모 요소 기준 */
    width: 50%;
    padding: 2em;
}
```

### CSS 변수 활용
```css
:root {
    --main-font-size: 16px;
    --container-width: 1200px;
}

@media screen and (max-width: 768px) {
    :root {
        --main-font-size: 14px;
        --container-width: 100%;
    }
}
```

## 반응형 레이아웃 패턴

### 1. 유동적 그리드
```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}
```

### 2. 플렉스박스 레이아웃
```css
.flex-container {
    display: flex;
    flex-wrap: wrap;
}

.flex-item {
    flex: 1 1 300px;
    margin: 10px;
}

@media screen and (max-width: 768px) {
    .flex-item {
        flex: 1 1 100%;
    }
}
```

### 3. 컬럼 드롭
```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

@media screen and (max-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media screen and (max-width: 480px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

## 이미지와 미디어

### 반응형 이미지
```css
/* 기본 반응형 이미지 */
img {
    max-width: 100%;
    height: auto;
}

/* 배경 이미지 */
.background {
    background-image: url('large.jpg');
    background-size: cover;
    background-position: center;
}

@media screen and (max-width: 768px) {
    .background {
        background-image: url('small.jpg');
    }
}
```

### Picture 요소 활용
```html
<picture>
    <source media="(min-width: 1024px)" srcset="large.jpg">
    <source media="(min-width: 768px)" srcset="medium.jpg">
    <img src="small.jpg" alt="반응형 이미지">
</picture>
```

## 실전 예제

### 1. 반응형 네비게이션
```css
.nav {
    display: flex;
    justify-content: space-between;
    padding: 1rem;
}

.nav-links {
    display: flex;
    gap: 1rem;
}

@media screen and (max-width: 768px) {
    .nav {
        flex-direction: column;
    }
    
    .nav-links {
        flex-direction: column;
        display: none;
    }
    
    .nav.active .nav-links {
        display: flex;
    }
}
```

### 2. 반응형 카드 그리드
```css
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 20px;
    padding: 20px;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

@media screen and (max-width: 600px) {
    .card {
        padding: 15px;
    }
}
```

## 💡 실용적인 팁

1. **CSS 중단점 관리**
```css
/* _variables.scss */
$breakpoints: (
    'small': 320px,
    'medium': 768px,
    'large': 1024px,
    'xlarge': 1200px
);

@mixin respond-to($breakpoint) {
    @media screen and (min-width: map-get($breakpoints, $breakpoint)) {
        @content;
    }
}
```

2. **성능 최적화**
```css
/* 트랜지션 최적화 */
.element {
    transform: translateZ(0);
    will-change: transform;
}
```

3. **접근성 고려**
```css
/* 화면 낭독기용 숨김 처리 */
.visually-hidden {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    border: 0;
}
```

## 📚 참고 자료
- [MDN Responsive Design](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Responsive_Design)
- [Google Responsive Web Design Basics](https://web.dev/responsive-web-design-basics/)
- [CSS Tricks - Media Queries](https://css-tricks.com/snippets/css/media-queries-for-standard-devices/)

### 🌟 오늘의 영어 표현
- Responsive design: 반응형 디자인
- Breakpoint: 중단점
- Mobile-first: 모바일 우선
- Media query: 미디어 쿼리
- Viewport: 뷰포트
- Fluid layout: 유동적 레이아웃

### 🤔 기술 질문 예시
Q: "What's the difference between responsive and adaptive design?"
A: "반응형 디자인은 뷰포트 크기에 따라 유동적으로 레이아웃이 조정되는 반면, 적응형 디자인은 특정 중단점에서 완전히 다른 레이아웃으로 전환됩니다."

Q: "Why is mobile-first approach recommended in responsive design?"
A: "모바일 퍼스트 접근은 성능 최적화, 콘텐츠 우선순위화, 그리고 점진적 향상을 가능하게 합니다. 또한 모바일 기기에서 더 나은 사용자 경험을 제공하며, CSS 작성도 더 효율적입니다."