- 예시
    
    ```
    **Given** 
      - 사용자가 처음에 페이지에 접속하고 나면, display 값이 0이다. 
    **When** 
      - 유저는 2를 클릭하고, 디스플레이에 2가 보여진다. 
      - 유저는 +를 클릭한다. 
      - 유저는 4를 클릭하고, 디스플레이에 4가 보여진다. 
      - 유저는 =를 클릭한다. 
    **Then** 
      - 디스플레이 값은 6이 된다
    ```
    

### 첫 페이지 접속

사용자 흐름

```
**Given** 
  - 사용자가 처음에 페이지에 접속하고 데이터 받아오기
	- 데이터: 기획전 음식들, 식탁을 풍성하게 하는 정갈한 밑반찬 음식들
**When** 
	- 유저가 추가 카테고리 버튼을 클릭한다. 
**Then** 
	- 카테고리 한 줄씩 보여진다. 
```

구체적인 api 설계

→ 기획전 하위 카테고리 요청 방식 백엔드한테 물어보기

→ 네비게이션: 동적으로 요청할지 템플릿에 정적으로 적어둘지 고민해보기

- 추가 카테고리 버튼을 눌렀을 땐, 인덱스 순서대로 추가 데이터 요청
- 기본이 0인데, 추가 카테고리 버튼을 눌렀을 때 기본 값 + 1해서 새로운 데이터 요청

### 프론트 단에서 보관하고 있을 상태

```json
 [
		{
			"sidedishId": 0, //number
			"image": string, //string
			"title": "새콤달콜 오징어 무침", //string
			"subTitle": "국낸산~~~", // string
			"eventType": "런칭특가", // string
			"currentPrice": 6000, // number
			"previousPrice" : 7000
		},{},{},{}
	
```

### 기획전 서브 메뉴

- 첫 페이지 접속같이 렌더링한다.

사용자흐름

```
**Given** 
  - 사용자가 처음에 페이지에 접속하고 default로 GET /event/고기반찬
**When** 
	- 유저가 서브 메뉴를 클릭한다. 
**Then** 
	- 클릭한 서브 메뉴에 따른 GET /event/{selected}
```

구체적인 api 설계

```
GET /event/고기반찬 -> default  
GET /event/${selected(number)}
```

response 

```json
 [
		{
			"sidedishId": 0, //number
			"image": string, //string
			"title": "새콤달콜 오징어 무침", //string
			"subTitle": "국낸산~~~", // string
			"eventType": "런칭특가", // string
			"currentPrice": 6000, // number
			"previousPrice" : 7000
		},{},{},{}
	]
```

### 카테고리 캐러셀

- 첫 페이지 접속같이 렌더링한다.
- 무한 캐러셀 ❌
- 0번 인덱스면 좌클릭 안 됨
- 새로운 이미지가 4개 이하일 경우, 남은 이미지 출력하고 빈공간 남겨두기

사용자 흐름

```
**Given** 
  - 첫 페이지 로딩 시 카테고리에 해당하는 데이터는 요청 받는다. 
**When** 
	- 유저가 좌/우 화살표를 클릭한다. 
**Then** 
	- 좌클릭: 기존 이미지 4개가 오른쪽으로 이동하고 새로운 이미지 4개 생성
	- 우클릭: 기존 이미지 4개가 왼쪽으로 이동하고 새로운 이미지 4개 생성
```

### 음식 상세 페이지

사용자 흐름

```
**Given** 
  - 유저가 특정 이미지를 클릭하면 해당 음식에 대한 상세 데이터 요청
**When** 
	- 닫기버튼
	- 캐럴셀 이동
	- 수량 추가
	- 이미지 추가

```

구체적인 api 설계

```
GET /sidedish/id   
```

```json
{
	 "sidedishId": 0, //number
		"image": [string,string,string], //array
		"title": "새콤달콜 오징어 무침", //string
		"subTitle": "국낸산~~~", // string
		"eventType": "런칭특가", // string
		"currentPrice": 6000, // number
		"previousPrice" : 7000
		"mileage": 60, // 
		"deliveryInfo": "전국 택배 배송", //string
		"deliveryPrice": 2500, //number, ~이상 구매시같은 정보는 백앤드랑 논의
		"exec": [
					{
						 "sidedishId": 0, //number
							"image": string, // string
							"title": "새콤달콜 오징어 무침", //st
							"currentPrice": 6000, // number
							"previousPrice" : 7000
							// 			"dicountRate": 0.05 // number -> 좀 더 고민해보기

					}, {}, {}, {}, {}
			],
		"": ,
		"": ,
		"": ,
}
```