
## BaseURL: 

#### Mobile: 

**홈 탭** 
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| GET | [트렌딩 게임 조회하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%ED%8A%B8%EB%A0%8C%EB%94%A9-%EA%B2%8C%EC%9E%84-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | /game/trending |
| GET | [오늘의 추천 테마 전체 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EC%98%A4%EB%8A%98%EC%9D%98-%EC%B6%94%EC%B2%9C-%ED%85%8C%EB%A7%88-%EC%A0%84%EC%B2%B4-%EC%A1%B0%ED%9A%8C) | /theme|
| GET | [오늘의 추천 테마 상세 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D--%EC%98%A4%EB%8A%98%EC%9D%98-%EC%B6%94%EC%B2%9C-%ED%85%8C%EB%A7%88-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C) | /theme/:themeIdx|
| POST | [보드게임 검색 및 결과 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EA%B2%80%EC%83%89-%EB%B0%8F-%EA%B2%B0%EA%B3%BC-%EC%A1%B0%ED%9A%8C) | /game/search |
| GET | [인기 검색어 조회 (트렌딩 게임 조회하기 동일)](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%ED%8A%B8%EB%A0%8C%EB%94%A9-%EA%B2%8C%EC%9E%84-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | /game/trending |
| POST | [보드게임 추가하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0) | /game/add|
| POST | [보드게임 저장하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0) | /game/save|
| DELETE | [보드게임 저장 취소하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%A0%80%EC%9E%A5-%EC%B7%A8%EC%86%8C%ED%95%98%EA%B8%B0) | /game/save|

<br/>

**모아보기 탭** 
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| POST | [조건에 맞는 보드게임 조회하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0%5D-%EC%A1%B0%EA%B1%B4%EC%97%90-%EB%A7%9E%EB%8A%94-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | /game/filter/:pageIdx |
| GET | [보드게임 상세 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C) | /game/detail/:gameIdx|
| POST | [보드게임 후기 등록하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%ED%9B%84%EA%B8%B0-%EC%A1%B0%ED%9A%8C) | /game/review/:gameIdx|
| GET | [보드게임 후기 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%ED%9B%84%EA%B8%B0-%EC%A1%B0%ED%9A%8C) | /game/review/:gameIdx |
| GET | [선택한 보드게임과 비슷한 보드게임 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%AA%A8%EC%95%84%EB%B3%B4%EA%B8%B0%5D-%EC%9C%A0%EC%82%AC%ED%95%9C-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%A1%B0%ED%9A%8C) | /game/similar/:gameIdx|

<br/>

**마이페이지 탭** 
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| GET | [회원 정보 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80%5D-%ED%9A%8C%EC%9B%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C) | /user |
| PUT | [회원 닉네임 수정](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80%5D-%ED%9A%8C%EC%9B%90-%EC%9C%A0%EC%A0%80%EB%84%A4%EC%9E%84-%EC%88%98%EC%A0%95) | /user|
| DELETE | [회원 탈퇴](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80%5D-%ED%9A%8C%EC%9B%90-%ED%83%88%ED%87%B4) | /user|
| GET | [내가 저장한 보드게임 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80%5D-%EB%82%B4%EA%B0%80-%EC%A0%80%EC%9E%A5%ED%95%9C-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%A1%B0%ED%9A%8C) | /user/saved|
| GET | [내가 작성한 후기 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80%5D-%EB%82%B4%EA%B0%80-%ED%94%8C%EB%A0%88%EC%9D%B4%ED%95%9C-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%A1%B0%ED%9A%8C) | /user/played|

<br/>

**로그인/회원가입**
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| POST | [소셜 로그인/회원가입](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%A1%9C%EA%B7%B8%EC%9D%B8%5D-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-(Kakao,-Apple)) | /user/login|
| PUT | [회원 닉네임 수정](https://github.com/boardpedia/boardpedia-server/wiki/%5B%EB%A7%88%EC%9D%B4%ED%8E%98%EC%9D%B4%EC%A7%80%5D-%ED%9A%8C%EC%9B%90-%EC%9C%A0%EC%A0%80%EB%84%A4%EC%9E%84-%EC%88%98%EC%A0%95) | /user|

<br/>

#### Web: 

**홈 탭** 
| Method | 기능 | URL  |
| ----- |  ---- | ---- |
| GET | [트렌딩 게임 조회하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%ED%8A%B8%EB%A0%8C%EB%94%A9-%EA%B2%8C%EC%9E%84-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | /game/trending |
| GET | [오늘의 추천 테마 전체 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EC%98%A4%EB%8A%98%EC%9D%98-%EC%B6%94%EC%B2%9C-%ED%85%8C%EB%A7%88-%EC%A0%84%EC%B2%B4-%EC%A1%B0%ED%9A%8C) | /theme|
| GET | [오늘의 추천 테마 상세 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D--%EC%98%A4%EB%8A%98%EC%9D%98-%EC%B6%94%EC%B2%9C-%ED%85%8C%EB%A7%88-%EC%83%81%EC%84%B8-%EC%A1%B0%ED%9A%8C) | /theme/:themeIdx|
| POST | [보드게임 검색 및 결과 조회](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EA%B2%80%EC%83%89-%EB%B0%8F-%EA%B2%B0%EA%B3%BC-%EC%A1%B0%ED%9A%8C) | /game/search |
| GET | [인기 검색어 조회 (트렌딩 게임 조회하기 동일)](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%ED%8A%B8%EB%A0%8C%EB%94%A9-%EA%B2%8C%EC%9E%84-%EC%A1%B0%ED%9A%8C%ED%95%98%EA%B8%B0) | /game/trending |
| POST | [보드게임 추가하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0) | /game/add|
| POST | [보드게임 저장하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%A0%80%EC%9E%A5%ED%95%98%EA%B8%B0) | /game/save|
| DELETE | [보드게임 저장 취소하기](https://github.com/boardpedia/boardpedia-server/wiki/%5B%ED%99%88%5D-%EB%B3%B4%EB%93%9C%EA%B2%8C%EC%9E%84-%EC%A0%80%EC%9E%A5-%EC%B7%A8%EC%86%8C%ED%95%98%EA%B8%B0) | /game/save|

<br/>










