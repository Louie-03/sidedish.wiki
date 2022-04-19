# 아침 스크럼

### 컨디션

- 도리 : 오프라인 모임, 기분이 좋습니다. 🆙,
- 쥬 : 컨디션 좋습니다. 쥬가 사준 커피 감동입니다 ☕️🧃
- 루이 : 컨디션 좋습니다.
- 쿠킴 : 컨디션 최상, 쥬 레몬에이드 잘마실게요!

### 어제 한 일

- 프론트엔드
    - 간단한 그라운드 룰 정했습니다.
- 백엔드
    - 간단한 그라운드 룰
    - 간단한 서버 아키텍처
    - 간단한 DB ERD
    - oauth는 우선순위에서 뒤로 미뤄뒀습니다.

### 오늘 할 일

- 공통
    - 기능 요구사항 분석
    - api 설계
    - 요구사항보면서 같이 생각 공유하기
- 프론트 엔드
    - 같이 공부하기
    - 개발환경 세팅
        - css 방법 툴 정하기
        - 키워드 공부
            - TDD, BDD
            - mock server
- 백엔드
    - mock api
    - 프로젝트 폴더 생성
    - db에 적용할 새로운 기술
        - 기존: 데이터 베이스 중심 개발
        - 최신: orm
    - DB ERD 구조 디테일

---

# 정기 회의

- [x]  기능 요구사항 분석
    - [ ]  프론트끼리 정리해서 얘기해보기
- [x]  Mock API Server
    - email
        - 루이 : dhdustnr0134@naver.com
        - 쥬 : jestablisher@gmail.com
        - 도리 : [2017100214@khu.ac.kr](mailto:2017100214@khu.ac.kr)
        - 쿠킴 : kukim.dev@gmail.com
- [x]  API 설계
    - [x]  분야별 회의 후 다시 얘기하기

---

## 오후 회의

1. 쿠킴의 postman mockserver 설명
2. api 설계

<aside>
💡 어디까지 서버에서 데이터를 받을까?
</aside>

- 카테고리에 타이틀에 해당하는 string 값까지 받아야할까?
    
    일단 카테고리 title은 프론트에서 정적 변수로 관리하고, 카테고리에 해당하는 음식 데이터들만 서버에서 받기로 했습니다. 
    
- 전체 데이터가 아닌 카테고리 별 API 로 구분
3. Mockup API 개발
    
    [링크 - Mockup API Server in Postman : Sids Dish](https://documenter.getpostman.com/view/11799893/Uyr7GyC1)