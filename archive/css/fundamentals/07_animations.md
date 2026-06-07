# CSS Animations Guide

## 📌 목차
1. [Transitions (전환)](#transitions)
2. [Animations (애니메이션)](#animations)
3. [Transform (변형)](#transform)
4. [성능 최적화](#성능-최적화)
5. [실전 예제](#실전-예제)

## Transitions

### 기본 문법
```css
.element {
    /* 개별 속성 지정 */
    transition-property: all;
    transition-duration: 0.3s;
    transition-timing-function: ease;
    transition-delay: 0s;

    /* 축약형 */
    transition: all 0.3s ease 0s;
}
```

### 타이밍 함수
```css
.element {
    transition-timing-function: ease;        /* 기본값 */
    transition-timing-function: linear;      /* 일정한 속도 */
    transition-timing-function: ease-in;     /* 시작이 느림 */
    transition-timing-function: ease-out;    /* 끝이 느림 */
    transition-timing-function: ease-in-out; /* 시작과 끝이 느림 */
    transition-timing-function: cubic-bezier(0.1, 0.7, 1.0, 0.1); /* 커스텀 */
}
```

### 여러 속성 전환
```css
.element {
    transition: background-color 0.3s ease,
                transform 0.5s ease-in-out;
}
```

## Animations

### @keyframes 규칙
```css
@keyframes slidein {
    from {
        transform: translateX(-100%);
    }
    to {
        transform: translateX(0);
    }
}

/* 또는 퍼센트로 지정 */
@keyframes rainbow {
    0% { background: red; }
    25% { background: yellow; }
    50% { background: blue; }
    75% { background: green; }
    100% { background: red; }
}
```

### 애니메이션 속성
```css
.element {
    /* 개별 속성 */
    animation-name: slidein;
    animation-duration: 1s;
    animation-timing-function: ease-in-out;
    animation-delay: 0s;
    animation-iteration-count: infinite;
    animation-direction: alternate;
    animation-fill-mode: forwards;
    animation-play-state: running;

    /* 축약형 */
    animation: slidein 1s ease-in-out infinite;
}
```

## Transform

### 2D 변형
```css
.element {
    /* 이동 */
    transform: translate(50px, 100px);
    transform: translateX(50px);
    transform: translateY(100px);

    /* 크기 조절 */
    transform: scale(2);
    transform: scaleX(2);
    transform: scaleY(0.5);

    /* 회전 */
    transform: rotate(45deg);

    /* 기울이기 */
    transform: skew(10deg, 20deg);
}
```

### 3D 변형
```css
.element {
    /* 3D 회전 */
    transform: rotateX(45deg);
    transform: rotateY(45deg);
    transform: rotateZ(45deg);

    /* 원근감 */
    perspective: 1000px;
    transform-style: preserve-3d;
}
```

### 여러 변형 조합
```css
.element {
    transform: translate(50px, 50px) rotate(45deg) scale(1.5);
}
```

## 성능 최적화

### 하드웨어 가속
```css
.element {
    /* GPU 가속 활성화 */
    transform: translateZ(0);
    will-change: transform;
}
```

### 최적화된 속성
```css
/* 좋은 성능의 속성 */
.good {
    transform: translate(10px);
    opacity: 0.5;
}

/* 성능 저하 가능성이 있는 속성 */
.bad {
    left: 10px;  /* reflow 발생 */
    margin: 10px; /* reflow 발생 */
}
```

## 실전 예제

### 1. 호버 효과
```css
.button {
    background: #3498db;
    padding: 10px 20px;
    color: white;
    border-radius: 5px;
    transition: all 0.3s ease;
}

.button:hover {
    background: #2980b9;
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(0,0,0,0.2);
}
```

### 2. 로딩 스피너
```css
.spinner {
    width: 40px;
    height: 40px;
    border: 4px solid #f3f3f3;
    border-top: 4px solid #3498db;
    border-radius: 50%;
    animation: spin 1s linear infinite;
}

@keyframes spin {
    0% { transform: rotate(0deg); }
    100% { transform: rotate(360deg); }
}
```

### 3. 카드 플립 효과
```css
.card {
    position: relative;
    width: 200px;
    height: 300px;
    transform-style: preserve-3d;
    transition: transform 0.6s;
}

.card:hover {
    transform: rotateY(180deg);
}

.card-front,
.card-back {
    position: absolute;
    width: 100%;
    height: 100%;
    backface-visibility: hidden;
}

.card-back {
    transform: rotateY(180deg);
}
```

### 4. 햄버거 메뉴 애니메이션
```css
.hamburger {
    width: 30px;
    height: 20px;
    position: relative;
    cursor: pointer;
}

.hamburger span {
    display: block;
    width: 100%;
    height: 2px;
    background: #333;
    position: absolute;
    transition: all 0.3s ease;
}

.hamburger span:nth-child(1) { top: 0; }
.hamburger span:nth-child(2) { top: 50%; transform: translateY(-50%); }
.hamburger span:nth-child(3) { bottom: 0; }

.hamburger.active span:nth-child(1) {
    transform: rotate(45deg);
    top: 50%;
}

.hamburger.active span:nth-child(2) {
    opacity: 0;
}

.hamburger.active span:nth-child(3) {
    transform: rotate(-45deg);
    bottom: 50%;
}
```

## 💡 실용적인 팁

1. **애니메이션 일시 정지**
```css
.element {
    animation-play-state: paused;
}

.element:hover {
    animation-play-state: running;
}
```

2. **반응형 애니메이션**
```css
@media (prefers-reduced-motion: reduce) {
    .element {
        animation: none;
        transition: none;
    }
}
```

3. **성능 모니터링**
```javascript
// 크롬 개발자 도구에서 성능 모니터링
// Performance 탭에서 애니메이션 프레임 확인
```

## 📚 참고 자료
- [MDN CSS Animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Animations)
- [CSS Tricks - Animation Guide](https://css-tricks.com/almanac/properties/a/animation/)
- [Web.dev Animation Performance](https://web.dev/animations-guide/)
- [gsap.com](https://gsap.com/docs/v3/Eases/CustomBounce)

### 🌟 오늘의 영어 표현
- Transition: 전환
- Animation: 애니메이션
- Transform: 변형
- Keyframe: 키프레임
- Timing function: 타이밍 함수
- Hardware acceleration: 하드웨어 가속

### 🤔 기술 질문 예시
Q: "What's the difference between transitions and animations in CSS?"
A: "Transition은 상태 변화에 따른 단순한 전환 효과를 제공하며, Animation은 @keyframes를 통해 더 복잡하고 세밀한 애니메이션을 구현할 수 있습니다."

Q: "How can I optimize animation performance in CSS?"
A: "애니메이션 성능 최적화를 위해 transform과 opacity 속성을 사용하고, will-change 속성으로 하드웨어 가속을 활용하며, 불필요한 reflow를 피하는 것이 좋습니다."