# CSS Flexbox Guide

## 📌 목차
1. [Flexbox 기본 개념](#flexbox-기본-개념)
2. [Container 속성](#container-속성)
3. [Item 속성](#item-속성)
4. [실전 레이아웃](#실전-레이아웃)
5. [반응형 Flexbox](#반응형-flexbox)

## Flexbox 기본 개념

### 기본 구조
```css
/* Flex Container */
.container {
    display: flex;
    /* or */
    display: inline-flex;
}

/* Flex Items */
.item {
    /* item specific properties */
}
```

## Container 속성

### 1. flex-direction
```css
.container {
    flex-direction: row;            /* 기본값 - 좌→우 */
    flex-direction: row-reverse;    /* 우→좌 */
    flex-direction: column;         /* 상→하 */
    flex-direction: column-reverse; /* 하→상 */
}
```

### 2. flex-wrap
```css
.container {
    flex-wrap: nowrap;       /* 기본값 - 한 줄에 표시 */
    flex-wrap: wrap;         /* 여러 줄로 묶음 */
    flex-wrap: wrap-reverse; /* 역순으로 여러 줄 묶음 */
}
```

### 3. justify-content (주축 정렬)
```css
.container {
    justify-content: flex-start;    /* 시작점 정렬 */
    justify-content: flex-end;      /* 끝점 정렬 */
    justify-content: center;        /* 중앙 정렬 */
    justify-content: space-between; /* 양끝 정렬 */
    justify-content: space-around;  /* 균등 간격 */
    justify-content: space-evenly;  /* 동일 간격 */
}
```

### 4. align-items (교차축 정렬)
```css
.container {
    align-items: stretch;     /* 기본값 - 컨테이너 높이에 맞춤 */
    align-items: flex-start; /* 위쪽 정렬 */
    align-items: flex-end;   /* 아래쪽 정렬 */
    align-items: center;     /* 중앙 정렬 */
    align-items: baseline;   /* 텍스트 기준선 정렬 */
}
```

### 5. align-content (여러 줄 정렬)
```css
.container {
    align-content: flex-start;    /* 시작점 정렬 */
    align-content: flex-end;      /* 끝점 정렬 */
    align-content: center;        /* 중앙 정렬 */
    align-content: space-between; /* 양끝 정렬 */
    align-content: space-around;  /* 균등 간격 */
    align-content: stretch;       /* 늘이기 (기본값) */
}
```

## Item 속성

### 1. flex-grow (증가 비율)
```css
.item {
    flex-grow: 0;  /* 기본값 - 증가 없음 */
    flex-grow: 1;  /* 남은 공간을 1의 비율로 차지 */
    flex-grow: 2;  /* 남은 공간을 2의 비율로 차지 */
}
```

### 2. flex-shrink (감소 비율)
```css
.item {
    flex-shrink: 1;  /* 기본값 - 균등 축소 */
    flex-shrink: 0;  /* 축소 없음 */
    flex-shrink: 2;  /* 2배 비율로 축소 */
}
```

### 3. flex-basis (기본 크기)
```css
.item {
    flex-basis: auto;   /* 기본값 */
    flex-basis: 0;      /* 0부터 시작 */
    flex-basis: 200px;  /* 고정 크기 */
    flex-basis: 50%;    /* 비율 */
}
```

### 4. flex (축약형)
```css
.item {
    /* flex: grow shrink basis */
    flex: 1 1 auto;    /* 기본값 */
    flex: 1;           /* 1 1 0% */
    flex: auto;        /* 1 1 auto */
    flex: none;        /* 0 0 auto */
}
```

### 5. align-self (개별 정렬)
```css
.item {
    align-self: auto;       /* 기본값 */
    align-self: flex-start; /* 위쪽 정렬 */
    align-self: flex-end;   /* 아래쪽 정렬 */
    align-self: center;     /* 중앙 정렬 */
    align-self: stretch;    /* 늘이기 */
}
```

## 실전 레이아웃

### 1. 네비게이션 바
```css
.nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem;
}

.nav-links {
    display: flex;
    gap: 1rem;
}
```

### 2. 카드 그리드
```css
.card-container {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 300px;
    /* 최소 300px, 늘어날 수 있음 */
}
```

### 3. holy grail 레이아웃
```css
.layout {
    display: flex;
    min-height: 100vh;
    flex-direction: column;
}

.content-wrapper {
    display: flex;
    flex: 1;
}

.main-content {
    flex: 1;
}

.sidebar {
    flex: 0 0 200px;
}
```

## 반응형 Flexbox

### 기본 반응형 레이아웃
```css
.container {
    display: flex;
    flex-wrap: wrap;
}

.item {
    flex: 1 1 300px; /* 최소 300px, 늘어날 수 있음 */
}

@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
    
    .item {
        flex: 1 1 100%;
    }
}
```

### 순서 변경
```css
.item {
    order: 0;  /* 기본값 */
}

@media (max-width: 768px) {
    .first {
        order: -1;  /* 먼저 표시 */
    }
    .last {
        order: 1;   /* 나중에 표시 */
    }
}
```

## 💡 실용적인 팁

1. **gap 속성 활용**
```css
.container {
    display: flex;
    gap: 20px;  /* 아이템 간 간격 */
}
```

2. **flex 축약형 활용**
```css
/* 자주 사용되는 패턴 */
.grow {
    flex: 1;      /* flex: 1 1 0% */
}

.fixed {
    flex: 0 0 auto;  /* 크기 고정 */
}
```

3. **중앙 정렬**
```css
.center {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

## 📚 참고 자료
- [MDN Flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox)
- [CSS Tricks - A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
- [Flexbox Froggy](https://flexboxfroggy.com/) - 학습 게임

### 🌟 오늘의 영어 표현
- Flex container: 플렉스 컨테이너
- Flex items: 플렉스 아이템
- Main axis: 주축
- Cross axis: 교차축
- Flex direction: 플렉스 방향

### 🤔 기술 질문 예시
Q: "What's the difference between justify-content and align-items in Flexbox?"
A: "justify-content는 주축(main axis)을 따라 아이템들을 정렬하는 반면, align-items는 교차축(cross axis)을 따라 아이템들을 정렬합니다. 기본적으로 주축은 가로(row), 교차축은 세로(column)입니다."