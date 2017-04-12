### GET /api/article/

> 获取所有文章

#### Query Params

key|description
----|------
limit | 一页显示的文章数
page | 文章页数

#### Responent

```json
{
  "article": [
    {
      "_id": "58eb7e81035eaa3bf0c9e92b",
      "slug": "a-si-dun-fa-si-di-fen",
      "md": "```js\n\"use strict\";\nconst express = require('express');\nconst app = express();\nconst bodyParser = require('body-parser');\nconst morgan = require('morgan');\nconst router = require(\"./public/router\");\nconst session = require('express-session');\nconst MongoStore = require('connect-mongo')(session);\nconst config = require(\"./settings\");\nvar path = require('path')\n\n// 日志\nconst winston = require('winston');\nconst expressWinston = require('express-winston');\n\napp.use(session({\n    secret: 'wanan',\n    name: 'wanan',   //这里的name值得是cookie的name，默认cookie的name是：connect.sid\n    resave: false,\n    saveUninitialized: true,\n    cookie: {maxAge: 1000 * 60 * 60 * 24 * 30},//30 days\n    store: new MongoStore({\n        url: \"mongodb://\"+config.host+\":\"+config.port+\"/\"+config.db,\n    })\n}));\n\n\n// 日志\n/*app.all(\"*\", function (req, res, next) {\n    res.header('Access-Control-Allow-Origin', '*');\n    res.header(\"Access-Control-Allow-Headers\", \"Content-Type,Content-Length, Authorization, Accept,X-Requested-With\");\n    res.header(\"Access-Control-Allow-Methods\",\"PUT,POST,GET,DELETE,OPTIONS\");\n    if (req.method == 'OPTIONS') {\n        res.send(200);\n    } else {\n        next();\n    }\n});*/\n\napp.use(expressWinston.logger({\n  transports: [\n    new (winston.transports.Console)({\n      json: true,\n      colorize: true\n    }),\n    /*new winston.transports.File({\n      filename: 'logs/success.log'\n    })*/\n  ]\n}));\n\napp.use(require('express-promise')());\napp.use(morgan('dev'));\napp.use(bodyParser.json());\n\nrouter(app);\n\n// 错误请求的日志\napp.use(expressWinston.errorLogger({\n  transports: [\n    new winston.transports.Console({\n      json: true,\n      colorize: true\n    }),\n    new winston.transports.File({\n      filename: 'logs/error.log'\n    })\n  ]\n}));\n\napp.listen(3000, function(){\n    console.log('App (dev) is now running on port 3000!');\n});\n```",
      "title": "阿斯顿发斯蒂芬",
      "author": {
        "_id": "58e26c32dd7f765d90f1586c",
        "slug": "admin",
        "name": "admin",
        "avatar": ""
      },
      "cover": null,
      "enabled": true,
      "update_at": "2017-04-10T12:45:53.499Z",
      "create_at": "2017-04-10T12:45:53.499Z",
      "tag": [],
      "vistits": 17,
      "content": "<pre><code class=\"language-js\"><span class=\"hljs-meta\">\"use strict\"</span>;\n<span class=\"hljs-keyword\">const</span> express = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'express'</span>);\n<span class=\"hljs-keyword\">const</span> app = express();\n<span class=\"hljs-keyword\">const</span> bodyParser = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'body-parser'</span>);\n<span class=\"hljs-keyword\">const</span> morgan = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'morgan'</span>);\n<span class=\"hljs-keyword\">const</span> router = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">\"./public/router\"</span>);\n<span class=\"hljs-keyword\">const</span> session = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'express-session'</span>);\n<span class=\"hljs-keyword\">const</span> MongoStore = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'connect-mongo'</span>)(session);\n<span class=\"hljs-keyword\">const</span> config = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">\"./settings\"</span>);\n<span class=\"hljs-keyword\">var</span> path = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'path'</span>)\n\n<span class=\"hljs-comment\">// 日志</span>\n<span class=\"hljs-keyword\">const</span> winston = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'winston'</span>);\n<span class=\"hljs-keyword\">const</span> expressWinston = <span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'express-winston'</span>);\n\napp.use(session({\n    <span class=\"hljs-attr\">secret</span>: <span class=\"hljs-string\">'wanan'</span>,\n    <span class=\"hljs-attr\">name</span>: <span class=\"hljs-string\">'wanan'</span>,   <span class=\"hljs-comment\">//这里的name值得是cookie的name，默认cookie的name是：connect.sid</span>\n    resave: <span class=\"hljs-literal\">false</span>,\n    <span class=\"hljs-attr\">saveUninitialized</span>: <span class=\"hljs-literal\">true</span>,\n    <span class=\"hljs-attr\">cookie</span>: {<span class=\"hljs-attr\">maxAge</span>: <span class=\"hljs-number\">1000</span> * <span class=\"hljs-number\">60</span> * <span class=\"hljs-number\">60</span> * <span class=\"hljs-number\">24</span> * <span class=\"hljs-number\">30</span>},<span class=\"hljs-comment\">//30 days</span>\n    store: <span class=\"hljs-keyword\">new</span> MongoStore({\n        <span class=\"hljs-attr\">url</span>: <span class=\"hljs-string\">\"mongodb://\"</span>+config.host+<span class=\"hljs-string\">\":\"</span>+config.port+<span class=\"hljs-string\">\"/\"</span>+config.db,\n    })\n}));\n\n\n<span class=\"hljs-comment\">// 日志</span>\n<span class=\"hljs-comment\">/*app.all(\"*\", function (req, res, next) {\n    res.header('Access-Control-Allow-Origin', '*');\n    res.header(\"Access-Control-Allow-Headers\", \"Content-Type,Content-Length, Authorization, Accept,X-Requested-With\");\n    res.header(\"Access-Control-Allow-Methods\",\"PUT,POST,GET,DELETE,OPTIONS\");\n    if (req.method == 'OPTIONS') {\n        res.send(200);\n    } else {\n        next();\n    }\n});*/</span>\n\napp.use(expressWinston.logger({\n  <span class=\"hljs-attr\">transports</span>: [\n    <span class=\"hljs-keyword\">new</span> (winston.transports.Console)({\n      <span class=\"hljs-attr\">json</span>: <span class=\"hljs-literal\">true</span>,\n      <span class=\"hljs-attr\">colorize</span>: <span class=\"hljs-literal\">true</span>\n    }),\n    <span class=\"hljs-comment\">/*new winston.transports.File({\n      filename: 'logs/success.log'\n    })*/</span>\n  ]\n}));\n\napp.use(<span class=\"hljs-built_in\">require</span>(<span class=\"hljs-string\">'express-promise'</span>)());\napp.use(morgan(<span class=\"hljs-string\">'dev'</span>));\napp.use(bodyParser.json());\n\nrouter(app);\n\n<span class=\"hljs-comment\">// 错误请求的日志</span>\napp.use(expressWinston.errorLogger({\n  <span class=\"hljs-attr\">transports</span>: [\n    <span class=\"hljs-keyword\">new</span> winston.transports.Console({\n      <span class=\"hljs-attr\">json</span>: <span class=\"hljs-literal\">true</span>,\n      <span class=\"hljs-attr\">colorize</span>: <span class=\"hljs-literal\">true</span>\n    }),\n    <span class=\"hljs-keyword\">new</span> winston.transports.File({\n      <span class=\"hljs-attr\">filename</span>: <span class=\"hljs-string\">'logs/error.log'</span>\n    })\n  ]\n}));\n\napp.listen(<span class=\"hljs-number\">3000</span>, <span class=\"hljs-function\"><span class=\"hljs-keyword\">function</span>(<span class=\"hljs-params\"></span>)</span>{\n    <span class=\"hljs-built_in\">console</span>.log(<span class=\"hljs-string\">'App (dev) is now running on port 3000!'</span>);\n});\n</code></pre>\n"
    },
    {
      "_id": "58ea3afb7adb8f03f4910ac4",
      "slug": "asdfasdf",
      "md": "asdfasdf",
      "title": "asdfasdf",
      "author": {
        "_id": "58e26c32dd7f765d90f1586c",
        "slug": "admin",
        "name": "admin",
        "avatar": ""
      },
      "cover": "http://yu7er.qiniudn.com/201605240103171057398161.jpg%21photo.middle.jpg",
      "enabled": true,
      "update_at": "2017-04-09T13:45:31.639Z",
      "create_at": "2017-04-09T13:45:31.639Z",
      "tag": [],
      "vistits": 24,
      "content": "<p>asdfasdf</p>\n"
    },
    {
      "_id": "58e627c95a31332ba4c47bd5",
      "slug": "guan-yu-mongodb-chuan-yi-fu-an-zhuang-de-ji-lu-。",
      "md": "## 用户权限\n1. MongoDB是没有默认管理员账号，所以要先添加管理员账号，再开启权限认证。\n2. 切换到admin数据库，添加的账号才是管理员账号。\n3. 用户只能在用户所在数据库登录，包括管理员账号。\n4. 管理员可以管理所有数据库，但是不能直接管理其他数据库，要先在admin数据库认证后才可以。\n### 第一步：先进入mongo创建用户和数据库\n\n```\n$ mongo\n\n> use fishy  // 创建fishy数据库\n\n> use admin   // 进入admin添加用户\n// 创建管理员（）\n> db.createUser({\n    user: \"admin\", \n    pwd: \"admin\",\n    roles: [\n        {\n            role: \"userAdminAnyDatabase\",\n            db: \"admin\"\n        }\n    ]\n})\n\n> db.auth(\"admin\", \"admin\")   // 测试是否能登录\n1    // 显示1就是登陆成功，显示0就登陆失败\n> use fishy   // 进入fishy\n\n> db.createUser({user: \"fishy\", pwd: \"fishy\", roles:[{role: \"readWrite\", db: \"fishy\"}]})   // 添加普通用户\n\n// 就此用户就创建完了\n```\n\n### 第二步，重启mongodb，启动mongodb加上参数`--auth`即刻\n\n`mongod --dbpath \"E:\\mongodb\\data\" --logpath \"E:\\mongodb\\logs\\mongodb.log\"  --logappend --remove`\n\n` mongod --dbpath \"E:\\mongodb\\data\" --logpath \"E:\\mongodb\\logs\\mongodb.log\"  --logappend --auth --install`\n\n> 大功告成\n\n#### 附\n\n##### MongoDB数据库角色\n1.内建的角色\n2.数据库用户角色：read、readWrite;\n3.数据库管理角色：dbAdmin、dbOwner、userAdmin；\n4.集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；\n5.备份恢复角色：backup、restore；\n6.所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase\n7.超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）\n8.内部角色：__system\n\n\n> [文档](https://docs.mongodb.com/manual/reference/built-in-roles/#built-in-roles)\n\n> [文档](https://docs.mongodb.com/manual/reference/configuration-options/)",
      "title": "关于mongodb穿衣服安装的记录。",
      "author": {
        "_id": "58e26c32dd7f765d90f1586c",
        "slug": "admin",
        "name": "admin",
        "avatar": ""
      },
      "cover": "http://yu7er.qiniudn.com/201605240103171057398161.jpg%21photo.middle.jpg",
      "enabled": true,
      "update_at": "2017-04-06T11:34:33.214Z",
      "create_at": "2017-04-06T11:34:33.214Z",
      "tag": [
        {
          "_id": "58e627c95a31332ba4c47bd6",
          "name": "前端",
          "slug": "前端"
        }
      ],
      "vistits": 40,
      "content": "<h2>用户权限</h2>\n<ol>\n<li>MongoDB是没有默认管理员账号，所以要先添加管理员账号，再开启权限认证。</li>\n<li>切换到admin数据库，添加的账号才是管理员账号。</li>\n<li>用户只能在用户所在数据库登录，包括管理员账号。</li>\n<li>管理员可以管理所有数据库，但是不能直接管理其他数据库，要先在admin数据库认证后才可以。</li>\n</ol>\n<h3>第一步：先进入mongo创建用户和数据库</h3>\n<pre><code>$ mongo\n\n&gt; <span class=\"hljs-keyword\">use</span> fishy  <span class=\"hljs-comment\">// 创建fishy数据库</span>\n\n&gt; <span class=\"hljs-keyword\">use</span> admin   <span class=\"hljs-comment\">// 进入admin添加用户</span>\n<span class=\"hljs-comment\">// 创建管理员（）</span>\n&gt; <span class=\"hljs-keyword\">db</span>.createUser({\n    user: <span class=\"hljs-string\">\"admin\"</span>, \n    <span class=\"hljs-keyword\">pwd</span>: <span class=\"hljs-string\">\"admin\"</span>,\n    roles: [\n        {\n            role: <span class=\"hljs-string\">\"userAdminAnyDatabase\"</span>,\n            <span class=\"hljs-keyword\">db</span>: <span class=\"hljs-string\">\"admin\"</span>\n        }\n    ]\n})\n\n&gt; <span class=\"hljs-keyword\">db</span>.auth(<span class=\"hljs-string\">\"admin\"</span>, <span class=\"hljs-string\">\"admin\"</span>)   <span class=\"hljs-comment\">// 测试是否能登录</span>\n1    <span class=\"hljs-comment\">// 显示1就是登陆成功，显示0就登陆失败</span>\n&gt; <span class=\"hljs-keyword\">use</span> fishy   <span class=\"hljs-comment\">// 进入fishy</span>\n\n&gt; <span class=\"hljs-keyword\">db</span>.createUser({user: <span class=\"hljs-string\">\"fishy\"</span>, <span class=\"hljs-keyword\">pwd</span>: <span class=\"hljs-string\">\"fishy\"</span>, roles:[{role: <span class=\"hljs-string\">\"readWrite\"</span>, <span class=\"hljs-keyword\">db</span>: <span class=\"hljs-string\">\"fishy\"</span>}]})   <span class=\"hljs-comment\">// 添加普通用户</span>\n\n<span class=\"hljs-comment\">// 就此用户就创建完了</span>\n</code></pre>\n<h3>第二步，重启mongodb，启动mongodb加上参数<code>--auth</code>即刻</h3>\n<p><code>mongod --dbpath &quot;E:\\mongodb\\data&quot; --logpath &quot;E:\\mongodb\\logs\\mongodb.log&quot; --logappend --remove</code></p>\n<p><code>mongod --dbpath &quot;E:\\mongodb\\data&quot; --logpath &quot;E:\\mongodb\\logs\\mongodb.log&quot; --logappend --auth --install</code></p>\n<blockquote>\n<p>大功告成</p>\n</blockquote>\n<h4>附</h4>\n<h5>MongoDB数据库角色</h5>\n<p>1.内建的角色\n2.数据库用户角色：read、readWrite;\n3.数据库管理角色：dbAdmin、dbOwner、userAdmin；\n4.集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；\n5.备份恢复角色：backup、restore；\n6.所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase\n7.超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）\n8.内部角色：__system</p>\n<blockquote>\n<p><a href=\"https://docs.mongodb.com/manual/reference/built-in-roles/#built-in-roles\">文档</a></p>\n</blockquote>\n<blockquote>\n<p><a href=\"https://docs.mongodb.com/manual/reference/configuration-options/\">文档</a></p>\n</blockquote>\n"
    }
  ],
  "meta": {
    "pagination": {
      "page": 1,
      "limit": 10,
      "total": null
    },
    "article": {
      "total": 3
    }
  }
}
```

***

### POST /api/article/

> 添加文章

#### Request Body

```json
{
    "data":{
        "tag":["tags"],
        "md":"article content",
        "enabled":true,
        "title":"article title",
        "cover":""
    }
}
```
#### Responent

```json
{
    "message": "添加成功",
    "data": {
        "_id": "58edcb5a4e2c8e13bcb0b7c5",
        "slug": "article title",
        "md": "article content",
        "title": "article title",
        "author": "58e26c32dd7f765d90f1586c",
        "__v": 0,
        "class": "article",
        "cover": null,
        "enabled": true,
        "update_at": "2017-04-12T06:38:18.009Z",
        "create_at": "2017-04-12T06:38:18.009Z",
        "tag": [
            {
                "_id": "58edcb5a4e2c8e13bcb0b7c6",
                "name": "tags"
            }
        ],
        "vistits": 0
    }
}
```
***