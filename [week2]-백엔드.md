## 백엔드 README

[백엔드 README 바로가기](https://github.com/boostcamp-2020/relay_11/blob/master/server/README.md)

## 진행 상황

|      | 진행 상황                                                    |
| ---- | ------------------------------------------------------------ |
| ✅    | Typescript 설정 → 엄격한 타입 검사를 한다.                   |
| ✅    | Eslint 설정 완료 → airbnb-typescript 스타일                  |
| ✅    | commit 할 때, 린트 규칙 강제 → 동일한 코드 형식을 갖는다.    |
| ✅    | npm run start → ts-node 로 어플리케이션 실행                 |
| ✅    | npm run dev → ts-node-dev 로 바뀐 파일이 있으면 자동으로 respawn 한다. |
| ✅    | Docker-compose 설정 → 도커를 통한 편리한 데이터베이스 관리   |
| ✅    | TypeORM 설정 → 로컬 디비 접근 가능                           |
| ❌    | School API                                                   |
| ❌    | EnrollYear API                                               |
| ✅    | Post API                                                     |



## 기술 스택 및 라이브러리

### [Node.js](https://nodejs.org/en/)

이거 모르면 간첩입니다.

### [Typescript](https://www.typescriptlang.org/docs)

지금까지 Javascript로 코딩하느라 힘드셨죠? 신세계를 만나보세요 (~~드루와~~).
Javascript랑 다르게 타입이 있는 언어랍니다. 결국엔 Javascript로 트랜스파일링 되는건 함정~

> - [Typescript의 소개와 개발 환경 구축](https://poiemaweb.com/typescript-introduction)
> - [타입스크립트, 써야 할까?](https://hyunseob.github.io/2018/08/12/do-you-need-to-use-ts/)

### [Koa](https://koajs.com/)

Express 와 같은 웹 프레임워크입니다. Express 보다 가볍고, `Async/Await` 을 지원한다고 해요. 자세한 사항은 밑에 자료 보시면 됩니다!

> - [Koa vs Express 비교 (2020)](https://devlog-h.tistory.com/13)
> - [Node.js 웹 어플리케이션 프레임워크? express vs koa](https://velog.io/@noyo0123/express-vs-koa-qyk24lsozz)
> - [Express, Koa, Hapi 장단점 비교](https://edykim.com/ko/post/express-koa-hapi-pros-and-cons-comparison/)

### [TypeORM](https://typeorm.io/#/)

객체와 관계형 데이터베이스를 연결해주는 Typescript의 ORM 입니다! 우리 객체지향 배웠으니까 객체지향 중심으로 엔티티를 생성해봐요!

> - [Typescript을 사용해 TypeOrm 시작하기](https://medium.com/@hckcksrl/typescript%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%B4-typeorm-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0-cb7140b69c6c)
> - [TypeORM 시작하기](https://velog.io/@josworks27/typeORM-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0)

