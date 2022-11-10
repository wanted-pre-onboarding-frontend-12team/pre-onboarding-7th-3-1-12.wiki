- 질환명 검색시 API 호출 통해서 검색어 추천 기능 구현
  - [x] 사용자가 입력한 텍스트와 일치하는 부분 볼드처리
   + 기존 코드로는 keyword가 두번 이상 반복되었을때 두번째 등장하는 keyword 부분부터 누락되는 오류가 존재했다.
   + 코드 수정 후 오류 해결

   ```tsx
     {splitTargetRegardlessOfStringCase(sickNm, keyword).map((splitedItem, idx, splitedItems) => {
	if (splitedItems.length - 1 === idx) {
	 <img src="https://cdn1.iconfinder.com/data/icons/hawcons/32/698627-icon-111-search-256.png"></img>;
        return <React.Fragment key={idx}>{splitedItem}</React.Fragment>;
	}
        return (
	 <React.Fragment key={idx}>
	   <img src="https://cdn1.iconfinder.com/data/icons/hawcons/32/698627-icon-111-search-256.png"></img>
	 {splitedItem}
	   <span className="boldText">{keyword.toUpperCase()}</span>
	 </React.Fragment>
	);
    })}    
									
   ```
   
  - [x] 검색어가 없을 시 “검색어 없음” 표출
   + 삼항연산자를 통해 받아온 데이터가 없을 경우 일치하는 검색어가 없다는 안내메세지 렌더링
 
 ```tsx 
  {cacheData ? (
	<>
	 <div className="keywordDiv">
	  <img src="https://cdn1.iconfinder.com/data/icons/hawcons/32/698627-icon-111-search-256.png"></img>
	   <p>{keyword}</p>
	 </div>
	   <p className="title">추천검색어</p>
	 </>
        ) : (
	   <p className="noDataByKeword">일치하는 검색어가 없습니다.</p>
	)}
```


- API 호출 최적화

  - [x] API 호출별로 로컬 캐싱 구현
    + 이번 과제 구현에 있어서 가장 고민을 많이 했던 부분이다. LRU 알고리즘 구현하기 위해서 고민을 하다가, Es6에 새로 추가된 Map을 사용해보기로 했다. 
```tsx
const sickMap = new Map<string, Sick[]>([]);
	const debouncedKeyword = useDebounce(keyword, 500);

	const onChangeKeyword = (e: React.FormEvent<HTMLInputElement>) => {
		setKeyword(e.currentTarget.value);
	};

	const resetKeyword = () => {
		setKeyword('');
	};

	const cacheMap = async (debouncedKeyword: string) => {
		if (debouncedKeyword && sickMap.has(debouncedKeyword)) {
			setCacheData(sickMap.get(debouncedKeyword)!);
		} else if (debouncedKeyword && !sickMap.has(debouncedKeyword)) {
			const newData = await getSick(debouncedKeyword);
			if (newData.length !== 0) {
				sickMap.set(debouncedKeyword, newData.slice(0, 8));
			}
		}
		setCacheData(sickMap.get(debouncedKeyword)!);
	};

	useEffect(() => {
		cacheMap(debouncedKeyword);
	}, [debouncedKeyword]);
```

+ 위는 해시맵에 입력된 keyword를 키로, 서버에서 반환된 연관검색어를 value로 해서 저장하는데, 이미 동일한 키가 존재하면, api 요청없이 key로 조회한 value 값을 그대로 반환하는 방식을 생각하고 구현한 결과물이다. 
 + 다만 한가지 문제점은 cacheMap 함수 안에서 set을 통해 저장한 해쉬맵이 함수 외부에선 초기화된 값을 가진다는 것이다. 이 문제를 해결한다면 Map 으로 로컬 캐싱 구현이 가능할 것 같다. (해시맵, 해시테이블 고려해보기)

```
GET /sick?sickNm_like=%EB%8B%B4%EB%82%AD 200 11.414 ms - 401
GET /sick?sickNm_like=%EB%B6%88 200 4.932 ms - -
GET /sick?sickNm_like=%EB%8B%B4%EB%82%AD 304 3.928 ms - -
```
 + 서버는 이런식으로 응답이 오는데, 같은 keyword로 요청을 보냈을때 304라면 캐시 구현이 된 것 같은 혼란스러운 상황이다.

  - [x] 입력마다 API 호출하지 않도록 API 호출 횟수를 줄이는 전략 수립 및 실행
    + 디바운스 유틸함수를 만들고, 인풋창에 입력한 keyword에 바인딩하는 방식으로 API 호출 횟수를 줄이는 전략 실행
    + API 요청하는 로직에 디바운싱하는 방법 대신 인풋값에 디바운싱한 이유는 키보드 입력값을 모두 입력받는 것이 비효율적이라고 판단했기 때문
```tsx
import { useEffect, useState } from 'react';

const useDebounce = (value: string, delay: number) => {
	const [debouncedValue, setDebouncedValue] = useState(value);

	useEffect(() => {
		const timer = setTimeout(() => {
			setDebouncedValue(value);
		}, delay);

		return () => {
			clearTimeout(timer);
		};
	}, [value]);

	return debouncedValue;
};

export default useDebounce;
```

```tsx
const debouncedKeyword = useDebounce(keyword, 500);
```



  - [x] API를 호출할 때 마다 console.info("calling api") 출력을 통해 콘솔창에서 API 호출 횟수 확인이 가능하도록 설정
<img width="643" alt="스크린샷 2022-11-11 오전 2 39 43" src="https://user-images.githubusercontent.com/108744804/201167655-15ca958b-11aa-4297-a705-3c6a72dd2c6b.png">


- [x] 키보드만으로 추천 검색어들로 이동 가능하도록 구현
 ```tsx
const keyHandler = (e: React.KeyboardEvent<HTMLInputElement>) => {
  if (cacheData) {
    const { key } = e;

	switch (key) {
	  case 'ArrowDown':
		setFocusIndex((prev) => (prev + 1) % cacheData.length);
		break;
	  case 'ArrowUp':
		setFocusIndex((prev) => (prev - 1 + cacheData.length) % cacheData.length);
		break;
	  case 'Escape':
		setFocusIndex(-1);
		break;
		}
	}
};
```


- [x] 검색 사이트 UI 구현

<img width="1439" alt="스크린샷 2022-11-11 오전 2 40 42" src="https://user-images.githubusercontent.com/108744804/201167811-5b951577-2390-4db1-9f4f-d72cbb16cfa2.png">

