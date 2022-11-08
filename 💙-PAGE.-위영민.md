Hello :)





## 과제하면서 알게된 아하모멘트

### 전역 상태 관리는 무조건 전역 상태관리 라이브러리 or Context API ?

> NO !

+ `쿼리스트링(Query String)` or `브라우저 스토리지(LocalStorage, SessionStorage)`
+ 전역으로 관리하고 싶으면서도 보안적으로도 클라이언트에게 노출되어도 무방한 정보(`Like. 순수 UI 관련 정보`)

### 상태로 관리해야하는 값 vs 있는 상태로부터 파생된(derived)값을 구분해서 사용하라.

### 커링(currying) 함수를 적절하게 사용하라.