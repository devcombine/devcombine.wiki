
## 회원
### 회원 가입
```POST /signup```
* request
```
{
   "username" : "test",
   "password1" : "1234",
   "password2" : "1234"
}
```
* response
```
{
"message":"회원가입이 성공적으로 완료되었습니다.",
 "user_id" : "1",
 "username" : "test"
}
```

### 로그인
```POST /login```
* request
```
{
   "username" : "test",
   "password" : "1234"
}
```
* response
```
{
"message":"로그인에 성공했습니다.",
 "user_id" : "1",
 "access_token" : "{{jwt_token}}"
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
### 찜 여부
``` POST /courses/{course_id}/likes/check```
* request
```
{
   "user_id" : 1"
}
```
* response
```
{
  "check": 0
}
```
### 강의별 찜 카운트
``` POST /courses/{course_id}/likes/count```
* response
```
{
  "like_count": 5
}
```