# Meta Programming

## Overview
Programming에는 level이 존재한다.  
* Base level (Application level)  
   User Input을 처리하느 코드
* Meta level  
   Base Level을 처리하는 코드


```javascript  
// Base level
    let obj = {
        printHello() {
            console.log('Hello!');
        }
    };
    obj.printHello(); //print 'Hello!'

    // Meta level
    for (let key of Object.keys(obj)) {
        console.log(key);  //print 'printHello'
    }
```  

### Meta Programming의 종류
  
* Introspection 
    Program structure를 read-only로 access를 할 수 있다.
* Self-modification
    Program structure 변경이 가능
* Intercession 
    Operations의 semantics를 재정의 가능

#### 예제
 
* Introspection  
  ```javascript  
  Object.key();
  ```

* self-modification
  ```javascript  
    function moveProperty(source, propertyName, target) {
          target[propertyName] = source[propertyName];
          delete source[propertyName];
    }  
  

    > let obj1 = { prop: 'abc' };
    > let obj2 = {};
    > moveProperty(obj1, 'prop', obj2);
    
    > obj1
    {}
    > obj2
    { prop: 'abc' }
  ```

* Intercession  
  ES5에서 지원해 주지 않는다. 그래서 ES6에 Proxy를 추가
  
  
### Overview Proxy  
  Proxy는 operation들을 custom implementation을 제공할수 있도록 허용하는 클래스이다.
  * handler : Intercept나 trap과 같은 행동을 한다.
  * target : handler에서 더이상 가로챌 operation이 없다면 target에 있는 operation을 찾아서 수행한다.  

  ```javascript   
    let target = {foo:'foo'};
    let handler = {
        get(target, propKey, receiver) {
            console.log('get ' + propKey);
            return 123;
        }
    };
    let proxy = new Proxy(target, handler);
  ```  
  handler 예제  
  ```javascipt  
  > proxy.foo
  get foo
  123
  ```  
  handler에서 가로챌 operation이 없다면  
  ```javascript  
  > proxy.bar = 'abc';
  > target bar;
  'abc'
  ```

