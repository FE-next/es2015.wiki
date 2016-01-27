## Symbol Type

일단 외우세요~  
**Symbol은 새로운 데이터 타입이다.**

## 기존(ES5)의 자바스크립트 데이터 타입
 - Undefined
 - Null
 - Boolean
 - Number
 - String
 - Object

  * Object 는 다른 값들과 달리 무한한 표현이 가능한 데이터 타입
  * 그럼에도 불구하고, 왜 Symbol 이 추가 되었나??


## 간단하지만 Unique 한 무언가가 필요할 때..    
 예시 > 어떤 Dom 에 대하여 flag 처리를 하는 경우
    html 파일 참고

### 문제 요소
   - for in 등으로 각각의 속성들에 대한 처리가 있을 경우
   - 다른 사용자가 동일한 명칭의 플래그를 사용
   - 혹은 앞으로 추가 될 경우
   - 표준화에서 동일한 속성을 추가 할 경우


### 우리가 진정 원한 것은??
 - 충돌 위험이 없는 간단한 속성
 - Symbol을 사용하면 구현 가능


### Symbol 설명
```javascript
var isMoving = Symbol("isMoving");

if(!elSquare[isMoving]){
  elSquare[isMoving] = true;
}
```
- `Symbol("isMoving")` 괄호안의 문자열은 주석
- `elSquare[isMoving]` 는 심볼을 키로 갖는 속성
- 배열처럼 `elSquare.isMoving`로 접근 불가
- for in 루프의 경우 심볼키는 건너 뜀
- 신규 추가된 API(Object.getOwnPropertySymbols(obj)를 사용하면 조회 가능)

### Symbol 생성하는 방법
- `Symbol()` 호출
 - 호출 될 때마다 새로운 심볼을 리턴  
- `Symbol.for(string)` 을 호출
  - 심볼레지스트리 라고 불리는 심볼 목록을 참조
- 표준에 정의된 심볼 사용


### es6 에서 심볼이 사용되는 방식
- `instanceof` 를 확장 가능하게 만듦
- 새로운 기능과 예전 코드의 충돌 제거
- 새로운 문자열 검색 지원
