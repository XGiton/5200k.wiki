### Error Code
* `1001`: Get session key from wx failed

---
### Api Link
* [API-1 登录](#api-1-%E7%99%BB%E5%BD%95)
* [API-2 获取当前用户个人信息](#api-2-%E8%8E%B7%E5%8F%96%E5%BD%93%E5%89%8D%E7%94%A8%E6%88%B7%E4%B8%AA%E4%BA%BA%E4%BF%A1%E6%81%AF)

---

## API-1 登录

    POST '/api/user/login'

Params:
* `code` (str) - 微信登录code
* `nick_name` (str) - 从微信获取
* `avatar_url` (str) - 从微信获取
* `gender` (int) - 从微信获取
    * `0` - 未知
    * `1` - 男
    * `2` - 女
* `union_id` (str) - 从微信获取

Returns:
* `nick_name` (str) - 昵称
* `avatar_url` (str) - 头像
* `description` (str) - 介绍

* `sessionId` (str)

Errors: `1001`

---


## API-2 获取当前用户个人信息

    GET '/api/user/profile'

Params:
* `session_id` (str)

Returns:
* `nick_name` (str) - 昵称
* `avatar_url` (str) - 头像
* `description` (str) - 描述
* `gender` (int) - 性别
    * `0` - 未知
    * `1` - 男
    * `2` - 女

Errors:

---

