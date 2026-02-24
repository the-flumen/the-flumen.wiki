```
/
├── 📁/server
│   ├── 📄README.md                      # Notice_Board README.md 파일
│   ├── 📄index.js                       # node.js로 작성된 웹 서버 진입점
│   ├── 📄package.json
│   ├── 📄package-lock.json
│   ├── 📄.gitignore                     # node_modules, env 등 포함되지 않게 설정요망
│   ├── 📁/config                        # 환경변수
│   │    ├── 📄config.js        
│   │    └── 📄jwt.js                    # jwt 관련 환경변수
│   ├── 📁/controllers                   # 기능 API
│   │    ├── 📄index.js        
│   │    ├── 📁User                      # 유저관련 API
│   │    │    ├── 📄index.js 
│   │    │    ├── 📄join.js              # join API
│   │    │    ├── 📄login.js             # login API
│   │    │    ├── 📄logout.js            # logout API
│   │    │    └── 📄withdrawal.js        # withdrawal API
│   │    ├── 📁MyPage                    # 마이페이지 API
│   │    │    ├── 📄index.js 
│   │    │    ├── 📄myPage.js            # myPage API
│   │    │    └── 📄editUserInfo.js      # editUserInfo API
│   │    └── 📁Boards                    # 게시판 API
│   │         ├── 📄index.js 
│   │         ├── 📄writeBoard.js        # writeBoard API
│   │         ├── 📄searchBords.js       # writeBoard API
│   │         ├── 📄getBoards.js         # getBoards API
│   │         ├── 📄viewBoard.js         # viewBoard API
│   │         └── 📄editBoard.js         # editBoard API
│   │         └── 📄deleteBoard.js       # deleteBoard API
│   ├── 📁/middlewares
│   │    ├── 📄CheckEmailForm.js         # email 양식이 맞는지 확인하는 middleware
│   │    ├── 📄CheckPassword.js          # password 조건이 맞는지 확인하는 middleware      
│   │    └── 📄checkToken.js             # JWT 검증 middleware
│   ├── 📁/migrations 
│   │    ├── 📄20210819052749-create-users.js
│   │    ├── 📄20210819065842-add-column-in-usersTable.js   
│   │    ├── 📄20210910065541-create-boards.js
│   │    └── 📄20210910070528-fk-Boards.js         
│   ├── 📁/models                        # DB 모델 파일
│   │    ├── 📄index.js
│   │    ├── 📄users.js
│   │    └── 📄boards.js
│   ├── 📁/routes
│        └── 📄☆ index.js               # 분기 파일
│   
└.gitignore                              # node_modules, env 등 포함되지 않게 설정요망
```