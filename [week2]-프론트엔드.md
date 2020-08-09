# FE파트
### 프레임 워크
 + 리액트

### 개발 환경

- react 프로젝트 생성
```
$ npx create-react-app "react-project-name"
$ npm(or yarn) start
```

- react router
```
npm i react react-dom react-router-dom
```

- matrial UI
```
// with npm
npm install @material-ui/core

// with yarn
yarn add @material-ui/core
```

### 글 목록 페이지
 ![캡처](https://user-images.githubusercontent.com/49400477/89636113-0fa70000-d8e3-11ea-83c1-570f13dc441f.PNG)
 
  + 개발 현황: material ui 의 테이블 컴포넌트 사용
  + 예시데이터를 추가해놓음 (BE 데이터 필요)
  + TODO: API 연결

 
### 글 작성 페이지

  ![](https://i.imgur.com/oneIDIT.png)
  + 개발 사항: 글 작성을 위한 기본적인 구성만을 구현
  + 현재 완료 버튼을 누르면 alert 경고창만 뜸
      + TODO: 각 인풋 필드에 있는 텍스트 값을 읽어서 BackEnd와 통신 및 글 목록 화면으로 화면이동(register.js - onClicked() 메쏘드)
  
### 글 조회 페이지
![](https://i.imgur.com/4HMNciY.png)
+ 간단한 UI 구성

### util 폴더
  + util 폴더에 axios 인스턴스 기본설정 파일 생성.

### 페이지 라우팅
  + react-router-dom 을 이용해 기본경로 설정
  + ![](https://i.imgur.com/3KyqwNO.png)


### React 문법 참고 자료
+ https://react.vlpt.us/

### 추가적으로 구현해야 할 페이지

- 메인 페이지 (Home)
> 서비스 이름과 검색 탭이 존재한다.
> 검색 탭의 경우 학교명과 입학년도가 존재하며, 드롭다운 형식으로 구현되야 한다.

- entry
> 상단에 서비스 이름, 우측에 학교명과 입학년도를 표시하며 entry와 글 목록 게시판 탭을 클릭하며 이동할 수 있는 Nav bar가 필요하다.

- 사진첩 페이지
> 현재까지 올라온 사진들을 출력한다. 사진 제목이나 태그로 검색할 수 있어야 하며 페이지 넘기는 버튼과 사진 업로드 버튼 2개가 존재한다.

- 사진 업로드 게시판
> 사진의 제목을 설정하며 얼굴 인식을 통해 인물 별로 라벨을 붙일 수 있다. 하단에 사진 첨부, 작성하기 버튼 2개가 존재한다.

- 업로드한 사진 확인 페이지
> 사진과 업로드 때 태그한 인물 정보를 함께 출력한다.

- 게시글 조회 페이지
> 게시글 목록에서 제목을 클릭하면 게시글의 내용을 확인할 수 있다.
