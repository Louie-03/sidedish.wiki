### Mockup API 도입 이유

**상황**  
반찬가게 웹 개발 프로젝트를 시작됐다. 기획서만 주어졌다. API, DB 설계할 시간 없이 프론트, 백엔드 개발이 시작됐다.  

**문제**  
API, DB 설계안 없이 시작하다 보니 프론트 개발자는 단순 view, 디자인을 그릴 수 있었지만 비즈니스 로직을 구현할 수 없었다. API 서버가 없기 때문이다. 백엔드 입장에서 당장 API 서버를 제공해주고 싶었지만 API, DB 설계할 시간과 서버 구현할 시간도 필요했다.  

**해결**  
Mockup API Sever를 도입하기로 했다. Mockup API는 코딩없이 비교적 간단하게 만들 수 있었기에 프론트엔드와 함께 설계하며 만들 수 있었다. 백엔드 입장에서 프론트엔드가 원하고 필요한 API 피드백을 빠르게 받을 수 있고, 프론트엔드는 실 API 서버 배포 전에도 개발을 할 수 있다는 이점을 가질 수 있다.  

**기술선택**  

postman mockserver, node.js(JSON Server), node.js(express) 기술 중 프론트가 JS를 사용하기에 node도 고려했으나, postman의 손쉬운 사용과 외부 접속가능, API 문서화 제공해주기에 postman을 선택하게되었다.

### 구현

[Side Dish 웹 애플리케이션 - Mockup API Server in Postman](https://documenter.getpostman.com/view/11799893/Uyr7GyC1)
