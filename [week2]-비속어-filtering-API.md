# 비속어 filtering API

## IP 설정

네이버 클라우드 플랫폼을 이용한다.

1. 공인 IP설정

   - 서비스 사용을 위한 공인 IP설정

2. 원격접속용 포트포워딩 설정
   - putty를 이용해서 원격접속

## API사용 방법

### Installation

두가지 방법 중 하나를 선택하여 설치를 진행한다.

1. 파이썬 3.7이상 설치

   ```
   cd appropriate-filetering
   pip3 install pipenv==2018.10.13
   pipenv install
   pipenv run python api.py
   ```

2. 도커 설치

   ```
   docker pull kidevelop/appropriate-filetering
   docker run -p 5000:5000 -d kidevelop/appropriate-filetering
   ```

[설치 참고](https://github.com/hjh010501/appropriate-filetering)

### 참고

**서버 구성을 하지 않고 GitHub에 올라와있는 IP를 사용하는 방법도 있다.**

```
curl -X POST "http://104.154.113.3/chk" -H "accept: */*" -H "Content-Type: application/json" -d "{\"text\":\"욕\"}"
```

### POST

1. .json파일로 판별

```
curl -X POST "http://101.101.217.117:5000/chk" -H "accept: _/_" -H "Content-Type: application/json" -d @./test.json
```

2.  단어로 판별

```
curl -X POST "http://101.101.217.117:5000/chk" -H "accept: _/_" -H "Content-Type: application/json"-d {\"text\":\"욕\"}"
```

Ex) .json 파일 형식

```
{"text":"
ddddddddddddddddddddddd
ddddddddddddd
fffffffffffffffff
ssssssssss
테스트
ddddddd
dfffffffffff"}
```

## 입출력 형식

```
input : {"text" : "씨발"}
output : 욕
​
input : {"text" : "안녕"}
output : 욕아님
​
```

## 주의사항

- api.py파일이 실행되는 동안 욕 유무를 판단가능.
- 문장 사이에 욕이 있는 경우 판단이 안되는 경우가 있음.

```
ex) "테스트 미친 테스트" => 욕아님
```

​