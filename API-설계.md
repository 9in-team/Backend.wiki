# API 설계

## 카카오 로그인

**요청**

POST /login
```js
{ accessToken: "" }
```

**응답**

200 OK
```js
{ 
  details: {
    email: "",
    nickname: "",
    imageUrl: ""
  }
}
```


401 Unauthorized
```js
{ errorMessage: "accessToken이 유효하지 않습니다." }
```