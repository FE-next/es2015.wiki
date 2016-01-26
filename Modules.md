# ES6 (ES2015) Modules 
  
컴포넌트 정의를 위한 모듈을 Language-Level에서 지원한다.
대중화된 자바스크립트 모듈 로더(AMD, CommonJS)의 패턴을 표준화한 것이라고 볼 수 있다.
  
> 안내 
> 페이지를 정리하고 보니 ES6 의 Module 의 문법에 대한 내용이라기 보다, ES6 에  Module 문법이 추가된 배경을 이해하는 문서에 더 가깝습니다.
    
<br>
  

## 모듈이란?  
### (참고) AMD, CommonJS 이해하기  
Node.js를 다뤄 보셨거나 CommonJS, AMD 개념을 잘 알고 있다면 ES6 에서도 지원하는구나 하고 넘어가겠지만 (저처럼) 잘 모르시는 분들은 아래 글들을 읽어 두면 ES6의 Modules 명세의 이해가 더 잘 될 거에요.      
  1. **JavaScript 표준을 위한 움직임: CommonJS와 AMD**  
     http://d2.naver.com/helloworld/12864  
     - compact syntax
     - 동기(synchronized) 로딩
     - 서버사이드 언어(?)
  2. **RequireJS - AMD의 이해와 개발**  
     http://d2.naver.com/helloworld/591319    
     - 살짝 복잡하고 애매모호한 syntax 구조
     - eval()없이 AMD 이용가능
     - 비동기(asynchronized) 로딩지원
     - browser지원

     
### 모듈화를 구성하려면  
> * **Scope (스코프)** : 모든 모듈은 자신만의 독립적인 실행 영역이 있어야 한다.
> * **Definition (정의)** : 모듈의 정의가 있어야 한다. 
> * **Usage (사용)** : 모듈 사용을 할 수 있어야 한다.  

**서버사이드 JS 환경을 예를 들자면,**
* 파일마다 독립된 Scope 가 있고,  
* exports 전역 객체를 이용하여 모듈의 정의를 하고,  
* require 함수를 이용하여 공개된 모듈을 사용한다.   
```javascript
// fileA.js 
var a = 1;
var b = 2;

exports.sum = function(c, d) {
    return a + b + c + d;
}

// fileB.js 
var a = 3;
var b = 4;

var moduleA = require("fileA");
moduleA.sum(a,b); // 10;   ( 1 + 2 + 3 + 4 )
```

**하지만 브라우저 환경은 이와 다르다.** 
  * 파일 단위의 스코프 적용되지 않음  
  * 파일 로드 순서에 따라 전역 변수를 덮어쓰게 되는 경우도 발생하는 등등... 

이를 해결하기 위해, AMD(Asynchronous Module Definition) 는  define() 함수를 사용.  
require.js (AMD 명세로 구현, commonJS  포맷도 지원)  예시를 참고한다. 

```javascript
define(["require", "./relative/name"], function(require) {
    var mod = require("./relative/name");
});
```
  
<br>

## ES6의 Module 문법
>  * https://hacks.mozilla.org/2015/08/es6-in-depth-modules/   
>  * http://es6-features.org/#ValueExportImport  

ES6의 export/import 는 전역 변수 오염없이 모듈을 선언하고 사용할 수 있도록 지원한다.
  - AMD, CommonJS의 해피한 부분만 가져올려고 노력
  - 간결한 문법, cyclic dependency, 비동기/동기 로딩 등...   

특별한 키워드를 사용하지 않으며 그냥 스크립트처럼 읽으며, 기존 버전과 차이점 2가지가 있다.
* ES6 모듈은 `use strict` 를 사용하지 않더라도 자동으로 strict 모드가 된다.
* ES6 모듈은 `import` 와 `export` 를 사용한다.
  
  

### Export : 모듈 선언
모듈을 전역으로 혹은 다른 모듈에서 사용하고 싶을 때  `export` 로 선언한다. 

```javascript
// kittydar.js - 이미지에서 고양이를 찾는다. 
// Heather Arthur 가 진짜로 만들었으나, 2013년에 만든거라 모듈을 사용하지 않았다.
// https://harthur.github.io/kittydar/

export function detectCats(canvas, options) {
  var kittydar = new Kittydar(options);
  return kittydar.detectCats(canvas);
}

export class Kittydar {
  ... several methods doing image processing ...
}

// This helper function isn't exported.
function resizeCanvas() {
  ...
}
```

Babel 사이트의 REPL 에서 확인하면 `export` 는 `defineProperty` 로 구현하고 있음을 알 수 있다. [ [링크](https://babeljs.io/repl/#?experimental=false&evaluate=true&loose=false&spec=false&code=export%20function%20detectCats(canvas%2C%20options)%20%7B%0D%0A%20%20var%20kittydar%20%3D%20new%20Kittydar(options)%3B%0D%0A%20%20return%20kittydar.detectCats(canvas)%3B%0D%0A%7D%0D%0A) ]

  * [MDN > Object.defineProperty()](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Object/defineProperty)
  * [MSDN > Object.defineProperties 함수(JavaScript)](https://msdn.microsoft.com/ko-kr/library/ff800817(v=vs.94).aspx)
 
 
* `export` 는 어떠한 top-level 에서든 사용 할 수 있다. ( `function`, `class`, `var`, `let`, `const` )
* 전역 `Object` 나 `Array` 처럼 사용 할 수 있다. 
* 즉시 호출 함수 표현식(IIFE) 나  Callback 없이 선언이 되었다. ( ? )
* 작성한 모듈을 웹 브라우저에서 실행시키고 싶다면 `document` , `XMLHttpRequest` 를 사용한다. ( ? )
* named export, default export로 나눈다  
  * named export
    한파일안에 여러가지 모듈들을 export할 수 있다.
  * default export
    한파일 안에 한가지 대표(main) 모듈을 export할 수 있다.
    중복됬을시에 제일 밑에 있는 default를 export한다.
  
  
### Import : 모듈 사용
* `import` 로 선언된 모듈을 사용한다. 
  
```javascript
import {detectCats} from "kittydar.js";

// 여러개를 쓰고 싶을 때는 다음과 같이 사용하며, js 확장자는 축약 가능하다. 
import {detectCats, Kittydar} from "kittydar";

function go() {
    var canvas = document.getElementById("catpix");
    var cats = detectCats(canvas);
    drawRectangles(canvas, cats);
}
```  
  
Babel 사이트의 REPL 에서 확인해 보면 `import` 는 `require` 를 사용하고 있음을 알 수 있다. [ [링크](https://babeljs.io/repl/#?experimental=false&evaluate=true&loose=false&spec=false&code=import%20%7BdetectCats%7D%20from%20%22kittydar.js%22%3B%0D%0A%0D%0Afunction%20go()%20%7B%0D%0A%20%20%20%20var%20canvas%20%3D%20document.getElementById(%22catpix%22)%3B%0D%0A%20%20%20%20var%20cats%20%3D%20detectCats(canvas)%3B%0D%0A%20%20%20%20drawRectangles(canvas%2C%20cats)%3B%0D%0A%7D) ]


* `import` 가 선언된 모듈을 실행하면 이미 실행되고 있는 모듈은 건너 뛴다.
* hoist가능하다.
* read-only
  변수를 가져올수 있으나 변경이 불가능하다. 단 객체(object)내부 속성은 변경가능하다.
  

### Export lists
리스트 형태로 `export` 한다. 파일명을 표기하지 않아도 된다.  

```javascript
export {detectCats, Kittydar};

// 여기서는 export 키워드가 필요 없다
function detectCats(canvas, options) { /** codes **/ }
class Kittydar { /** codes **/ }
```
  
  

### Renaming imports and exports
모듈명의 별칭을 만든다. 사용하는 모듈명이 중복될 경우 사용하면 좋다. 
```javascript
// 각 파일에서 flip 이라는 모듈이 중복된 경우 import 하면서 이름을 다시 만들 수 있다.
import {flip as flipOmelet} from "eggs.js";
import {flip as flipHouse} from "real-estate.js";
```
  
```javascript
// export 선언 시에도 이름을 다르게 쓸 수 있다. 
export {
  v1 as streamV1,
  v2 as streamV2,
  v2 as streamLatestVersion
};

function v1() { ... }
function v2() { ... }
```
  
  

### Default exports
CommonJS 와 AMD 모듈에 존재하는 '상호 정보 교환이 가능한(interoperate)' 새로운 표준 문법이다.

Node 프로젝트에서 `npm install lodash` 후  ladash 를 사용하면,  
```javascript
// 방법 1
import {each, map} from "lodash";
each([3, 2, 1], x => console.log(x));

// 방법 2
import _ from "lodash";
// 위 방식은 아래와 같은 선언의 축약형이다. 
import {default as _} from "lodash";
```

위와 같이 CommonJS와 AMD 모듈은 이미 `default` export 를 사용하고 있다.


```javascript
// require
var colors = require("colors/safe");

// ES6
import colors from "colors/safe";
```


```javascript
// default 는 rename 할 때도 이미 사용하고 있음. 
let myObject = {
  field1: value1,
  field2: value2
};
export {myObject as default};
```

```javascript
// 더 나은, 더 짧은 방법
export default {
  field1: value1,
  field2: value2
};
```
   
  
### Module objects
`import *` 는  module namespace object 를 포함한다. 

```javascript 
import * as cows from "cows";

// cows 안의 moo() 사용 하고 싶으면
cows.moo();
```
  
  
### Aggregating modules 
작성한 모듈을 패키징 할 때, 메인 모듈이 또 다른 모듈을 포함하여 내보낼 수 있다. 
```javascript
export {Tea, Cinnamon} from "sri-lanka";
export {Coffee, Cocoa} from "equatorial-guinea";

// "singapore" 를 import 할 때 다른 모듈들이 포함된다. 
export * from "singapore";
```

`export * from` 사용은 기존 모듈 선언에도 영향을 주기 때문에 주의해야 한다. 

<br>      
  
## What does import actually do?

JS 엔진은 `import` 를 만나 모듈을 실행할 때 다음과 같은 단계들이 일어난다.

1. **Parsing**  
  모듈의 소스 코드를 읽고, 문법 오류를 검사를 실행한다. 
2. **Loading**  
  `import` 된 모듈의 로딩을 실행한다. **(아직 표준화 되지 않음)** 
3. **Linking**  
  새로운 모듈의 모듈 스코프 정의, 모듈 선언 바인딩, 다른 모듈의 포함.
  `import {cake} from "paleo"` 에서 paleo 모듈이 없으면 `cake` 선언도 없기 때문에 여기서 에러를 만난다. 
4. **Run time**  
  마침내 newly-loaded module 실행된다. 코드 라인에서 `import` 를 만날 때까지 아무일도 발생하지 않는다. 

<br> 


## Static vs. dynamic, or: rules and how to break them  
위에 나와 있는대로 `import`된 모듈들의 실행되기 전에 단계들을 살펴 보았습니다.  
단계들을 뜯어보면 아래와 같이 볼수도 있는데요.   
 
- `import`된 모듈은 `export`가 없다면 모듈을 사용할 수 없다.   
- 실행 되기전에 모든 dependencies 모듈들을 load되고, parsing되고, link가 되어져야 실행이 될 수 있다.   
- error를 수정해 주지 않기 때문에 error가 발생하면 실행도 되지 않는다.   
- hooking을 할 수 없다.  

위의 방식대로 `import`된 모듈들을 사용하게 된다면 static module structure한 programming language가 됩니다.  
dynamic programming이 되지 않습니다. (예를들어 lazy loading과 같이/ C++언어에서는 DLL파일)  
dynamic하게 programming을 하기 위해서는 서드파티 import가 필요합니다.  
  
#### Benefit Static Module Structure
Static Module Structure의 구조의 장점은
  - bundling(webpack과 같은 bundler를 사용) 하면서 dead code를 제거할수 있다.
  - faster lookup (모듈, 변수등 찾는게 빨라진다)
  - sync/async loading support
  
## Module Loader 
위에 예시한대로 모듈 로더는 아직 표준 문법이 제정되지 않은 상태이다. 

> **Not part of ES2015**
> This is left as implementation-defined within the ECMAScript 2015 specification. The eventual standard will be in WHATWG's Loader specification, but that is currently a work in progress. What is below is from a previous ES2015 draft.
>   
> Module loaders support:
> * Dynamic loading
> * State isolation
> * Global namespace isolation
> * Compilation hooks
> * Nested virtualization
  

```javascript
// Dynamic loading – ‘System’ is default loader
System.import("lib/math").then(function(m) {
  alert("2π = " + m.sum(m.pi, m.pi));
});

// Create execution sandboxes – new Loaders
var loader = new Loader({
  global: fixup(window) // replace ‘console.log’
});
loader.eval("console.log(\"hello world!\");");

// Directly manipulate module cache
System.get("jquery");
System.set("jquery", Module({$: $})); // WARNING: not yet finalized
````
 
<br>

## 언제 ES6 module 을 사용할 수 있을까?
* 아직은 표준이 아니라서 Babel, [Traceur](https://github.com/google/traceur-compiler#what-is-traceur) 와 같은 트랜스파일러를 사용해야 한다. 
* RequireJS처럼 비동기 모듈 로딩이 필요한 상황이라면 SystemJS 를 고려해보는 것도 좋다고 함.(babel은 이것을 쓰는 듯)
  * http://ohgyun.com/588
  * https://github.com/systemjs/systemjs

* `<script type=module>` 와 같이 덧붙이는 방법도 [JavaScript Loader Standard](https://github.com/whatwg/loader) 에서 고려중이라고 한다.
