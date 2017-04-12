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
            "slug": "article-content",
            "md": "article content",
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
            "content": "<p>article content</p>\n"
        },
        {
            "_id": "58ea3afb7adb8f03f4910ac4",
            "slug": "asdfasdf",
            "md": "test",
            "title": "test",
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
            "content": "<p>test</p>\n"
        }
    ],
    "meta": {
        "pagination": {
            "page": 1,
            "limit": 10,
            "total": null
        },
        "article": {
            "total": 2
        }
    }
}
```

***
### GET /api/article/:id

> 获取id文章

#### Query Params

key|description
----|------
null| null

#### Responent
```json
{
    "article": {
        "_id": "58edcb5a4e2c8e13bcb0b7c5",
        "slug": "article title",
        "md": "article content",
        "title": "article title",
        "author": {
            "_id": "58e26c32dd7f765d90f1586c",
            "slug": "admin",
            "name": "admin"
        },
        "cover": null,
        "enabled": true,
        "update_at": "2017-04-12T06:38:18.009Z",
        "create_at": "2017-04-12T06:38:18.009Z",
        "tag": [
            {
                "_id": "58edcb5a4e2c8e13bcb0b7c6",
                "name": "tags",
                "slug": "tags"
            }
        ],
        "vistits": 0,
        "content": "<p>article content</p>\n"
    },
    "meta": {
        "next": null,
        "prev": {
            "_id": "58ea3afb7adb8f03f4910ac4",
            "slug": "asdfasdf",
            "md": "test",
            "title": "test",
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
            "content": "<p>test</p>\n"
        }
    }
}
```
***
### GET /api/article/slug/:slug

> 获取slug文章

#### Query Params

key|description
----|------
null| null

#### Responent
```json
{
    "article": {
        "_id": "58edcb5a4e2c8e13bcb0b7c5",
        "slug": "article title",
        "md": "article content",
        "title": "article title",
        "author": {
            "_id": "58e26c32dd7f765d90f1586c",
            "slug": "admin",
            "name": "admin"
        },
        "cover": null,
        "enabled": true,
        "update_at": "2017-04-12T06:38:18.009Z",
        "create_at": "2017-04-12T06:38:18.009Z",
        "tag": [
            {
                "_id": "58edcb5a4e2c8e13bcb0b7c6",
                "name": "tags",
                "slug": "tags"
            }
        ],
        "vistits": 0,
        "content": "<p>article content</p>\n"
    },
    "meta": {
        "next": null,
        "prev": {
            "_id": "58ea3afb7adb8f03f4910ac4",
            "slug": "asdfasdf",
            "md": "test",
            "title": "test",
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
            "content": "<p>test</p>\n"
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

### PUT /api/article/:id

> 更新文章

#### Request Body

```json
{
    "id": "58edcb5a4e2c8e13bcb0b7c5",
    "data": {
        "enabled": true,
        "slug": "article title",
        "vistits": 2,
        "md": "article content",
        "cover": "",
        "title": "article title",
        "tag": [
            "tags"
        ]
    }
}
```
#### Responent

```json
{
    "message": "更改成功",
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
        "vistits": 3
    }
}
```
***

### DELETE /api/article/:id

> 更新文章

#### Request Body

```json
{
    "id": "58edcb5a4e2c8e13bcb0b7c5"
}
```
#### Responent

```json
{
    "message": "删除成功"
}
```