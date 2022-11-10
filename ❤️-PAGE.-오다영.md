- `웹 캐시 컨트롤 하기`  
  - [x] API 호출 최적화
   + 불필요한 네트워크 요청을 막기 위해서 max-age 값을 주고, axios 요청을 보냄.  
   + max-age 기간만큼 리소스의 생명주기를 늘려 효율적으로 사용함.

   ```tsx
    headers: { 'Cache-Control': 'max-age=604800' }
									
   ```
   출처 : https://toss.tech/article/smart-web-service-cache

- `디바운싱`
 + input 값이 바뀔 때마다 api를 호출하면 빈번하게 호출되므로, 일정 기간의 텀을 두고 연속으로 호출되는 요청 중 마지막에 호출된 api 요청만 처리하도록 함.  
```tsx
    useEffect(() => {
		const timeout = setTimeout(() => {
			setDebounceVal(value);
		}, delay);

		return () => {
			clearTimeout(timeout);
		};
	}, [value, delay]);
```	

- `키보드로 검색어 이동`

```tsx
const onKeyDown = (e: React.KeyboardEvent<HTMLElement>) => {
		const { key } = e;
		switch (key) {
			case 'ArrowDown':
				setFocusIndex((prev) => (prev + 1) % relatedWordList.length);
				break;
			case 'ArrowUp':
				setFocusIndex((prev) => (prev - 1 + relatedWordList.length) % relatedWordList.length);
				break;
			case 'Escape':
				setFocusIndex(-1);
				setShow(false);
				break;
			case 'Enter':
				break;
			default:
				setFocusIndex(0);
				break;
		}
	};
```	

	


