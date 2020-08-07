# 중요한 단어 태그 추출📌

---

## AWS COMPREHEND 사용하기 ✅

---

### AWS 회원가입 ✅

---

### AWS 자격증명 생성 ✅

회원가입이 끝나면 <b><i>서비스 - IAM</i></b> 에 들어갑니다.

![IAM](https://user-images.githubusercontent.com/28282793/89628269-06179b00-d8d7-11ea-8377-0b1fa4a8f0ad.png)

---

<b><i>사용자 - 사용자 추가</i></b>를 통해 사용자를 추가합니다.

![IAM-2](https://user-images.githubusercontent.com/28282793/89628277-0879f500-d8d7-11ea-92f4-33cc93001561.png)

---

입력사항을 입력해주시고
<b><i>프로그래밍 방식 액세스</i></b>에 체크해줍니다. (SDK를 사용하기 위함입니다)
![IAM-3](https://user-images.githubusercontent.com/28282793/89628281-09ab2200-d8d7-11ea-8c22-da56b3439c4e.PNG)

---

권한 설정에서 <b><i>그룹에 사용자 추가 / 기존 정책 직접 연결</i></b>을 클릭합니다.

![IAM-4](https://user-images.githubusercontent.com/28282793/89628283-09ab2200-d8d7-11ea-84eb-0f92ba10bbc3.PNG)

---

검색창에 <b>Comprehend - ComprehendFullAccess</b>로 권한을 줍니다.

![IAM-5](https://user-images.githubusercontent.com/28282793/89628286-0a43b880-d8d7-11ea-944d-a7d55625fffa.PNG)

---

기타 입력사항들을 입력하시면 사용자가 추가됨과 함께
<b>액세스키, 비밀 액세스 키</b>를 알 수 있습니다
.csv파일로 받으면 됩니다.
(이 키들은 API를 사용하는데 필요한 키이므로 외부로 유출되지 않게 보존하셔야 합니다.)

![IAM-6](https://user-images.githubusercontent.com/28282793/89629653-247e9600-d8d9-11ea-9781-d62a0844bcf0.png)

### aws-sdk 설치 ✅

---

`npm install aws-sdk`

명령어를 통해 aws-sdk를 설치합니다.

#### aws-sdk 환경설정

```
AWS.config.update({
  region: "ap-northeast-2",
  accessKeyId: access.aws_access_key_id,
  secretAccessKey: access.aws_secret_access_key,
});
```

##### aws sdk를 동작시키기위한 환경 설정 입니다.

##### accessKeyId 와 secretAccessKey 에 각각에 해당하는 값을 넣어주시면 됩니다.

```
const params = {
  LanguageCode: "ko",
  Text: "수원 영덕고등학교 홍길동 찾는다.",
};
```

##### test용으로 만든 문장입니다.

```
const comprehend = new AWS.Comprehend();

const getTags = (string) => {
  return new Promise((resolve, reject) => {
    comprehend.detectEntities(string, (err, data) => {
      if (err) console.log(err, err.stack);
      // an error occurred
      else {
        // console.log(data)
        const tags = data.Entities.reduce((tag, data) => {
          const { Score, Type, Text, BeginOffset, EndOffset } = data;
          const condition =
            Score > 0.5 &&
            ["PERSON", "LOCATION", "ORGANIZATION"].includes(Type);
          if (condition) tag.push({ score: data.Score, text: data.Text });
          return tag;
        }, []);
        resolve(tags);
      }
    });
  });
};

getTags(params)
  .then((tags) =>
    tags.sort((a, b) => b.score - a.score).map((value) => value.text)
  )
  .then((tags) => console.log(tags));
```

##### API를 요청해서 자연어 처리

##### 비동기 콜백을 Promise 를 사용해서

##### 필요한 데이터 추출 후 정확도순으로 정렬 한 코드입니다.

##### API를 요청하는 코드입니다.

```
const comprehend = new AWS.Comprehend();

comprehend.detectEntities(params, function (err, data) {
  if (err) console.log(err, err.stack);
  // an error occurred
  else console.log(data); // successful response
});
```

##### comprehend 객체를 만들어서 detectEntities 메서드로 매개변수를 넘겨주면 data 형태로 받는 형식입니다.

---

### 실행 결과 ✅

![image (1)](https://user-images.githubusercontent.com/28282793/89630723-b89d2d00-d8da-11ea-8d97-d10b304d17bc.png)

![실행결과 2](https://user-images.githubusercontent.com/28282793/89628335-20ea0f80-d8d7-11ea-956b-305ed8b5e5b1.PNG)