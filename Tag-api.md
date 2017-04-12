### GET /api/tag/

> 获取所有tag

#### Query Params

key|description
----|------
limit | 一页显示的文章数
page | 文章页数

#### Responent

```json
{
    "tag": [
        {
            "_id": "58e627c95a31332ba4c47bd6",
            "name": "前端",
            "cover": null,
            "article": [
                {
                    "_id": "58e627c95a31332ba4c47bd5",
                    "slug": "guan-yu-mongodb-chuan-yi-fu-an-zhuang-de-ji-lu-。",
                    "md": "## 用户权限\n1. MongoDB是没有默认管理员账号，所以要先添加管理员账号，再开启权限认证。\n2. 切换到admin数据库，添加的账号才是管理员账号。\n3. 用户只能在用户所在数据库登录，包括管理员账号。\n4. 管理员可以管理所有数据库，但是不能直接管理其他数据库，要先在admin数据库认证后才可以。\n### 第一步：先进入mongo创建用户和数据库\n\n```\n$ mongo\n\n> use fishy  // 创建fishy数据库\n\n> use admin   // 进入admin添加用户\n// 创建管理员（）\n> db.createUser({\n    user: \"admin\", \n    pwd: \"admin\",\n    roles: [\n        {\n            role: \"userAdminAnyDatabase\",\n            db: \"admin\"\n        }\n    ]\n})\n\n> db.auth(\"admin\", \"admin\")   // 测试是否能登录\n1    // 显示1就是登陆成功，显示0就登陆失败\n> use fishy   // 进入fishy\n\n> db.createUser({user: \"fishy\", pwd: \"fishy\", roles:[{role: \"readWrite\", db: \"fishy\"}]})   // 添加普通用户\n\n// 就此用户就创建完了\n```\n\n### 第二步，重启mongodb，启动mongodb加上参数`--auth`即刻\n\n`mongod --dbpath \"E:\\mongodb\\data\" --logpath \"E:\\mongodb\\logs\\mongodb.log\"  --logappend --remove`\n\n` mongod --dbpath \"E:\\mongodb\\data\" --logpath \"E:\\mongodb\\logs\\mongodb.log\"  --logappend --auth --install`\n\n> 大功告成\n\n#### 附\n\n##### MongoDB数据库角色\n1.内建的角色\n2.数据库用户角色：read、readWrite;\n3.数据库管理角色：dbAdmin、dbOwner、userAdmin；\n4.集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；\n5.备份恢复角色：backup、restore；\n6.所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase\n7.超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）\n8.内部角色：__system\n\n\n> [文档](https://docs.mongodb.com/manual/reference/built-in-roles/#built-in-roles)\n\n> [文档](https://docs.mongodb.com/manual/reference/configuration-options/)",
                    "title": "关于mongodb穿衣服安装的记录。",
                    "author": "58e26c32dd7f765d90f1586c",
                    "class": "article",
                    "cover": "http://yu7er.qiniudn.com/201605240103171057398161.jpg%21photo.middle.jpg",
                    "enabled": true,
                    "update_at": "2017-04-06T11:34:33.214Z",
                    "create_at": "2017-04-06T11:34:33.214Z",
                    "tag": [
                        "58e627c95a31332ba4c47bd6"
                    ],
                    "vistits": 40,
                    "__v": 0,
                    "content": "<h2>用户权限</h2>\n<ol>\n<li>MongoDB是没有默认管理员账号，所以要先添加管理员账号，再开启权限认证。</li>\n<li>切换到admin数据库，添加的账号才是管理员账号。</li>\n<li>用户只能在用户所在数据库登录，包括管理员账号。</li>\n<li>管理员可以管理所有数据库，但是不能直接管理其他数据库，要先在admin数据库认证后才可以。</li>\n</ol>\n<h3>第一步：先进入mongo创建用户和数据库</h3>\n<pre><code>$ mongo\n\n&gt; <span class=\"hljs-keyword\">use</span> fishy  <span class=\"hljs-comment\">// 创建fishy数据库</span>\n\n&gt; <span class=\"hljs-keyword\">use</span> admin   <span class=\"hljs-comment\">// 进入admin添加用户</span>\n<span class=\"hljs-comment\">// 创建管理员（）</span>\n&gt; <span class=\"hljs-keyword\">db</span>.createUser({\n    user: <span class=\"hljs-string\">\"admin\"</span>, \n    <span class=\"hljs-keyword\">pwd</span>: <span class=\"hljs-string\">\"admin\"</span>,\n    roles: [\n        {\n            role: <span class=\"hljs-string\">\"userAdminAnyDatabase\"</span>,\n            <span class=\"hljs-keyword\">db</span>: <span class=\"hljs-string\">\"admin\"</span>\n        }\n    ]\n})\n\n&gt; <span class=\"hljs-keyword\">db</span>.auth(<span class=\"hljs-string\">\"admin\"</span>, <span class=\"hljs-string\">\"admin\"</span>)   <span class=\"hljs-comment\">// 测试是否能登录</span>\n1    <span class=\"hljs-comment\">// 显示1就是登陆成功，显示0就登陆失败</span>\n&gt; <span class=\"hljs-keyword\">use</span> fishy   <span class=\"hljs-comment\">// 进入fishy</span>\n\n&gt; <span class=\"hljs-keyword\">db</span>.createUser({user: <span class=\"hljs-string\">\"fishy\"</span>, <span class=\"hljs-keyword\">pwd</span>: <span class=\"hljs-string\">\"fishy\"</span>, roles:[{role: <span class=\"hljs-string\">\"readWrite\"</span>, <span class=\"hljs-keyword\">db</span>: <span class=\"hljs-string\">\"fishy\"</span>}]})   <span class=\"hljs-comment\">// 添加普通用户</span>\n\n<span class=\"hljs-comment\">// 就此用户就创建完了</span>\n</code></pre>\n<h3>第二步，重启mongodb，启动mongodb加上参数<code>--auth</code>即刻</h3>\n<p><code>mongod --dbpath &quot;E:\\mongodb\\data&quot; --logpath &quot;E:\\mongodb\\logs\\mongodb.log&quot; --logappend --remove</code></p>\n<p><code>mongod --dbpath &quot;E:\\mongodb\\data&quot; --logpath &quot;E:\\mongodb\\logs\\mongodb.log&quot; --logappend --auth --install</code></p>\n<blockquote>\n<p>大功告成</p>\n</blockquote>\n<h4>附</h4>\n<h5>MongoDB数据库角色</h5>\n<p>1.内建的角色\n2.数据库用户角色：read、readWrite;\n3.数据库管理角色：dbAdmin、dbOwner、userAdmin；\n4.集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；\n5.备份恢复角色：backup、restore；\n6.所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase\n7.超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）\n8.内部角色：__system</p>\n<blockquote>\n<p><a href=\"https://docs.mongodb.com/manual/reference/built-in-roles/#built-in-roles\">文档</a></p>\n</blockquote>\n<blockquote>\n<p><a href=\"https://docs.mongodb.com/manual/reference/configuration-options/\">文档</a></p>\n</blockquote>\n"
                }
            ],
            "description": "",
            "slug": "前端",
            "__v": 0
        },
        {
            "_id": "58e22a7bd15ec454ac594e95",
            "name": "fasdf",
            "cover": "",
            "article": [],
            "description": "asdf",
            "slug": "fasdf",
            "__v": null
        },
        {
            "_id": "58e22a43d15ec454ac594e93",
            "name": "adsf",
            "cover": "",
            "article": [],
            "description": "",
            "slug": "adsf",
            "__v": null
        },
        {
            "_id": "58e1dc86e1bf501bb84e6afe",
            "name": "asdfasd",
            "cover": "adsf",
            "article": [],
            "description": "adfs",
            "slug": "asdfasd",
            "__v": null
        },
        {
            "_id": "58ce680f5626eb1b0095f7c5",
            "name": "etst",
            "cover": "",
            "article": [],
            "description": "",
            "slug": "etst",
            "__v": null
        }
    ],
    "meta": {
        "pagination": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "tag": {
            "total": 5
        }
    }
}
```

***
### GET /api/tag/:id

> 获取单个tag

#### Query Params

key|description
----|------
limit | 一页显示的文章数
page | 文章页数

#### Responent
```json
{
    "tag": {
        "_id": "58e627c95a31332ba4c47bd6",
        "name": "前端",
        "cover": null,
        "article": [
            {
                "_id": "58e627c95a31332ba4c47bd5",
                "slug": "guan-yu-mongodb-chuan-yi-fu-an-zhuang-de-ji-lu-。",
                "md": "## 用户权限\n1. MongoDB是没有默认管理员账号，所以要先添加管理员账号，再开启权限认证。\n2. 切换到admin数据库，添加的账号才是管理员账号。\n3. 用户只能在用户所在数据库登录，包括管理员账号。\n4. 管理员可以管理所有数据库，但是不能直接管理其他数据库，要先在admin数据库认证后才可以。\n### 第一步：先进入mongo创建用户和数据库\n\n```\n$ mongo\n\n> use fishy  // 创建fishy数据库\n\n> use admin   // 进入admin添加用户\n// 创建管理员（）\n> db.createUser({\n    user: \"admin\", \n    pwd: \"admin\",\n    roles: [\n        {\n            role: \"userAdminAnyDatabase\",\n            db: \"admin\"\n        }\n    ]\n})\n\n> db.auth(\"admin\", \"admin\")   // 测试是否能登录\n1    // 显示1就是登陆成功，显示0就登陆失败\n> use fishy   // 进入fishy\n\n> db.createUser({user: \"fishy\", pwd: \"fishy\", roles:[{role: \"readWrite\", db: \"fishy\"}]})   // 添加普通用户\n\n// 就此用户就创建完了\n```\n\n### 第二步，重启mongodb，启动mongodb加上参数`--auth`即刻\n\n`mongod --dbpath \"E:\\mongodb\\data\" --logpath \"E:\\mongodb\\logs\\mongodb.log\"  --logappend --remove`\n\n` mongod --dbpath \"E:\\mongodb\\data\" --logpath \"E:\\mongodb\\logs\\mongodb.log\"  --logappend --auth --install`\n\n> 大功告成\n\n#### 附\n\n##### MongoDB数据库角色\n1.内建的角色\n2.数据库用户角色：read、readWrite;\n3.数据库管理角色：dbAdmin、dbOwner、userAdmin；\n4.集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；\n5.备份恢复角色：backup、restore；\n6.所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase\n7.超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）\n8.内部角色：__system\n\n\n> [文档](https://docs.mongodb.com/manual/reference/built-in-roles/#built-in-roles)\n\n> [文档](https://docs.mongodb.com/manual/reference/configuration-options/)",
                "title": "关于mongodb穿衣服安装的记录。",
                "author": {
                    "_id": "58e26c32dd7f765d90f1586c",
                    "slug": "admin",
                    "name": "admin",
                    "email": "yu.gintoki@gmail.com",
                    "last": "2017-04-09T13:45:19.625Z",
                    "attempts": 0,
                    "location": null,
                    "website": null,
                    "updated_at": "1491233842593",
                    "created_at": "2017-04-03T15:37:22.593Z",
                    "cover": "",
                    "avatar": "",
                    "description": "这个人很懒，啥也没留下。。。",
                    "__v": 0
                },
                "class": "article",
                "cover": "http://yu7er.qiniudn.com/201605240103171057398161.jpg%21photo.middle.jpg",
                "enabled": true,
                "update_at": "2017-04-06T11:34:33.214Z",
                "create_at": "2017-04-06T11:34:33.214Z",
                "tag": [
                    {
                        "_id": "58e627c95a31332ba4c47bd6",
                        "name": "前端",
                        "cover": null,
                        "article": [
                            "58e627c95a31332ba4c47bd5"
                        ],
                        "description": "",
                        "slug": "前端",
                        "__v": 0
                    }
                ],
                "vistits": 40,
                "__v": 0,
                "content": "<h2>用户权限</h2>\n<ol>\n<li>MongoDB是没有默认管理员账号，所以要先添加管理员账号，再开启权限认证。</li>\n<li>切换到admin数据库，添加的账号才是管理员账号。</li>\n<li>用户只能在用户所在数据库登录，包括管理员账号。</li>\n<li>管理员可以管理所有数据库，但是不能直接管理其他数据库，要先在admin数据库认证后才可以。</li>\n</ol>\n<h3>第一步：先进入mongo创建用户和数据库</h3>\n<pre><code>$ mongo\n\n&gt; <span class=\"hljs-keyword\">use</span> fishy  <span class=\"hljs-comment\">// 创建fishy数据库</span>\n\n&gt; <span class=\"hljs-keyword\">use</span> admin   <span class=\"hljs-comment\">// 进入admin添加用户</span>\n<span class=\"hljs-comment\">// 创建管理员（）</span>\n&gt; <span class=\"hljs-keyword\">db</span>.createUser({\n    user: <span class=\"hljs-string\">\"admin\"</span>, \n    <span class=\"hljs-keyword\">pwd</span>: <span class=\"hljs-string\">\"admin\"</span>,\n    roles: [\n        {\n            role: <span class=\"hljs-string\">\"userAdminAnyDatabase\"</span>,\n            <span class=\"hljs-keyword\">db</span>: <span class=\"hljs-string\">\"admin\"</span>\n        }\n    ]\n})\n\n&gt; <span class=\"hljs-keyword\">db</span>.auth(<span class=\"hljs-string\">\"admin\"</span>, <span class=\"hljs-string\">\"admin\"</span>)   <span class=\"hljs-comment\">// 测试是否能登录</span>\n1    <span class=\"hljs-comment\">// 显示1就是登陆成功，显示0就登陆失败</span>\n&gt; <span class=\"hljs-keyword\">use</span> fishy   <span class=\"hljs-comment\">// 进入fishy</span>\n\n&gt; <span class=\"hljs-keyword\">db</span>.createUser({user: <span class=\"hljs-string\">\"fishy\"</span>, <span class=\"hljs-keyword\">pwd</span>: <span class=\"hljs-string\">\"fishy\"</span>, roles:[{role: <span class=\"hljs-string\">\"readWrite\"</span>, <span class=\"hljs-keyword\">db</span>: <span class=\"hljs-string\">\"fishy\"</span>}]})   <span class=\"hljs-comment\">// 添加普通用户</span>\n\n<span class=\"hljs-comment\">// 就此用户就创建完了</span>\n</code></pre>\n<h3>第二步，重启mongodb，启动mongodb加上参数<code>--auth</code>即刻</h3>\n<p><code>mongod --dbpath &quot;E:\\mongodb\\data&quot; --logpath &quot;E:\\mongodb\\logs\\mongodb.log&quot; --logappend --remove</code></p>\n<p><code>mongod --dbpath &quot;E:\\mongodb\\data&quot; --logpath &quot;E:\\mongodb\\logs\\mongodb.log&quot; --logappend --auth --install</code></p>\n<blockquote>\n<p>大功告成</p>\n</blockquote>\n<h4>附</h4>\n<h5>MongoDB数据库角色</h5>\n<p>1.内建的角色\n2.数据库用户角色：read、readWrite;\n3.数据库管理角色：dbAdmin、dbOwner、userAdmin；\n4.集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；\n5.备份恢复角色：backup、restore；\n6.所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase\n7.超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）\n8.内部角色：__system</p>\n<blockquote>\n<p><a href=\"https://docs.mongodb.com/manual/reference/built-in-roles/#built-in-roles\">文档</a></p>\n</blockquote>\n<blockquote>\n<p><a href=\"https://docs.mongodb.com/manual/reference/configuration-options/\">文档</a></p>\n</blockquote>\n"
            }
        ],
        "description": "",
        "slug": "前端",
        "__v": 0
    },
    "meta": {
        "pagination": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "article": {
            "total": 1
        }
    }
}
```

***
### GET /api/tag/slug/:slug

> 获取单个tag

#### Query Params

key|description
----|------
limit | 一页显示的文章数
page | 文章页数

#### Responent
```json
{
    "tag": {
        "_id": "58e627c95a31332ba4c47bd6",
        "name": "前端",
        "cover": null,
        "article": [
            {
                "_id": "58e627c95a31332ba4c47bd5",
                "slug": "guan-yu-mongodb-chuan-yi-fu-an-zhuang-de-ji-lu-。",
                "md": "## 用户权限\n1. MongoDB是没有默认管理员账号，所以要先添加管理员账号，再开启权限认证。\n2. 切换到admin数据库，添加的账号才是管理员账号。\n3. 用户只能在用户所在数据库登录，包括管理员账号。\n4. 管理员可以管理所有数据库，但是不能直接管理其他数据库，要先在admin数据库认证后才可以。\n### 第一步：先进入mongo创建用户和数据库\n\n```\n$ mongo\n\n> use fishy  // 创建fishy数据库\n\n> use admin   // 进入admin添加用户\n// 创建管理员（）\n> db.createUser({\n    user: \"admin\", \n    pwd: \"admin\",\n    roles: [\n        {\n            role: \"userAdminAnyDatabase\",\n            db: \"admin\"\n        }\n    ]\n})\n\n> db.auth(\"admin\", \"admin\")   // 测试是否能登录\n1    // 显示1就是登陆成功，显示0就登陆失败\n> use fishy   // 进入fishy\n\n> db.createUser({user: \"fishy\", pwd: \"fishy\", roles:[{role: \"readWrite\", db: \"fishy\"}]})   // 添加普通用户\n\n// 就此用户就创建完了\n```\n\n### 第二步，重启mongodb，启动mongodb加上参数`--auth`即刻\n\n`mongod --dbpath \"E:\\mongodb\\data\" --logpath \"E:\\mongodb\\logs\\mongodb.log\"  --logappend --remove`\n\n` mongod --dbpath \"E:\\mongodb\\data\" --logpath \"E:\\mongodb\\logs\\mongodb.log\"  --logappend --auth --install`\n\n> 大功告成\n\n#### 附\n\n##### MongoDB数据库角色\n1.内建的角色\n2.数据库用户角色：read、readWrite;\n3.数据库管理角色：dbAdmin、dbOwner、userAdmin；\n4.集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；\n5.备份恢复角色：backup、restore；\n6.所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase\n7.超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）\n8.内部角色：__system\n\n\n> [文档](https://docs.mongodb.com/manual/reference/built-in-roles/#built-in-roles)\n\n> [文档](https://docs.mongodb.com/manual/reference/configuration-options/)",
                "title": "关于mongodb穿衣服安装的记录。",
                "author": {
                    "_id": "58e26c32dd7f765d90f1586c",
                    "slug": "admin",
                    "name": "admin",
                    "email": "yu.gintoki@gmail.com",
                    "last": "2017-04-09T13:45:19.625Z",
                    "attempts": 0,
                    "location": null,
                    "website": null,
                    "updated_at": "1491233842593",
                    "created_at": "2017-04-03T15:37:22.593Z",
                    "cover": "",
                    "avatar": "",
                    "description": "这个人很懒，啥也没留下。。。",
                    "__v": 0
                },
                "class": "article",
                "cover": "http://yu7er.qiniudn.com/201605240103171057398161.jpg%21photo.middle.jpg",
                "enabled": true,
                "update_at": "2017-04-06T11:34:33.214Z",
                "create_at": "2017-04-06T11:34:33.214Z",
                "tag": [
                    {
                        "_id": "58e627c95a31332ba4c47bd6",
                        "name": "前端",
                        "cover": null,
                        "article": [
                            "58e627c95a31332ba4c47bd5"
                        ],
                        "description": "",
                        "slug": "前端",
                        "__v": 0
                    }
                ],
                "vistits": 40,
                "__v": 0,
                "content": "<h2>用户权限</h2>\n<ol>\n<li>MongoDB是没有默认管理员账号，所以要先添加管理员账号，再开启权限认证。</li>\n<li>切换到admin数据库，添加的账号才是管理员账号。</li>\n<li>用户只能在用户所在数据库登录，包括管理员账号。</li>\n<li>管理员可以管理所有数据库，但是不能直接管理其他数据库，要先在admin数据库认证后才可以。</li>\n</ol>\n<h3>第一步：先进入mongo创建用户和数据库</h3>\n<pre><code>$ mongo\n\n&gt; <span class=\"hljs-keyword\">use</span> fishy  <span class=\"hljs-comment\">// 创建fishy数据库</span>\n\n&gt; <span class=\"hljs-keyword\">use</span> admin   <span class=\"hljs-comment\">// 进入admin添加用户</span>\n<span class=\"hljs-comment\">// 创建管理员（）</span>\n&gt; <span class=\"hljs-keyword\">db</span>.createUser({\n    user: <span class=\"hljs-string\">\"admin\"</span>, \n    <span class=\"hljs-keyword\">pwd</span>: <span class=\"hljs-string\">\"admin\"</span>,\n    roles: [\n        {\n            role: <span class=\"hljs-string\">\"userAdminAnyDatabase\"</span>,\n            <span class=\"hljs-keyword\">db</span>: <span class=\"hljs-string\">\"admin\"</span>\n        }\n    ]\n})\n\n&gt; <span class=\"hljs-keyword\">db</span>.auth(<span class=\"hljs-string\">\"admin\"</span>, <span class=\"hljs-string\">\"admin\"</span>)   <span class=\"hljs-comment\">// 测试是否能登录</span>\n1    <span class=\"hljs-comment\">// 显示1就是登陆成功，显示0就登陆失败</span>\n&gt; <span class=\"hljs-keyword\">use</span> fishy   <span class=\"hljs-comment\">// 进入fishy</span>\n\n&gt; <span class=\"hljs-keyword\">db</span>.createUser({user: <span class=\"hljs-string\">\"fishy\"</span>, <span class=\"hljs-keyword\">pwd</span>: <span class=\"hljs-string\">\"fishy\"</span>, roles:[{role: <span class=\"hljs-string\">\"readWrite\"</span>, <span class=\"hljs-keyword\">db</span>: <span class=\"hljs-string\">\"fishy\"</span>}]})   <span class=\"hljs-comment\">// 添加普通用户</span>\n\n<span class=\"hljs-comment\">// 就此用户就创建完了</span>\n</code></pre>\n<h3>第二步，重启mongodb，启动mongodb加上参数<code>--auth</code>即刻</h3>\n<p><code>mongod --dbpath &quot;E:\\mongodb\\data&quot; --logpath &quot;E:\\mongodb\\logs\\mongodb.log&quot; --logappend --remove</code></p>\n<p><code>mongod --dbpath &quot;E:\\mongodb\\data&quot; --logpath &quot;E:\\mongodb\\logs\\mongodb.log&quot; --logappend --auth --install</code></p>\n<blockquote>\n<p>大功告成</p>\n</blockquote>\n<h4>附</h4>\n<h5>MongoDB数据库角色</h5>\n<p>1.内建的角色\n2.数据库用户角色：read、readWrite;\n3.数据库管理角色：dbAdmin、dbOwner、userAdmin；\n4.集群管理角色：clusterAdmin、clusterManager、clusterMonitor、hostManager；\n5.备份恢复角色：backup、restore；\n6.所有数据库角色：readAnyDatabase、readWriteAnyDatabase、userAdminAnyDatabase、dbAdminAnyDatabase\n7.超级用户角色：root // 这里还有几个角色间接或直接提供了系统超级用户的访问（dbOwner 、userAdmin、userAdminAnyDatabase）\n8.内部角色：__system</p>\n<blockquote>\n<p><a href=\"https://docs.mongodb.com/manual/reference/built-in-roles/#built-in-roles\">文档</a></p>\n</blockquote>\n<blockquote>\n<p><a href=\"https://docs.mongodb.com/manual/reference/configuration-options/\">文档</a></p>\n</blockquote>\n"
            }
        ],
        "description": "",
        "slug": "前端",
        "__v": 0
    },
    "meta": {
        "pagination": {
            "page": 1,
            "limit": 10,
            "total": 1
        },
        "article": {
            "total": 1
        }
    }
}
```

***

### PUT /api/tag/

> 更新标签

#### Request Body
```json
{
    "id": "58e627c95a31332ba4c47bd6",
    "data": {
        "name": "前端",
        "cover": "",
        "description": "",
        "slug": "前端"
    }
}
```

#### Responent

```json
{
    "message": "修改标签成功",
    "data": {
        "_id": "58e627c95a31332ba4c47bd6",
        "name": "前端",
        "__v": 0,
        "cover": null,
        "article": [
            "58e627c95a31332ba4c47bd5"
        ],
        "description": "",
        "slug": "前端"
    }
}
```