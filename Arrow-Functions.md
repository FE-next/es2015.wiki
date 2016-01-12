# Arrow functions (화살표 함수)

> 본 내용은 2주차 스터디를 위하여 [Mozilla Hacks](http://hacks.mozilla.or.kr/) 에서 [ES6 In Depth: 화살표 함수(Arrow functions)](http://hacks.mozilla.or.kr/2015/09/es6-in-depth-arrow-functions/) 를 바탕으로 요약한 자료입니다.


## 들어가기 전에

### 자바스크립트에서 쓰던 화살표 기호

```javascript
<script language="javascript">
<!--
    function countdown(n) {
        while(n --> 0)                      // "n goes to zero"
            console.log(n);

        document.body.bgColor = 'red';      // yellow
    }
// -->
</script>
```

* 주석문 : `<!--`
* 크/작거나 같음 : `>=, <=`
* goes to 연산자 : `-->`
* 그리고...fat arrow ? : `=>`

### 다양한 언어들의 함수 표현식
```javascript
function (a) { return a > 0; }  // JS
[](int a) { return a > 0; }  // C++
(lambda (a) (> a 0))  ;; Lisp
lambda a: a > 0  # Python
a => a > 0  // C#
a -> a > 0  // Java
```

<br><br>

## ES2015의 Arrow function 은
ES2015에서 함수 표현식을 위해 도입된 새로운 문법이다.  

<table>
<tr>
<th> ES5 </th>
<th> ES6 (ES2015) </th>
</tr>
<tr>
<td>
<pre>
   var greeting = function(name) {
        return "Hello! " + name;
   }
</pre>
</td>
<td>
<pre>
   var greeting = name => "Hi! " + name;
</pre>
</td>
</tr>
</table>

<br><br>

## Arrow function 문법
### 기본 
`() => {};`

### 인자가 하나일 때
`param => expression`

```javascript
// ES5
var count = function(s){ return s.length }

// ES6
var count = s => s.length;
```

### 인자가 여러개 일 때 
`(param 1, param 2, ... )  => expression`

```javascript
// ES5
var sum = function(num1, num2) {
    return num1 + num2;
};

// ES6
var sum = (num1, num2) => { return num1 + num2; }
```

### 더 자세한 문법은 아래 링크를 꼭 참고해 주세요.
* [https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/애로우_펑션](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/%EC%95%A0%EB%A1%9C%EC%9A%B0_%ED%8E%91%EC%85%98)
* http://www.javascriptkit.com/javatutors/javascriptarrowfunctions.shtml

<br><br>

## 사용 시 주의 사항

### {}는 객체일까? 블록일까?
* 화살표 함수를 이용하여 단순 객체를 리턴할 때 {} 를 () 로 꼭 감싸주기
```javascript
var getName = name => {};                // undefined
var getName = name => ({});              // Object {}

var setName = name => { name };          // undefined
var setName = name => ({ name });        // Object {name: "입력값"}
```

* *왜?* ES6의 규칙에 따르면 화살표 바로 다음에 오는 `{` 기호는 언제나 블록의 시작으로 취급

<br><br>

## Arrow function 과 일반 Function 의 차이점

### Arrow function 은 자기 고유의 this 값을 가지지 않아요.
* 화살표 함수 안의 this 는 화살표 함수를 감싸는 외부 스코프에서 계승 받음.
`var that = this;` 와 같은 꼼수를 더 이상 쓰지 않아도 된다!
<table>
<tr>
<th> function </th>
<th> arrow function </th>
</tr>
<tr>
<td>
<pre>
  addAll: function addAll(pieces) {

    var self = this;

    _.each(pieces, function (piece) {
      self.add(piece);
    });

  }
</pre>
</td>
<td>
<pre>
  addAll: function addAll(pieces) {
    _.each(pieces, piece => this.add(piece));
  }
</pre>

코드를 더 간결하게 한다면,
<pre>
  addAll(pieces) {
    _.each(pieces, piece => this.add(piece));
  }
</pre>
</td>
</tr>
</table>


### Arrow function 은 arguments 객체가 전달되지 않아요.
ES2015를 쓴다면 arguments 객체보다 레스트(rest) 파라메터나 디폴트 파라메터를 더 좋아할 거라고...

<br><br>

## 언제 사용할까요?

### 함수형 라이브러리들과 사용하면 좋아요.
*[Underscore.js](http://underscorejs.org/), [Immutable](https://facebook.github.io/immutable-js/) 와 같은 라이브러리와 사용하면 아름답게 동작한대요.
e.g) https://github.com/facebook/immutable-js/blob/master/src/List.js

### Promise 사용 시 쓰면 코드가 간결해져요.
e.g) http://derpturkey.com/simplify-promise-chains-with-arrow-functions/

### Array 사용할 때
array.forEach, array.Map 과 같은 경우

### 이벤트 리스너
```javascript
document.querySelector("body").onclick = e => console.log(e.timeStamp);

### 재귀 함수

### 그리고
호출자(caller)로부터 의미 있는 this 값을 전달받는 경우, object.method() 와 같은 메소드는 일반 함수를 쓰고 그 외에는 모두 화살표 함수를 사용하면 좋대요.

<br><br>

## 참고 링크
* http://hacks.mozilla.or.kr/2015/09/es6-in-depth-arrow-functions/
* [https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/애로우_펑션](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Functions/%EC%95%A0%EB%A1%9C%EC%9A%B0_%ED%8E%91%EC%85%98)
* http://jsrocks.org/2014/10/arrow-functions-and-their-scope/