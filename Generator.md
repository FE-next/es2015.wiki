# Generator

## Generator 는 ES2015의 가장 마법 같은 요소입니다.  
정말 기존 JS에는 전혀 없던, 너무나도 다른 새로운 것입니다.  
코드를 간결하게 만들고 “콜백 지옥 (callback hell)”을 제거할 수 있습니다.  
Good Bye callback hell. 

## 문법
여기서 포인터는 잊으세요. `*` 은 단지 *제너레이터* 임을 지정해 줄 뿐입니다.  
`yield` 구문에 익숙해 주세요. 단지 `break`와도 같은 아이일 뿐입니다.

```javascript
function* name([param[, param[, ... param]]]) {
   statements
}
```


## 설명

Generator 는 빠져나갔다가 나중에 다시 돌아올 수 있는 함수입니다.  
이때 컨텍스트(변수 값)는 나가고 다시 들어오는 중에도 그대로 저장되어 있게 됩니다.  
Generator function 은 호출하더라도 함수가 즉시 실행되지 않습니다. 대신 함수를 위한 iterator object 가 반환됩니다. 
iterator 의 `next()` 메서드가 호출되면, generator function 이 실행되는데, iterator 로부터 리턴할 값을 가리키는 첫번째 yield expression 까지 실행되거나 
또는 다른 generator function 에 위임하는 `yield*`까지 실행되게 됩니다. 
`next()` 메서드는 value 속성과 generator가 마지막 값을 갖는지를 표시할 `done` 속성을 가진 객체를 반환합니다.

이 구조는 일반적으로 코루틴(co-rutine)이라 불립니다.


### 코루틴?

프로그램이 실행될때 불려지도록 만들어진 프로그램의 중심이 되는 일련의 코드들을 Main Routine(메인 루틴) 이라고 하며, 
Main Routine외에 다른 Routine들을 모두 Subroutine(서브루틴) 이라고 합니다. 
그리고 진입하는 지점을 여러 개 가질 수 있는 Subroutine을 Coroutine(코루틴) 이라고 합니다. 

Generator는 함수 처리안의 임의의 장소에서 처리를 중단/재개할 수 있는 구조를 제공하는 것입니다. 
이 구조는 일반적으로 코루틴(co-rutine)이라 불리며, 코루틴을 사용하면 무한 리스너나 이터레이터등의 구현을 할 수 있습니다. 
이 Generator와 Promise를 조합해서 비동기 처리를 동기처리처럼 직렬로 적을 수 있게 되었습니다. 
기본적인 생각 법은 "비동기 처리가 개시되면 처리를 중단해, 비동기처리가 완료되면 처리를 재개한 뒤 연결 처리를 싱행해 나감"입니다. 


### 코루틴은 Thread와 비슷하다?

보통 Coroutine을 Thread와 비슷한 개념이라고 말하기도 하는데, 저는 이것이 Coroutine을 이해하기 어렵게 만든다고 생각합니다. 
결과적으로 보면 비슷한면이 많습니다. Thread와 Coroutine 모두 자신만의 스택이 존재하고 실행 순서를 가집니다. 하지만 Coroutine은 Thread가 아닙니다.

Thread  
<img src="http://cfile1.uf.tistory.com/image/2342023C51F239C31792BA">

Coroutine  
<img src="http://cfile6.uf.tistory.com/image/2541783C51F239C618B762">


## 핵심 콕콕!
1. 일반 함수는 `function` 키워드로 시작되지만, 제너레이터-함수는 `function*` 키워드로 시작합니다.
2. 제너레이터-함수 안에는 `yield` 구문이 존재합니다. `yield` 구문의 문법은 `return` 구문과 비슷합니다.
3. 차이점은 함수의 경우 (심지어 제너레이터-함수의 경우도) `return` 구문은 한번만 실행되지만, 제너레이터-함수의 `yield` 구문은 여러번 실행됩니다.  
4. `yield` 구문은 제너레이터의 실행을 멈췄다가 다음에 다시 시작할 수 있게 만듭니다.


## 가장 기초적인 예제

### ES2015
```javascript
function* test(name) {
  yield 'hello' + name + '!';
}

var iter = test('jk');

for(var value of iter){
   console.log(value);
}
console.log(iter.next());
console.log(iter.next());
```

### ES5
```javascript
'use strict';

var marked0$0 = [test].map(regeneratorRuntime.mark);
function test(name) {
  return regeneratorRuntime.wrap(function test$(context$1$0) {
    while (1) switch (context$1$0.prev = context$1$0.next) {
      case 0:
        context$1$0.next = 2;
        return 'hello' + name + '!';

      case 2:
      case 'end':
        return context$1$0.stop();
    }
  }, marked0$0[0], this);
}

var iter = test('jk');

console.log(iter.next());
console.log(iter.next());
```


### Generator로 무엇을 할 수 있을까?


```javascript

// run 헬퍼 유틸
function run(g) {
    var it = g(), ret;

    // asynchronously iterate over generator
    (function iterate(val){
        ret = it.next( val );

        if (!ret.done) {
            // poor man's "is it a promise?" test
            if ("then" in ret.value) {
                // wait on the promise
                ret.value.then( iterate );
            }
            // immediate value: just send right back in
            else {
                // avoid synchronous recursion
                setTimeout( function(){
                    iterate( ret.value );
                }, 0 );
            }
        }
    })();
}

function sleep(msec) {
  return new Promise(function(resolve, reject){
    setTimeout(resolve, msec);
    
    console.log('sleep : ' + msec);
  });
}

function getBabel() {
   return new Promise(function(resolve, reject){ 
     $.get('https://babeljs.io', {}, (data) => {
      resolve(data);
    });
   });
}

function getPlugins(babel) {
  return new Promise(function(resolve, reject){ 
    $.get('https://babeljs.io', {}, (data) => {
        resolve({
          babel: babel,
          plugins: data
        });
    });
  });
}

run(function* gen(){
  
  // getBabel을 yield 시킨다.
  // 1번째 iter 수행
  let babel = yield getBabel();
  console.log(babel);
  
  // 2번째 iter 수행
  yield sleep(1000);
  
  // 3번째 iter 수행
  let result = yield getPlugins(babel);
  console.log(result);
  
  // 4번째 iter 수행
  yield sleep(2000);

  // 최종 결과는 result
  return result;
});
```

### ES7 async

ES7에는 async라는 스펙이 추가로 proposal 되어 있음. (문법이 다름)

```javascript
async function main() {
    var result1 = await request( "http://some.url.1" );
    var data = JSON.parse( result1 );

    var result2 = await request( "http://some.url.2?id=" + data.id );
    var resp = JSON.parse( result2 );
    console.log( "The value you asked for: " + resp.value );
}

main();
```