# Base Response Type 

```typescript
// Response<T>

{
  header : {
    statusCode : String,
    message : String
  }, 
  body : T
}
```

# 회원
* 로그인 : `POST /login`
* 로그아웃 : `POST /logout`
* 회원가입 : `POST /join`
* 이메일 조회 : `
