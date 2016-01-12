## Scope
* **{}** 영역내에서만 접근이 가능한 Variables, objects, and functions들의 집합
* Scope에는 Local, Global Scope가 존재

## Block-Scoped Variables, objects, and functions
* Block-Scoped 안에서의 Variables, objects, and functions들은 Block-Scoped 내에서만 사용가능
* Block-Scoped 안에서의 Variables, objects 선언할 경우 **let** keyword를 사용해서 선언
* Block-Scoped 안에서의 functions은 **{}** 안으로 둘러쌓여 있으면 밖에서는 접근이 불가능한 local functions이 된다.

## ES6 vs ES5
### ES6
* let Variable 선언시 코드 문법 예시
```javascript
printNum(){
    let plusNum = 10;
    for(let i = 0; i < 10; i++){
       console.log(plusNum + i);
    }
}
```
or
```javascript
printNum(){
    var plusNum = 10;
    for(let i = 0; i < 10; i++){
       console.log(plusNum + i);
    }
}
```
* Blocked-Scope function 코드 문법 예시
```javascript
{
    function foo () { return 1;}
    console.log(foo() === 1) //true
    { 
        function foo () {return 2;}
        console.log(foo() === 2) //true
    }
    console.log(foo() === 1) //true
}
```

### ES5
* Blocked-Scope Variable 선언시 코드 문법 예시
```javascript
printNum(){
    var plusNum = 10;
    for(var i = 0; i < 10; i++){
       console.log(plusNum + i);
    }
}
```
* Blocked-Scope function 코드 문법 예시
```javascript
(function () {
    var foo = function () { return 1;}
    console.log(foo() === 1); //true
    (function () { 
        var foo = function () {return 2;}
        console.log(foo() === 2) //true
    })();
    console.log(foo() === 1); //true
})();
```
## 주의사항
* Scope 안에 같은 **let**과 **var**를 혼용해서 사용할 수 있으나 **let**이 높은 depth에 있고 **var** 낮은 depth에 있다면 babel transform에서 syntax error 발생

## 올바른 사용법
* Scope에 맞게 **let**와 **var**를 구별해서 Variables, objects, and functions 선언
* for, while, if, switch와 같은 내부적으로 scope를 가질수 있는 부분은 **let**으로 변수 선언 그 밖에서는 **var**로 변수를 선언한다고 coding convention을 정하고 사용한다면 좀더 보기 좋지 않을까? 합니다. 