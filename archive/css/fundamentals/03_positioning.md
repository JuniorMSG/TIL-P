# CSS Positioning Guide

## 📌 목차
1. [Position 속성의 이해](#position-속성의-이해)
2. [Position 값들](#position-값들)
3. [위치 지정 속성](#위치-지정-속성)
4. [z-index](#z-index)
5. [실전 예제](#실전-예제)

## Position 속성의 이해

### 기본 문법
```css
.element {
    position: static | relative | absolute | fixed | sticky;
    top: 0;
    right: 0;
    bottom: 0;
    left: 0;
    z-index: 1;
}
```

## Position 값들

### 1. Static (기본값)
```css
.static {
    position: static;
    /* top, right, bottom, left, z-index 속성이 적용되지 않음 */
}
```

### 2. Relative
```css
.relative {
    position: relative;
    top: 20px;    /* 원래 위치에서 아래로 20px */
    left: 20px;   /* 원래 위치에서 오른쪽으로 20px */
}
```

### 3. Absolute
```css
/* 부모 요소 */
.parent {
    position: relative;  /* 기준점 설정 */
}

/* 자식 요소 */
.absolute {
    position: absolute;
    top: 0;      /* 부모 요소 기준 위에서 0px */
    right: 0;    /* 부모 요소 기준 오른쪽에서 0px */
}
```

### 4. Fixed
```css
.fixed-header {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    background: white;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}
```

### 5. Sticky
```css
.sticky-nav {
    position: sticky;
    top: 0;      /* 스크롤 시 상단에 고정 */
    background: white;
    z-index: 100;
}
```

## 위치 지정 속성

### 기본 사용법
```css
.element {
    /* 개별 설정 */
    top: 10px;
    right: 20px;
    bottom: 30px;
    left: 40px;

    /* 음수값 사용 */
    top: -10px;   /* 위로 10px 이동 */
    left: -20px;  /* 왼쪽으로 20px 이동 */

    /* 퍼센트 사용 */
    left: 50%;    /* 부모 요소 너비의 50% 지점 */
    top: 50%;     /* 부모 요소 높이의 50% 지점 */
}
```

### 중앙 정렬 테크닉
```css
/* 방법 1: absolute + transform */
.center-absolute {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}

/* 방법 2: flex */
.center-flex {
    display: flex;
    justify-content: center;
    align-items: center;
}
```

## z-index

### 기본 사용법
```css
.background {
    z-index: 1;
}

.middle {
    z-index: 2;
}

.foreground {
    z-index: 3;
}
```

### Stacking Context
```css
.parent {
    position: relative;
    z-index: 1;
}

.child {
    position: absolute;
    z-index: 999; /* 부모의 z-index가 낮으면 다른 요소 밑에 깔릴 수 있음 */
}
```

## 실전 예제

### 1. 고정 헤더
```css
.header {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 60px;
    background: white;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    z-index: 1000;
}

/* 헤더 아래 컨텐츠 */
.content {
    margin-top: 60px; /* 헤더 높이만큼 여백 */
}
```

### 2. 모달 창
```css
.modal-overlay {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.5);
    z-index: 1000;
}

.modal-content {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    background: white;
    padding: 20px;
    border-radius: 8px;
    z-index: 1001;
}
```

### 3. 드롭다운 메뉴
```css
.dropdown {
    position: relative;
}

.dropdown-content {
    position: absolute;
    top: 100%;
    left: 0;
    display: none;
    min-width: 200px;
    background: white;
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
}

.dropdown:hover .dropdown-content {
    display: block;
}
```

## 💡 실용적인 팁

1. **position: relative 사용 시 주의사항**
   ```css
   /* 다른 요소에 영향을 주지 않고 위치 조정 가능 */
   .element {
       position: relative;
       top: 10px;
       left: 10px;
   }
   ```

2. **absolute 포지셔닝 시 기준점**
   ```css
   /* 반드시 부모에 position: relative 설정 */
   .parent {
       position: relative;
   }
   ```

3. **fixed vs sticky**
    - fixed: 항상 고정
    - sticky: 스크롤 위치에 따라 고정

## 📚 참고 자료
- [MDN Position](https://developer.mozilla.org/en-US/docs/Web/CSS/position)
- [CSS Tricks - Position](https://css-tricks.com/almanac/properties/p/position/)

### 🌟 오늘의 영어 표현
- Position property: 위치 속성
- Relative positioning: 상대 위치 지정
- Absolute positioning: 절대 위치 지정
- Fixed positioning: 고정 위치 지정
- Stacking context: 쌓임 맥락

### 🤔 기술 질문 예시
Q: "What's the difference between position: fixed and position: sticky?"
A: "fixed는 뷰포트를 기준으로 항상 같은 위치에 고정되며, sticky는 스크롤 위치에 따라 일반 흐름에서 고정 위치로 전환됩니다. sticky는 스크롤 영역 내에서만 동작합니다."