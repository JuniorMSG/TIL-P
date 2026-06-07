# CSS Grid Guide

## 📌 목차
1. [Grid 기본 개념](#grid-기본-개념)
2. [Container 속성](#container-속성)
3. [Item 속성](#item-속성)
4. [Grid 단위와 함수](#grid-단위와-함수)
5. [실전 레이아웃](#실전-레이아웃)

## Grid 기본 개념

### 기본 구조
```css
/* Grid Container */
.container {
    display: grid;
    /* or */
    display: inline-grid;
}

/* Grid Items */
.item {
    /* item specific properties */
}
```

## Container 속성

### 1. grid-template-columns / grid-template-rows
```css
.container {
    /* 고정 크기 */
    grid-template-columns: 100px 100px 100px;
    
    /* fr 단위 사용 */
    grid-template-columns: 1fr 2fr 1fr;
    
    /* repeat 함수 */
    grid-template-columns: repeat(3, 1fr);
    
    /* 혼합 사용 */
    grid-template-columns: 200px repeat(2, 1fr);
}
```

### 2. gap (간격)
```css
.container {
    gap: 20px;                    /* 모든 간격 */
    row-gap: 20px;               /* 행 간격 */
    column-gap: 20px;            /* 열 간격 */
}
```

### 3. grid-template-areas
```css
.container {
    grid-template-areas: 
        "header header header"
        "sidebar main main"
        "footer footer footer";
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.footer { grid-area: footer; }
```

### 4. justify-items / align-items
```css
.container {
    justify-items: start | end | center | stretch;
    align-items: start | end | center | stretch;
}
```

## Item 속성

### 1. grid-column / grid-row
```css
.item {
    /* 시작선 / 끝선 */
    grid-column: 1 / 3;
    grid-row: 2 / 4;
    
    /* span 사용 */
    grid-column: span 2;
    grid-row: span 2;
}
```

### 2. grid-area
```css
.item {
    /* grid-row-start / grid-column-start / grid-row-end / grid-column-end */
    grid-area: 1 / 1 / 3 / 3;
    
    /* 이름으로 지정 */
    grid-area: header;
}
```

## Grid 단위와 함수

### 1. fr (fraction)
```css
.container {
    grid-template-columns: 1fr 2fr 1fr; /* 1:2:1 비율 */
}
```

### 2. minmax()
```css
.container {
    grid-template-columns: minmax(100px, 1fr) 2fr;
}
```

### 3. auto-fit / auto-fill
```css
.container {
    /* 반응형 그리드 */
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}
```

## 실전 레이아웃

### 1. 기본 12컬럼 그리드
```css
.grid {
    display: grid;
    grid-template-columns: repeat(12, 1fr);
    gap: 20px;
}

.span-6 { grid-column: span 6; }
.span-4 { grid-column: span 4; }
.span-3 { grid-column: span 3; }
```

### 2. 반응형 카드 레이아웃
```css
.card-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
    padding: 20px;
}

.card {
    background: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}
```

### 3. 대시보드 레이아웃
```css
.dashboard {
    display: grid;
    grid-template-areas:
        "header header header"
        "sidebar main main"
        "sidebar widgets widgets";
    grid-template-columns: 200px 1fr 1fr;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}

.header { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main { grid-area: main; }
.widgets { grid-area: widgets; }
```

## 반응형 Grid

```css
.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
}

@media (max-width: 1024px) {
    .container {
        grid-template-columns: repeat(3, 1fr);
    }
}

@media (max-width: 768px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

@media (max-width: 480px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```

## 💡 실용적인 팁

1. **자동 행 높이**
```css
.grid {
    grid-template-rows: auto 1fr auto;
    /* 헤더/푸터는 컨텐츠 크기만큼, 메인은 남은 공간 차지 */
}
```

2. **중첩 그리드**
```css
.parent-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

.child-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
}
```

3. **그리드 정렬**
```css
.container {
    display: grid;
    place-items: center;  /* align-items + justify-items */
    place-content: center;  /* align-content + justify-content */
}
```

## 📚 참고 자료
- [MDN CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout)
- [CSS Tricks - A Complete Guide to Grid](https://css-tricks.com/snippets/css/complete-guide-grid/)
- [Grid Garden](https://cssgridgarden.com/) - 학습 게임

### 🌟 오늘의 영어 표현
- Grid container: 그리드 컨테이너
- Grid items: 그리드 아이템
- Grid lines: 그리드 선
- Grid track: 그리드 트랙
- Grid cell: 그리드 셀
- Grid area: 그리드 영역

### 🤔 기술 질문 예시
Q: "What's the difference between auto-fit and auto-fill in CSS Grid?"
A: "auto-fill은 가능한 많은 열을 만들어 공간을 채우고, auto-fit은 컨테이너 너비에 맞춰 열을 확장합니다. auto-fill은 빈 공간을 유지하고, auto-fit은 빈 공간을 채웁니다."

Q: "When should I use Grid vs Flexbox?"
A: "Grid는 2차원 레이아웃(행과 열)에 적합하고, Flexbox는 1차원 레이아웃(행 또는 열)에 더 적합합니다. 복잡한 레이아웃은 Grid를, 단순한 정렬은 Flexbox를 사용하는 것이 좋습니다."