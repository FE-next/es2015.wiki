
# Destructuring Assignment 디스트럭처링 할당
>  참고) https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring_assignment

structuring assignment 문법은 `object, array`에서 변수를 할당하여 직접 데이타를 가져올 수 있도록 한다.

## Parameter Context Matching
> 함수에서 각각의 파라미터로 유연하게 접근할 수 있다.

1. 배열  

* 인덱스 접근 대신 각 변수를 할당하여 직접 접근이 가능하다.

```javascript
// ES6
function f ([ name, val ]) {
    console.log(name, val)
}

// ES5
function f (arg) {
    var name = arg[0];
    var val  = arg[1];
    console.log(name, val);
};

//input
f([ "bar", 42 ]);

//result
bar 42
```

2. 객체  

* key값과 value값에 변수명을 할당하여 변수명으로 직접 접근이 가능하다.
* 주의) key값으로 접근하는 경우 전달받는 key값과 동일해야 한다.

```javascript
// ES6
function g ({ name: n, val: v }) {
    console.log(n, v)
}
function h ({ name, val }) {
    console.log(name, val)
}

// ES5
function g (arg) {
    var n = arg.name;
    var v = arg.val;
    console.log(n, v);
};
function h (arg) {
    var name = arg.name;
    var val  = arg.val;
    console.log(name, val);
};

//input
g({ name: "foo", val:  7 })
h({ name: "foo", val:  7 })

//result
foo 7
bar 42

```

## Fail-Soft Destructuring
> 속성 초기화 및 데이타 구조확장이 가능하다.

* 입력값에 없는 구조라면 구조 확장이 가능하다.
* json 데이타 초기화에 유용할 것 같아요~

```javascript
//ES6
var list = [ 7, 42 ]
var [ a = 1, b = 2, c = 3, d ] = list   //초기화 동시에 구조를 확장할 수 있다.

//ES5
var list = [ 7, 42 ];
var a = typeof list[0] !== "undefined" ? list[0] : 1;
var b = typeof list[1] !== "undefined" ? list[1] : 2;
var c = typeof list[2] !== "undefined" ? list[2] : 3;
var d = typeof list[3] !== "undefined" ? list[3] : undefined;

//result
a === 7;
b === 42;
c === 3;
d === undefined;
```
