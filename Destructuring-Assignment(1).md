# 수정중!!!!!!!!!!!!!!!!!!!!!!!!

# Destructuring Assignment (디스트럭처링 할당)
>  참고) http://hacks.mozilla.or.kr/2015/09/es6-in-depth-destructuring/

디스트럭처링은 어떠한 구조를 파괴한다는 의미를 가지고 있다.

이를 활용하면 배열이나 객체에 설정된 값을 뽑기 쉬워진다.

구체적인 예로 배열의 요소나 객체의 속성을 배열 리터럴(literal)이나 객체 리터럴과 비슷한 문법을 이용해서 아주 간결하게 변수에 할당할 수 있다.


## Array Matching (배열 매칭)
> 배열을 디스트럭쳐링하면, 각 요소를 직관적이고 유연하게 변수에 할당할 수 있다.

* 아래 예제와 같이 자유롭게 할당하고, 직관적으로 배열의 값을 변경 할 수 있다.

```javascript
////////////////// 

// ES6
var list = [ 1, 2, 3 ];
var [ a, , b ] = list; // list배열의 값이 차례대로 a, b에 할당(일부 요소를 건너뛸 수도 있음)
[ b, a ] = [ a, b ]; // a, b의 값을 직관적으로 바꿈

// ES5
var list = [ 1, 2, 3 ];
var a = list[0], b = list[2];
var tmp = a; a = b; b = tmp;


///////////////////
// ES6
var [first, second, third] = someArray;

// ES5
var first = someArray[0];
var second = someArray[1];
var third = someArray[2];

```


* “레스트(rest)” 패턴을 사용해서 배열 맨뒤의 요소들 모두를 다른 배열에 할당할 수도 있다.

```javascript
// ES6
var [head, ...tail] = [1, 2, 3, 4];
console.log(tail);
// [2, 3, 4]
```

* 범위를 벗어나거나 존재하지 않는 배열 요소에 접근하면, 해당 요소를 인덱스로 접근할 때와 같은 결과(undefined)를 얻는다.
```javascript
// ES6
console.log([][0]);
// undefined

var [missing] = [];
console.log(missing);
// undefined
```

## Object Matching, Shorthand Notation(객체 매칭, 간단 표기법)
> 객체를 디스트럭쳐링하면 각 속성값을 직관적이고 유연하게 변수에 할당할 수 있다.

* 객체를 디스트럭처링하면 변수에 객체의 속성값을 할당할 수 있다. 할당할 속성을 지정하고 그 속성값을 할당할 변수를 지정한다.
```javascript
var robotA = { name: "Bender" };
var robotB = { name: "Flexo" };

var { name: nameA } = robotA;
var { name: nameB } = robotB;

console.log(nameA);
// "Bender"
console.log(nameB);
// "Flexo"
```

* 속성의 이름과 변수의 이름이 같을 경우, 약식 문법을 사용할 수 있다.
다음과 같이 해당 객체의 속성을 같은 이름을 가진 변수로 할당받을 수 있다.
```javascript
/////////////////////////
// ES6
var { foo, bar } = { foo: "lorem", bar: "ipsum" };
console.log(foo);
// "lorem"
console.log(bar);
// "ipsum"

//////////////////////////
// ES6
var { op, lhs, rhs } = getASTNode();

// ES5
var tmp = getASTNode();
var op  = tmp.op;
var lhs = tmp.lhs;
var rhs = tmp.rhs;

```

## Object Matching, Deep Matching(객체 매칭, 깊은 매칭)
*  중첩 객체의 경우 다음과 같이 사용할 수 있다.

```javascript
// ES6
var { op: a, lhs: { op: b }, rhs: c } = getASTNode();


// ES5
var tmp = getASTNode();
var a = tmp.op;
var b = tmp.lhs.op;
var c = tmp.rhs;
```

* 또한, 배열의 경우도 똑같이 딕스트럭처링 패턴을 중첩시켜 사용할 수 있다.
```javascript
// ES6
var complicatedObj = {
  arrayProp: [
    "Zapp",
    { second: "Brannigan" }
  ]
};

var { arrayProp: [first, { second }] } = complicatedObj;

console.log(first);
// "Zapp"
console.log(second);
// "Brannigan"
```

* 존재하지 않는 속성을 디스트럭처링하면 역시 undefined 를 얻는다.
```javascript
var { missing } = {};
console.log(missing);
// undefined
```

* 주의) 객체를 디스트럭처링해서 선언되지 않는 변수에 할당하는 경우 에러를 발생한다.

(let, conts, 또는 var를 함께 쓰지 않을 경우!)
```javascript
{ blowUp } = { blowUp: 10 };
// Syntax error
```