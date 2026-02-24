# 📜 API

## Common Error
  - 404 : Not Found
  - 500 : Internal Server Error

<br>
<br>


# 📃 **USERS**

#### **TABLE : Users**

| Field     | Type         | Null |   Key   | Default | Extra          |
| --------- | ------------ | ---- | ------- | ------- | -------------- |
| id        | int          | NO   | PRI, FK | NULL    | auto_increment |
| nickname  | varchar(255) | NO   |         | NULL    |                |
| email     | varchar(255) | NO   |         | NULL    |                |
| password  | varchar(255) | NO   |         | NULL    |                |
| createdAt | datetime     | NO   |         | NULL    |                |
| updatedAt | datetime     | NO   |         | NULL    |                |

***
### 📬 **GET**

- Endpoint : **[GET]**  /user/mypage `인증`
- Description: 회원정보
- Response Example:
```js
{
    "email": "assignment@example.com",
    "nickname": "팬더",
    "password": "abc123"
}
```
- ERROR : 
    - 인증 정보가 없을 경우 `401`
    - 비밀번호가 틀렸을 경우 `403`

***

### 📫 **POST**

- Endpoint : **[POST]** /user/join
- Description: 유저가 회원가입을 했을 때, 회원정보를 데이터베이스에 저장한다. input 값은 `email, nickname, password`를 받는다. 중복되는 값은 `email`로 구분한다.
- Request Example:
```js
{
    "email": "assignment@example.com",
    "nickname": "팬더",
    "password": "abc123"
}
```
- Response Example:
```js
{
    "data": "OK"
}
```
- ERROR : 
    - 이미 이메일이 존재할 경우 `403`
    - 이메일, 닉네임, 비밀번호 컬럼이 비었을 경우 `400`
    - 닉네임이 10자 초과인 경우 `403`
    - 비밀번호에 영문과 숫자가 포함되지 않았을 경우 `403`

***

- Endpoint : **[POST]** /user/login
- Description: 유저가 로그인을 했을 때, 회원정보를 데이터베이스에서 확인한다.
- Request Example:
```js
{
    "email": "assignment@example.com",
    "password": "abc123"
}
```
- Response Example:
```js
{
    "token": "eyV1QiLCJhbGciOiJIUzUxM..",
    "user": {
        "id": 1,
        "email": "assignment@example.com",
        "nickname": "팬더",
        ...
    }
}
```
- ERROR : 
    - 존재하지 않은 이메일일 경우 `403`
    - 비밀번호가 틀렸을 경우 `403`


***

### 📭 **DELETE**

- Endpoint : **[DELETE]**   /user/logout `인증`
- Description: 토큰을 삭제한다.
- ERROR : 
- Response Example:
```js
{
	"data": "OK"
}
```
- ERROR : 
    - 인증 정보가 없을 경우 `401`

***

- Endpoint : **[DELETE]**   /user/withdraw `인증`
- Description: Users DB에서 데이터를 삭제한다.
- Response Example:
```js
{
	"data": "OK"
}
```
- ERROR : 
    - 인증 정보가 없을 경우 `401`
***

### 📪 **UPDATE**

- Endpoint : **[UPDATE]**   /user/update `인증`
- Description: Users DB에서 데이터를 변경한다.
- Request Example:
```js
{
    "nickname": "팬더",
    "password": "abc123"
}
```
- Response Example:
```js
{
    "token": "eyV1QiLCJhbGciOiJIUzUxM..",
    "user": {
        "id": 1,
        "email": "assignment@example.com",
        "nickname": "팬더",
        ...
    }
}
```
- ERROR : 
    - 이미 이메일이 존재할 경우 `403`
    - 비밀번호가 틀렸을 경우 `403`


<br>
<br>

***

# 📃 **BOARD**

#### **TABLE : Boards**

| Field     | Type         | Null | Key | Default | Extra          |
| --------- | ------------ | ---- | --- | ------- | -------------- |
| id        | int          | NO   | PRI | NULL    | auto_increment |
| userId    | int          | NO   | FK  | NULL    |                |
| title     | varchar(255) | NO   |     | NULL    |                |
| content   | varchar(255) | NO   |     | NULL    |                |
| likes     | int          | NO   |     | NULL    |                |
| replys    | int          | NO   |     | NULL    |                |
| createdAt | datetime     | NO   |     | NULL    |                |
| updatedAt | datetime     | NO   |     | NULL    |                |

***
### 📬 **GET**


- Endpoint : **[GET]**  /user/boards `인증`
- Description:
    - 내가 작성한 게시글을 가지고 온다.
    - 10개 가지고 오고 10개 이상될 경우 다음 페이지로 넘어간다. 
    - 만약 게시물이 없을 시 빈 배열을 반환한다.
- Response Example:
```js
[
  {
    "id": 1,
    "userId" : 1,
    "title": "제목입니다1"
    "likes": 0,
    "createdAt": "2021-08-01T06:02:00.000Z"
  },
   {
    "id": 2,
    "userId" : 1,
    "title": "제목입니다2"
    "likes": 0,
    "createdAt": "2021-08-01T06:02:00.000Z"
  },
  ...
   {
    "id": 10,
    "userId" : 1,
    "title": "제목입니다10"
    "likes": 0,
    "createdAt": "2021-08-01T06:02:00.000Z"
  },
]
```
***
- Endpoint : **[GET]** /user/boards/:id `인증`
- Description: 
    - 내가 작성한 글 중에서 클릭한 id의 내용을 가지고 온다. 
    - 만일 로그인했고, 해당 유저가 게시물에 좋아요를 눌렀을 경우 isLike는 true 값을 가집니다.
    - 로그인을 하지 않았거나, 로그인 했어도 좋아요를 누르지 않았을 경우 isLike는 false 값을 가집니다.
    - 달린 리플이 없으면 reply에는 빈 배열을 출력한다.

- Response Example:
```js
{
    "id": 1,
    "userId" : 1,
    "user": {
        "nickname": "팬더"
    },
    "title": "제목입니다1",
    "content": "내용입니다1",
    "likes": 0,
    "isLike": false,
    "replys": 2,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" : {
        "userId": 2,
        "nickname": {
            "River"
        },
        "content": "댓글입니다1",
        "likes": 1,
        "isLike": true,
    },{
        "userId": 3,
        "nickname": {
            "park"
        },
        "content": "댓글입니다2",
        "likes": 0,
        "isLike": false,
    },
}
```

***

- Endpoint : **[GET]**  /boards/
- Description: 
    - 지금까지 생성된 모든 게시물을 불러온다. 
    - 만약 게시물이 없을 시 빈 배열을 반환한다.
    - 달린 리플이 없으면 reply에는 빈 배열을 출력한다.
- Response Example:
```js
[
  {
    "id": 2,
    "userId" : 1,
    "user": {
        "nickname": "팬더"
    },
    "title": "제목입니다1",
    "likes": 0,
    "createdAt": "2021-08-01T06:02:00.000Z"
  },
  {
    "id": 1,
    "userId" : 2,
    "user": {
        "nickname": "River"
    },
    "title": "제목입니다2",
    "likes": 1,
    "createdAt": "2021-08-01T02:02:00.000Z"
  }
]
```
***
- Endpoint : **[GET]** /boards/:id
- Description:  
    - 해당 id를 가진 게시물을 반환.  
    - 로그인 and 접속유저가 게시물에 좋아요를 눌렀으면 isLike는 true 값을 갖는다.  
    - 로그인을 하지 않았거나, 로그인을 했다손치도라도 게시물에 좋아요가 안 눌려 있으면 isLike는 false 값을 갖는다. 

- Response Example:
```js
{
    "id": 1,
    "userId" : 1,
    "user": {
        "nickname": "팬더"
    },
    "title": "제목입니다1",
    "content": "내용입니다1",
    "likes": 0,
    "isLike": false,
    "replys": 2,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" : {
        "userId": 2,
        "nickname": {
            "River"
        },
        "content": "댓글입니다1",
        "likes": 1,
        "isLike": true,
    },{
        "userId": 3,
        "nickname": {
            "park"
        },
        "content": "댓글입니다2",
        "likes": 0,
        "isLike": false,
    },
}
```

***

### 📫 **POST**

- Endpoint : **[POST]** /boards `인증`
- Description: 게시물을 생성하되, 토크닝 없을 경우 에러 반환
- Request Example:
```js
{
	"title": "제목입니다",
	"content": "내용입니다"
}
```
- Response Example:
```js
{
    "id": 1,
    "userId" : 1,
    "user": {
        "nickname": "팬더"
    },
    "title": "제목입니다",
    "content": "내용입니다",
    "likes": 0,
    "isLike": false,
    "replys": 0,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" :[]
}
```

- ERROR : 
    - 제목이 없을 경우 `400`
    - 내용이 없을 경우 `400`
    - 제목이 30자 넘어갈 경우 `403`
    - 인증 정보가 없을 경우 `401`

***


### 📪 **UPDATE**


- Endpoint : **[UPDATE]**   /user/boards/:id/update `인증`
- Description: 
    - boards DB에서 데이터를 변경한다.
    - 달린 리플이 없으면 reply에는 빈 배열을 출력한다.
- Request Example:
```js
{
	"title": "수정된 제목입니다",
	"content": "수정된 내용입니다"
}
```
- Response Example:
```js
{
    "id": 1,
    "userId" : 1,
    "user": {
        "nickname": "팬더"
    },
    "title": "수정된 제목입니다",
    "content": "수정된 내용입니다",
    "likes": 0,
    "isLike": false,
    "replys": 2,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" : {
        "userId": 2,
        "nickname": {
            "River"
        },
        "content": "댓글입니다1",
        "likes": 1,
        "isLike": true,
    },{
        "userId": 3,
        "nickname": {
            "park"
        },
        "content": "댓글입니다2",
        "likes": 0,
        "isLike": false,
    },
}
```
- ERROR : 
    - 제목이 없을 경우 `400`
    - 내용이 없을 경우 `400`
    - 제목이 30자 넘어갈 경우 `403`
    - 인증 정보가 없을 경우 `401`


***

- Endpoint : **[Update]**   /boards/:id/update `인증`
- Description: 
    - boards DB에서 데이터를 변경한다.
    - 달린 리플이 없으면 reply에는 빈 배열을 출력한다.
- Request Example:
```js
{
	"title": "수정된 제목입니다",
	"content": "수정된 내용입니다"
}
```
- Response Example:
```js
{
    "id": 1,
    "userId" : 1,
    "user": {
        "nickname": "팬더"
    },
    "title": "수정된 제목입니다",
    "content": "수정된 내용입니다",
    "likes": 0,
    "isLike": false,
    "replys": 2,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" : {
        "userId": 2,
        "nickname": {
            "River"
        },
        "content": "댓글입니다1",
        "likes": 1,
        "isLike": true,
    },{
        "userId": 3,
        "nickname": {
            "park"
        },
        "content": "댓글입니다2",
        "likes": 0,
        "isLike": false,
    },
}
```
- ERROR : 
    - 제목이 없을 경우 `400`
    - 내용이 없을 경우 `400`
    - 제목이 30자 넘어갈 경우 `403`
    - 인증 정보가 없을 경우 `401`


***


### 📭 **DELETE**

- Endpoint : **[DELETE]**   /boards/:id `인증`
- Description: 로그인한 유저가 본인 게시글을 삭제한다.
- ERROR : 
- Response Example:
```js
{
	"data": "OK"
}
```
- ERROR : 
    - 인증 정보가 없을 경우 `401`
    - 해당 게시물의 작성자가 아닐 경우 `401`
    - 제목이 30자 넘어갈 경우 `403`
    - 해당 번호의 게시물이 없을 경우 `404`



<br>
<br>

***

# 📃 **Users like Posts**

#### **TABLE : BoardsLike**

| Field     | Type         | Null | Key | Default | Extra          |
| --------- | ------------ | ---- | --- | ------- | -------------- |
| id        | int          | NO   | PRI | NULL    | auto_increment |
| userId    | int          | NO   | FK  | NULL    |                |
| postId    | int          | NO   | FK  | NULL    |                |
| createdAt | datetime     | NO   |     | NULL    |                |
| updatedAt | datetime     | NO   |     | NULL    |                |


### 📬 **GET**

- Endpoint : **[GET]** /user/like/`n` `인증`
- Description:
    - 좋아요를 누른 게시물을 가지고 온다.
    - 한페이지에 10개의 최대 10개의 게시물을 가지고 올 수 있고, 나머지는 다음페이지에 가도록 한다.
- Response Example:
```js
{
    {
        "id": 1,
        "userId" : 2,
        "user": {
            "nickname": "팬더"
        },
        "title": "제목입니다",
        "likes": 1,
        "isLike": true,
        "createdAt": "2021-08-01T02:02:00.000Z"
    },
    {
        "id": 2,
        "userId" : 3,
        "user": {
            "nickname": "River"
        },
        "title": "제목입니다1",
        "likes": 1,
        "isLike": true,
        "createdAt": "2021-08-01T02:02:00.000Z"
    },
}

```
- ERROR : 
    - 인증 정보가 없을 경우 `401`

***

### 📫 **POST**

- Endpoint : **[POST]** /boards/:id/like `인증`
- Description:
    - 좋아요를 누르는 기능이다. 하지만 좋아요 취소와, 좋아요 중복 카운드는 안된다.
    - 로그인 and 유저가 게시물 좋아요를 눌렀으면 isLike는 true 값으로.
    - 로그인 X or 유저가 게시물에 좋아요를 누르지 않았으면 isLike는 true 값으로.
    - 달린 리플이 없으면 reply에는 빈 배열을 출력한다.

- Response Example:
```js
{
    "id": 1,
    "userId" : 1,
    "user": {
        "nickname": "팬더"
    },
    "title": "제목입니다",
    "content": "내용입니다",
    "likes": 1,
    "isLike": true,
    "replys": 2,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" : {
        "userId": 2,
        "nickname": {
            "River"
        },
        "content": "댓글입니다1",
        "likes": 1,
        "isLike": true,
    },{
        "userId": 3,
        "nickname": {
            "park"
        },
        "content": "댓글입니다2",
        "likes": 0,
        "isLike": false,
    },
}

```
- ERROR : 
    - 인증 정보가 없을 경우 `401`


<br>
<br>

***

# 📃 **Reply**

#### **TABLE : Reply**

| Field     | Type         | Null | Key | Default | Extra          |
| --------- | ------------ | ---- | --- | ------- | -------------- |
| id        | int          | NO   | PRI | NULL    | auto_increment |
| userId    | int          | NO   | FK  | NULL    |                |
| postId    | int          | NO   | FK  | NULL    |                |
| parentId  | int          | NO   | FK  | NULL    |                |
| content   | varchar(255) | NO   |     | NULL    |                |
| likes     | int          | NO   |     | NULL    |                |
| createdAt | datetime     | NO   |     | NULL    |                |
| updatedAt | datetime     | NO   |     | NULL    |                |


### 📬 **GET**

- Endpoint : **[GET]** /user/comment `인증`
- Description:
    - 작성한 리플을 모두 다 가지고 온다.
    - 한페이지에 10개의 최대 10개의 게시물을 가지고 올 수 있고, 나머지는 다음페이지에 가도록 한다.

- Response Example:
```js
{
    {
        "id": 1,
        "userId" : 1,
        "content": "댓글입니다.1",
        "createdAt": "2021-08-01T02:02:00.000Z"
    },
    {
        "id": 1,
        "userId" : 1,
        "content": "댓글입니다.2",
        "createdAt": "2021-08-01T02:02:00.000Z"
    },
}

```
- ERROR : 
    - 인증 정보가 없을 경우 `401`

***

### 📫 **POST**

- Endpoint : **[POST]** /boards/:id/comment `인증`
- Description:
    - 특정 게시물에 댓글을 단다.

- Request Example:
```json
{
	"content": "댓글입니다"
}
```

- Response Example:
```json
{
    "id": 1,
    "userId" : 1,
    "boardId" : 1,
    "parentId" : null,
    "user": {
        "nickname": "팬더"
    },
    "title": "제목입니다",
    "content": "내용입니다",
    "likes": 1,
    "isLike": true,
    "replys": 1,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" : {
        "userId": 2,
        "nickname": {
            "River"
        },
        "content": "댓글입니다",
        "likes": 0,
        "isLike": false,
    }
}

```
- ERROR : 
    - 인증 정보가 없을 경우 `401`
***

### 📪 **UPDATE**

- Endpoint : **[UPDATE]** /boards/:id/comment `인증`
- Description:
    - 특정 게시물에 댓글을 수정한다.

- Request Example:
```json
{
	"content": "수정된 댓글입니다"
}
```

- Response Example:
```json
{
    "id": 1,
    "userId" : 1,
    "boardId" : 1,
    "parentId" : null,
    "user": {
        "nickname": "팬더"
    },
    "title": "제목입니다",
    "content": "내용입니다",
    "likes": 1,
    "isLike": true,
    "replys": 1,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" : {
        "userId": 2,
        "nickname": {
            "River"
        },
        "content": "수정된 댓글입니다",
        "likes": 0,
        "isLike": false,
    }
}

```
- ERROR : 
    - 인증 정보가 없을 경우 `401`

***
### 📭 **DELETE**

- Endpoint : **[DELETE]** /boards/:id/comment `인증`
- Description: 로그인한 유저가 본인 댓글을 삭제한다.
- ERROR : 
- Response Example:
```js
{
	"data": "OK"
}
```
- ERROR : 
    - 인증 정보가 없을 경우 `401`
    - 해당 댓글의 작성자가 아닐 경우 `401`
    - 해당 번호의 게시물에 댓글이 없을 경우 `404`


<br>
<br>

***

# 📃 **Users like Replys**

#### **TABLE : ReplysLike**

| Field     | Type         | Null | Key | Default | Extra          |
| --------- | ------------ | ---- | --- | ------- | -------------- |
| id        | int          | NO   | PRI | NULL    | auto_increment |
| userId    | int          | NO   | FK  | NULL    |                |
| postId    | int          | NO   | FK  | NULL    |                |
| createdAt | datetime     | NO   |     | NULL    |                |
| updatedAt | datetime     | NO   |     | NULL    |                |


### 📫 **POST**

- Endpoint : **[POST]** /boards/:id/comment/like `인증`
- Description:
    - 좋아요를 누르는 기능이다. 하지만 좋아요 취소와, 좋아요 중복 카운드는 안된다.
    - 로그인 and 유저가 게시물 좋아요를 눌렀으면 isLike는 true 값으로.
    - 로그인 X or 유저가 게시물에 좋아요를 누르지 않았으면 isLike는 true 값으로.

- Response Example:
```js
{
    "id": 1,
    "userId" : 1,
    "user": {
        "nickname": "팬더"
    },
    "title": "제목입니다",
    "content": "내용입니다",
    "likes": 1,
    "isLike": true,
    "replys": 2,
    "createdAt": "2021-08-01T02:02:00.000Z",
    "reply" : {
        "userId": 2,
        "nickname": {
            "River"
        },
        "content": "댓글입니다1",
        "likes": 1,
        "isLike": true,
    },{
        "userId": 3,
        "nickname": {
            "park"
        },
        "content": "댓글입니다2",
        "likes": 1,
        "isLike": true,
    },
}

```
- ERROR : 
    - 인증 정보가 없을 경우 `401`
