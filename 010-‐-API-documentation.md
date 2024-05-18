모든 request, response form format은 JSON이다.

### Possible Success Status-Code(HTTP):
    * 200 OK: 요청이 성공적으로 처리되었음.
    * 201 Created: 클라이언트가 리소스를 생성하도록 요청했고, 요청이 성공적으로 처리되었음.
    * 204 No Content: 요청이 성공적으로 처리되었지만 응답 본문에 추가적인 콘텐츠가 없음.
    * 400 Bad Request: 잘못된 자원을 사용하여 API를 호출했을 때 나오는 Err.
    * 401 Unauthorize: 유저 정보를 파악할 수 없을 때 나오는 Err.(보통 헤더에 유저 
    * access_token을 미포함 혹은 잘못된 형식으로 제공했을 때 나옴)
    * 404 Not Found: API URL이 잘못되었을 때 나오는 Err.
    * 500 Internal Server Error: 서버가 작동하지 않을 때 나오는 Err.

# User Applicaton
## User Login
유저의 로그인에 사용되는 API.
> [POST] api/v1/user/login

* request

```
{
    "email": string,
    "password": string,
}
```

* response

```
> 200 OK
 {
    "access_token": string,
    "refresh_token": string,

    "user": {
        "user_id": string,
        "nickname": string,
        "profile_image": Object[Image],
        "comment" : string,
        "email": string,
        "address" : string,
        "badge" : string,
    }
 }
```

## User Logout
유저의 로그아웃에 사용되는 API.
> [POST] api/v1/user/logout

*request

```
{
    "refresh": string  // 유저의 refresh token. 로그아웃이 되고 나면 해당 token은 black list db에 업로드 된다.
}
```

*response
```
> 200 OK
{
    "detail": "Successfully logged out."
}
```

## JWT Verify
JWT(JSON Web Token)을 검증하는 데 사용되는 API.
>[POST] api/v1/user/token/verify

*request
```
{
    "token": string
}
```

*response
```
> 200 OK
```

## JWT Refresh
JWT(JSON Web Token)을 새로 발급받을 때 사용하는 API.
>[POST] api/v1/user/token/refresh

*request
```
{
    "refresh": string
}
```

*response
```
 > 200 OK
{
    "access": string,
    "refresh": string,
}
```

## User Register
회원가입 시 사용되는 API.
>[POST] api/v1/user/register

*request
```
{
    "nickname": string,
    "email": string,
    "password": string,
    "address" : string,
}
```

*response
```
 > 201 Created
{
    "is_success": True,
    "detail": register success,
}

 > 400 Bad Request
{
    "is_success": False,
    "detail": User exist.,
}
```

## Get User Profile
개별 유저의 프로필을 검색하는 데 사용되는 API.
>[GET] api/v1/user/{user_id}/profile

*header
```
{
    "Authorization": "Bearer <access_token>"
}
```

*response
```
 > 200 OK
{
    "user_id": string,
    "nickname": string,
    "profile_image": Object[Image],
    "comment" : string,
    "badge" : string,
}
```

## Search User
유저를 검색하는 데 사용되는 API.
>[GET] api/v1/user/search

*header
```
{
    "Authorization": "Bearer <access_token>"
}
```

*request
```
{
    "nickname": string,
}
```

*response
``` 
> 200 OK
{
    "searched_users": [
        {
            "user_id": string,
            "nickname": string,
            "profile_image": Object[Image],
            "comment" : string,
        },
        {
            "user_id": string,
            "nickname": string,
            "profile_image": Object[Image],
            "comment" : string,
        },
        ...
    ]
}
```

## Edit User Profile
유저의 프로필을 수정하는 데 사용되는 API.
본인의 프로필만 변경 가능함.
>[PUT] api/v1/user/{user_id}/profile

*header
```
{
    "Authorization": "Bearer <access_token>"
}
```

*request
```
{
    "nickname": string,
    "profile_image": Object[Image],
    "comment" : string,
    "address" : string,
}
```

*response
```
 > 200 OK
{
    "is_success": True,
    "detail": profile edit success,
}
```

## User Delete
유저 탈퇴 시 사용되는 API.
본인 계정만 탈퇴 가능.
>[DELETE] api/v1/user/{user_id}/withdrawal

*header
```
{
    "Authorization": "Bearer <access_token>"
}
```

*response
```
 > 204 No Content
{
    "is_success": True,
    "detail": user deleted,
}
```

## Edit User Badge
유저 뱃지 수정 시 사용되는 API.
결과에 따라 유저가 등록 원할 때만 뱃지 등록.
>[PUT] api/v1/user/{user_id}/badge

*header
```
{
    "Authorization": "Bearer <access_token>"
}
```

*request
```
{
    "badge" : string,
}
```

*response
```
 > 200 OK
{
    "is_success": True,
    "detail": badge edit success,
}
```

###Post Application
##Make Post
Post를 작성할 때 사용되는 API.



