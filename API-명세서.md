
## 회원
### 회원 가입
```POST /join```
* request
```
{
   "Id" : "test@gmail.com",
   "password" : "1234",
   "username" : "abc"
}
```
* response
```
{
"message":"회원가입이 성공적으로 완료되었습니다.",
 "user_id" : "1",
 "username" : "abc"
}
```

### 로그인
```POST /login```
* request
```
{
   "Id" : "test@gmail.com",
   "password" : "1234"
}
```
* response
```
{
"message":"로그인에 성공했습니다.",
 "user_id" : "1",
 "access_token" : "?"
}
```
### 로그아웃
```POST /logout```
* response
```
{
"message":"로그아웃에 성공했습니다."
}
```

## 찜 기능
### 찜하기
```POST /courses/{course_id}/likes```
* request
```
{
   "user_id" : 1"
}
```
* response
```
201 OK
```
### 찜 취소하기
``` POST /courses/{course_id}/dislikes```
* request
```
{
   "user_id" : 1"
}
```
* response
```
202 OK
```

