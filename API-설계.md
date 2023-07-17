# API 설계

## 카카오 로그인

**요청**

POST /login-with-kakao
```js
{ "accessToken": "" }
```

**응답**

200 OK
```js
{ 
  "detail": {
    "id": 0,
    "email": "",
    "nickname": "",
    "imageUrl": ""
  }
}
```

## 애플 로그인
POST /login-with-apple

## 회원정보 수정

> {id} 부분은 POST /account 의 응답으로 오는 id를 말하는 것.

> 카카오 로그인 구현 이전에 만들어진 코드라 임시로 이렇게 해뒀으나 수정할 예정

**요청**
PUT /account/{id}
```js
{
    "nickname": "",
    "imageId": "" // imageUrl로 변경 예정
}
```

**응답**

200 OK
```js
{ 
  "detail": {
    "email": "",
    "nickname": "",
    "imageId": "" // imageUrl로 변경 예정
  }
}
```

## 회원 탈퇴
> 이 부분의 {id}도 위에서 언급한 것과 동일

**요청**
DELETE /account/{id}
```js
```

**응답**

200 OK
```js
```

## 팀 생성
> 이 부분의 {id}도 위에서 언급한 것과 동일

**요청**
POST /team/{id}
```js
{
    "content" : "열심히 할 사람 구함",
    "subject" : "스프링 프젝 구함",
    "openChatUrl" : "http://9in-proejct.chat",
    "teamTemplates" : [
        {"type" : "TEXT","question" : "의지를 말해보아라"},
        {"type" : "CHECKBOX", "question" : "열심히 할거니", "options" : "네, 아니"}
    ],
    "types" : ["KOTLIN","JAVA", "MYSQL"],
    "subjectType" : "PROJECT",
    "roles" : [
        {"name" : "프론트엔드", "requiredCount" : 2},
        {"name" : "백엔드", "requiredCount" : 3}
    ]
}
```

**응답**
200 OK
```js
{ 
  "detail": {
    "teamId": 2,
    "openChatUrl": "http://9in-proejct.chat",
    "content": "열심히 할 사람 구함",
    "subject": "스프링 프젝 구함",
    "subjectType": "PROJECT",
    "teamTemplates": [
      {
        "type": "TEXT",
        "question": "의지를 말해보아라"
      },
      {
        "type": "CHECKBOX",
        "question": "열심히 할거니",
        "options": "네, 아니"
      }
    ],
    "types": [
      "KOTLIN",
      "JAVA",
      "MYSQL"
    ],
    "roles": [
      {
        "name": "프론트엔드",
        "requiredCount": 2,
        "hiredCount": 0
      },
      {
        "name": "백엔드",
        "requiredCount": 3,
        "hiredCount": 0
      }
    ]
  }
}
```