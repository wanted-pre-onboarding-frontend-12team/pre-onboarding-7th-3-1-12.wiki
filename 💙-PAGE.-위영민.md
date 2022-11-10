# DEV BOOK (Writer. 영민)


## 문제 해결할 때 참고한 레퍼런스 모음

+ [input 요소 커서, ArrowUp or ArrowDown Keydown 발생 시, 각각 맨 왼쪽/오른쪽으로 이동하는 현상 막기](https://stackoverflow.com/questions/8108215/stop-cursor-movement-when-using-up-and-down-arrow)

+ [AutoComplete UI, ArrowUp or ArrowDown Keydown 으로 이동 기능 - 참고 1](https://velog.io/@gbwlxhd97/%EA%B2%80%EC%83%89%EC%96%B4-%EC%9E%90%EB%8F%99%EC%99%84%EC%84%B1-%ED%82%A4%EB%B3%B4%EB%93%9C-%EC%BB%A8%ED%8A%B8%EB%A1%A4-withreact)

+ [AutoComplete UI, ArrowUp or ArrowDown Keydown 으로 이동 기능 - 참고 2](https://p-iknow.netlify.app/project/lib/auto-complete)

+ [Debounce, Throttle 구현 By 타입스크립트](https://velog.io/@ansrjsdn/TypeScript%EC%97%90%EC%84%9C-useDebounce-useThrottle-%EB%A7%8C%EB%93%A4%EA%B8%B0)




## 기존 개발 방식에 새롭게 시도된 것

### ESLint Rule 상황에 따라 디테일 하게

`no-console` [레퍼런스](https://eslint.org/docs/latest/rules/no-console#options)

+ 변경 전

```json
{
    "no-console" : "error" 
}
```

+ 변경 후

```json
{
    "no-console": ["error", { "allow": ["info", "warn", "error"] }]  // info, warn, error 에 대한 console 은 허가
}
```

`no-unused-vars` [레퍼런스](https://eslint.org/docs/latest/rules/no-unused-vars#args)

+ 변경 전

```json
{
    "no-unused-vars" : "error",  
}
```

+ 변경 후

```json
{
    "no-unused-vars": ["error", { "args": "none" }],  // 자식 컴포넌트에서 props 에 대해 선언한 타입 중, 파라미터를 필요로 하지만 사용하지 않는 변수에 대한 에러를 off
}
```








## 과제하면서 알게된 아하모멘트

### 전역 상태 관리는 무조건 전역 상태관리 라이브러리 or Context API ?

> NO !

+ 어떤 상태로 다른 페이지에 이동했다 하더라도, 다시 기존 페이지로 복귀 할 시 마지막 상태가 유지되어야 함 (필터링 상태 등)
    - 전역 상태는 redux, recoil 뿐일까?
    - `쿼리스트링(Query String)` or `브라우저 스토리지(LocalStorage, SessionStorage)`
    - 전역으로 관리하고 싶으면서도 보안적으로도 클라이언트에게 노출되어도 무방한 정보(`Like. 순수 UI 관련 정보`)
      - [https://무신사.com/products?size=large](https://xn--v92b23hl0b.com/products?size=large)
    
+ 서버로부터 받아오는 데이터를 어떻게 하면 깔끔하게 처리할 수 있을까?
    - `단순 계산 로직`, `도메인(비즈니스) 관련 로직`, `뷰`를 기준으로 대략적으로만 함수를 분리하기만 해도 상당히 깔끔해짐

### 상태로 관리해야하는 값 vs 있는 상태로부터 파생된(derived)값을 구분해서 사용하라.

### 커링(currying) 함수를 적절하게 사용하라.