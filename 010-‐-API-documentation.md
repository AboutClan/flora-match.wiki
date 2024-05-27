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

# Post Application
## Make Post
Post를 작성할 때 사용되는 API.
>[POST] api/v1/post/{post_id}
*header
```
{
    "Authorization": "Bearer <access_token>"
}
```
*request
```
{
    "post_title": string,
    "post_content": string,
    "post_image": [
        Object[Image],
        Object[Image],
        ...
    ],
    "post_tag": [
        string,
        string,
        ...
    ],
}
```
*response
```
 > 201 Created
{
    "is_success": True,
    "detail": post success,
}
```

## Get Post
특정 post를 불러올 때 사용되는 API.
>[GET] api/v1/post/{post_id}
*response
```
 > 200 OK
{
    "post_id": int,
    "user_id": string,
    "post_title": string,
    "post_content": string,
    "post_image": [
        Object[Image],
        Object[Image],
        ...
    ],
    "post_tag":[
        string,
        string,
        ...
    ],
    "created_at": Datetime,
    "likes": int,
}
```

## Edit Post
특정 게시물을 수정할 때 사용되는 API.
자신이 작성한 게시물만 수정 가능.
>[PUT] api/v1/post/{post_id}
*header
```
{
    "Authorization": "Bearer <access_token>"
}
```
*request
```
{
    "post_title": string,
    "post_content": string,
    "post_image": [
        Object[Image],
        ...
    ],
    "post_tag": [
        string,
        string,
        ...
    ],
}
```
*response
```
 > 200 OK
{
    "post_id": int,
    "user_id": string,
    "post_title": string,
    "post_content": string,
    "post_image": [
        Object[Image],
        Object[Image],
        ...
    ],
    "post_tag": [
        string,
        string,
        ...
    ],
    "created_at": Datetime,
    "likes": int,
}
```

## Delete Post
특정 게시물을 삭제할 때 사용되는 API.
자신이 작성한 게시물만 삭제 가능.
>[DELETE] api/v1/post/{post_id}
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
    "detail": post delete success,
}
```
## Get User's Posts
특정 유저가 작성한 게시물을 불러올 때 사용되는 API.
>[GET] api/v1/post/posts/{user_id}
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
    "user_posts": [
        {
            "post_id": int,
            "user_id": string,
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "post_tag": [
                string,
                string,
                ...
            ],
            "created_at": Datetime,
            "likes": int,
        },
        {
            "post_id": int,
            "user_id": string,
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "post_tag": [
                string,
                string,
                ...
            ],
            "created_at": Datetime,
            "likes": int,
        },
        ...
    ]
}
```

## Get Posts
메인 페이지에 표시되는 유저 피드 게시물들을 불러올 때 사용되는 API.
Backend -> 트렌드, 추천 등등 (어떤 포스트(꽃집)들을 메인에 띄울까??)  포스트들을 불러올 알고리즘 및 cache 기능 구현 필요.
>[GET] api/v1/post/feed

## Get Badge Posts
취향뱃지 결과에 맞는 게시물들을 불러올 때 사용되는 API.
>[GET] api/v1/post/posts/{badge}
```
```
{
    "Authorization": "Bearer <access_token>"
}
```
*response
```
 > 200 OK
{
    "badge_posts": [
        {
            "post_id": int,
            "user_id": string,
            "badge": string,
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "post_tag": [
                string,
                string,
                ...
            ],
            "created_at": Datetime,
            "likes": int,
        },
        {
            "post_id": int,
            "user_id": string,
            "badge": string
            "post_title": string,
            "post_content": string,
            "post_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "post_tag": [
                string,
                string,
                ...
            ],
            "created_at": Datetime,
            "likes": int,
        },
        ...
    ]
}
```

## Search Posts
게시물들을 검색하는 데 사용되는 API.
>[GET] api/v1/post/search
??? 필터식으로 전달되는 정보, 검색어 검색 알고리즘.

## Make Like
자신이 특정 게시물에 좋아요를 누를 때 사용되는 API.
>[POST] api/v1/post/{post_id}/like
*header
```
{
    "Authorization": "Bearer <access_token>"
}
```
*response
```
 > 201 Created
{
    "is_success": True,
    "detail": "post like success"
}
```
## Cancel Like
특정 게시물에 눌렀던 좋아요를 취소할 때 사용하는 API.
>[POST] api/v1/post/{post_id}/unlike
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
    "detail": "cancel post like success"
}
```
# Review Application
## Make Review
리뷰를 작성할 때 사용되는 API.
>[POST] api/v1/review/{review_id}
*header
```
{
    "Authorization": "Bearer <access_token>"
}
```
*request
```
{   
    "review_content": string,
    "review_image": [
        Object[Image],
        Object[Image],
        ...
    ],
}
```
*response
```
 > 201 Created
{
    "is_success": True,
    "detail": review success,
}
```

## Get Review
특정 리뷰를 불러올 때 사용되는 API.
>[GET] api/v1/review/{review_id}
*response
```
 > 200 OK
{
    "review_id": int,
    "user_id": string,
    "reviewed_user": string,
    "review_content": string,
    "review_image": [
        Object[Image],
        Object[Image],
        ...
    ],
    "created_at": Datetime,
}
```

## Edit Review
특정 리뷰를 수정할 때 사용되는 API.
자신이 작성한 리뷰만 수정 가능.
>[PUT] api/v1/review/{review_id}
*header
```
{
    "Authorization": "Bearer <access_token>"
}
```
*request
```
{
    "review_content": string,
    "review_image": [
        Object[Image],
        ...
    ],
}
```
*response
```
 > 200 OK
{
    "review_id": int,
    "user_id": string,
    "reviewed_user": string,
    "review_content": string,
    "review_image": [
        Object[Image],
        Object[Image],
        ...
    ],
    "created_at": Datetime,
}
```

## Delete Review
특정 리뷰을 삭제할 때 사용되는 API.
자신이 작성한 리뷰만 삭제 가능.
>[DELETE] api/v1/review/{review_id}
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
    "detail": review delete success,
}
```
## Get User's Reviews
특정 유저가 작성한 리뷰를 불러올 때 사용되는 API.
>[GET] api/v1/review/reviews/{user_id}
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
    "user_reviews": [
        {
            "review_id": int,
            "user_id": string,
            "reviewed_user": string,
            "review_content": string,
            "review_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "created_at": Datetime,
        },
        {
            "review_id": int,
            "user_id": string,
            "reviewed_user": string,
            "review_content": string,
            "review_image": [
                Object[Image],
                Object[Image],
                ...
            ],
            "created_at": Datetime,
        },
        ...
    ]
}
```