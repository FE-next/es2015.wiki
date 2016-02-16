# Meta Programming

## Overview
Programming에는 level이 존재한다.  
* **Base level (Application level)**  
   User Input을 처리하느 코드    

* **Meta level**  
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
  
* **Introspection**  
    Program structure를 read-only로 access를 할 수 있다.  

* **Self-modification**  
    Program structure 변경이 가능  

* **Intercession**   
    Operations의 semantics를 재정의 가능  

#### 예제
 
* **Introspection**  
  ```javascript  
  Object.key();
  ```

* **self-modification**  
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

* **Intercession**  
  ES5에서 지원해 주지 않는다. 그래서 ES6에 Proxy를 추가
  
  
### Overview Proxy  
  Proxy는 operation들을 가로채서 custom implementation을 제공할수 있도록 허용하는 클래스이다.  


#### 용어  

  * **handler** : trap이 포함되어 있는 placeholder객체
  * **traps** : property에 접근할 수 있도록 제공하는 메소드, OS에서 가져온 개념
  * **target** : 가로챌려는 대상 Object

#### Syntax  
  ```javascript  
  var proxy = new Proxy(target, handler);  
  ```  
  * **target** : 위와 동일  
  * **handler** : operation이 수행될때(run-time), proxy의 의해 function들이 어떻게 변경 되어야 하는것이 명세화 되어있는 Object  
   
#### Example  
  * **Basic example**  
  ```javascript  
var handler = {  
    get: function(target, name){  
        return name in target ? target[name] : 37;  
    }  
};  
  
var p = new Proxy({}, handler);  
p.a = 1;  
p.b = undefined;  
  
console.log(p.a, p.b); // 1, undefined  
console.log('c' in p, p.c); // false, 37  
```  


  * **No-op forwarding proxy**  
    ```javascript   
var target = {};  
var p = new Proxy(target, {});  
  
p.a = 37; // operation forwarded to the target  
  
console.log(target.a); // 37. The operation has been properly forwarded  
```  

* **Validation**  
  ```javascript  
    let validator = {
    set: function(obj, prop, value) {
      if (prop === 'age') {
        if (!Number.isInteger(value)) {
          throw new TypeError('The age is not an integer');
        }
        if (value > 200) {
          throw new RangeError('The age seems invalid');
        }
      }

      // The default behavior to store the value
      obj[prop] = value;
    }
  };

  let person = new Proxy({}, validator);

  person.age = 100;
  console.log(person.age); // 100
  person.age = 'young'; // Throws an exception
  person.age = 300; // Throws an exception  
  ```  
  
* **Extending constructor**  
  ```javascript  
function extend(sup,base) {
  var descriptor = Object.getOwnPropertyDescriptor(
    base.prototype,"constructor"
  );
  base.prototype = Object.create(sup.prototype);
  var handler = {
    construct: function(target, args) {
      var obj = Object.create(base.prototype);
      this.apply(target,obj,args);
      return obj;
    },
    apply: function(target, that, args) {
      sup.apply(that,args);
      base.apply(that,args);
    }
  };
  var proxy = new Proxy(base,handler);
  descriptor.value = proxy;
  Object.defineProperty(base.prototype, "constructor", descriptor);
  return proxy;
}

var Person = function(name){
  this.name = name;
};

var Boy = extend(Person, function(name, age) {
  this.age = age;
});

Boy.prototype.sex = "M";

var Peter = new Boy("Peter", 13);
console.log(Peter.sex);  // "M"
console.log(Peter.name); // "Peter"
console.log(Peter.age);  // 13
  ```  

* **Manipulating Dom nodes**  
  ```javascript  
let view = new Proxy({
  selected: null
},
{
  set: function(obj, prop, newval) {
    let oldval = obj[prop];

    if (prop === 'selected') {
      if (oldval) {
        oldval.setAttribute('aria-selected', 'false');
      }
      if (newval) {
        newval.setAttribute('aria-selected', 'true');
      }
    }

    // The default behavior to store the value
    obj[prop] = newval;
  }
});

let i1 = view.selected = document.getElementById('item-1');
console.log(i1.getAttribute('aria-selected')); // 'true'

let i2 = view.selected = document.getElementById('item-2');
console.log(i1.getAttribute('aria-selected')); // 'false'
console.log(i2.getAttribute('aria-selected')); // 'true'
  ```  

* **Value correction and an extra property**  
  ```javascript  
let products = new Proxy({
  browsers: ['Internet Explorer', 'Netscape']
},
{
  get: function(obj, prop) {
    // An extra property
    if (prop === 'latestBrowser') {
      return obj.browsers[obj.browsers.length - 1];
    }

    // The default behavior to return the value
    return obj[prop];
  },
  set: function(obj, prop, value) {
    // An extra property
    if (prop === 'latestBrowser') {
      obj.browsers.push(value);
      return;
    }

    // Convert the value if it is not an array
    if (typeof value === 'string') {
      value = [value];
    }

    // The default behavior to store the value
    obj[prop] = value;
  }
});

console.log(products.browsers); // ['Internet Explorer', 'Netscape']
products.browsers = 'Firefox'; // pass a string (by mistake)
console.log(products.browsers); // ['Firefox'] <- no problem, the value is an array

products.latestBrowser = 'Chrome';
console.log(products.browsers); // ['Firefox', 'Chrome']
console.log(products.latestBrowser); // 'Chrome'  
  ```  
  
* **Finding an array item object by its property**  
  ```javascript  
let products = new Proxy([
  { name: 'Firefox', type: 'browser' },
  { name: 'SeaMonkey', type: 'browser' },
  { name: 'Thunderbird', type: 'mailer' }
],
{
  get: function(obj, prop) {
    // The default behavior to return the value; prop is usually an integer
    if (prop in obj) {
      return obj[prop];
    }

    // Get the number of products; an alias of products.length
    if (prop === 'number') {
      return obj.length;
    }

    let result, types = {};

    for (let product of obj) {
      if (product.name === prop) {
        result = product;
      }
      if (types[product.type]) {
        types[product.type].push(product);
      } else {
        types[product.type] = [product];
      }
    }

    // Get a product by name
    if (result) {
      return result;
    }

    // Get products by type
    if (prop in types) {
      return types[prop];
    }

    // Get product types
    if (prop === 'types') {
      return Object.keys(types);
    }

    return undefined;
  }
});

console.log(products[0]); // { name: 'Firefox', type: 'browser' }
console.log(products['Firefox']); // { name: 'Firefox', type: 'browser' }
console.log(products['Chrome']); // undefined
console.log(products.browser); // [{ name: 'Firefox', type: 'browser' }, { name: 'SeaMonkey', type: 'browser' }]
console.log(products.types); // ['browser', 'mailer']
console.log(products.number); // 3  
  ```  
  
* **A complete traps list example**  
  ```javascript  
/*
  var docCookies = ... get the "docCookies" object here:  
  https://developer.mozilla.org/en-US/docs/DOM/document.cookie#A_little_framework.3A_a_complete_cookies_reader.2Fwriter_with_full_unicode_support
*/

var docCookies = new Proxy(docCookies, {
  "get": function (oTarget, sKey) {
    return oTarget[sKey] || oTarget.getItem(sKey) || undefined;
  },
  "set": function (oTarget, sKey, vValue) {
    if (sKey in oTarget) { return false; }
    return oTarget.setItem(sKey, vValue);
  },
  "deleteProperty": function (oTarget, sKey) {
    if (sKey in oTarget) { return false; }
    return oTarget.removeItem(sKey);
  },
  "enumerate": function (oTarget, sKey) {
    return oTarget.keys();
  },
  "ownKeys": function (oTarget, sKey) {
    return oTarget.keys();
  },
  "has": function (oTarget, sKey) {
    return sKey in oTarget || oTarget.hasItem(sKey);
  },
  "defineProperty": function (oTarget, sKey, oDesc) {
    if (oDesc && "value" in oDesc) { oTarget.setItem(sKey, oDesc.value); }
    return oTarget;
  },
  "getOwnPropertyDescriptor": function (oTarget, sKey) {
    var vValue = oTarget.getItem(sKey);
    return vValue ? {
      "value": vValue,
      "writable": true,
      "enumerable": true,
      "configurable": false
    } : undefined;
  },
});

/* Cookies test */

console.log(docCookies.my_cookie1 = "First value");
console.log(docCookies.getItem("my_cookie1"));

docCookies.setItem("my_cookie1", "Changed value");
console.log(docCookies.my_cookie1);  
  ```  

**Babeljs는 ES5에서 Proxy와 같은 역할을 해줄수 없기 때문에, 현재로는 제공해 주고 있지 않다.**
**http://babeljs.io/docs/learn-es2015/#proxies**


### Overview Reflection  
  하는일은 Proxy와 같다. 하지만 Reflection은 function object가 아니기때문에 new 키워드를 사용할 수 없다.  
  Math와 같이 static하게 정의되어 있다. 

  ```javascript  
let obj = { a: 1 }
Object.defineProperty(obj, "b", { value: 2 })
obj[Symbol("c")] = 3
Reflect.ownKeys(obj) // [ "a", "b", Symbol(c) ]
  ```  
