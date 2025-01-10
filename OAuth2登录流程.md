# 第三方服务登录流程(OAuth2)
## 角色说明
- 用户端: 用户授权时使用的客户端
- 应用服务器: 第三方应用服务器
- 授权服务器: 提供OAuth2授权服务的服务器
- 资源服务器: 提供资源服务的服务器

## 第一步: 获取Authorization Code
### 接口信息
请求方向: `用户端 -> 授权服务器` \
请求方法: `GET` \
请求地址: `https://open.newbeebox.com/oauth2/authorize`\
参数类型: `QueryString`\
查询参数:
- `response_type` 固定值 `code`
- `app_id` 应用ID
- `redirect_uri` 回调地址
- `state` 状态值
- `redirect_delay` 跳转延时(单位: 毫秒) 



示例:
```text
https://open.newbeebox.com/oauth2/authorize?response_type=code&app_id=nb00001&redirect_uri=https%3A%2F%2Fwww.wclbox.com%2Foauth2%2Fcallback&state=newbeebox&redirect_delay=5000
```

提示:
> 调用该接口时需保证新手盒子客户端开启并处于登录状态

### 参数说明

| 参数名   | 是否必须   | 描述         | 
|----------|--------|--------------|
| response_type  | 是 | 授权类型，此值固定为`code`。 |
| app_id  | 是 | 申请新手盒子应用时分配的APPID | 
| redirect_uri  | 是 | 成功授权后的回调地址，必须是注册应用时填写的主域名下的地址，注意需要将url进行URLEncode。 |
 | state  | 是 | client端的状态值。用于第三方应用防止CSRF攻击，成功授权后回调时会原样带回。请务必严格按照流程检查用户与state参数状态的绑定。 | 
 | redirect_delay  | 否 | 调试用参数,影响用户授权成功后的跳转延迟,单位毫秒。 最大值 300000(5分钟) |


返回说明：
1. 如果用户成功登录并授权，则会跳转到指定的回调地址，并在redirect_uri地址后带上Authorization Code和原始的state值。如：
```text
https://www.wclbox.com/oauth2/callback?code=48c73751305a10275b1d5f8dcb2536f2&state=newbeebox
```
## 第二步: 通过Authorization Code获取Access Token

### 接口信息
请求方向: `应用服务器 -> 授权服务器` \
请求方法: `POST` \
请求地址: `https://open.newbeebox.com/api/authorize/token`\
参数类型: `JSON`\
查询参数:
- `grant_type`: 授权类型，在本步骤中，此值为`authorization_code`。
- `app_id`: 申请新手盒子应用时分配的APPID
- `app_secret`: 申请新手盒子应用时分配的APP秘钥
- `code`: 上一步获取的Authorization Code

### 参数说明

| 参数名   | 是否必须   | 描述         | 
|----------|--------|--------------|
| grant_type  | 是 | 授权类型，在本步骤中，此值为`authorization_code`。 |
| app_id  | 是 | 申请新手盒子应用时分配的APPID | 
| app_secret  | 是 | 申请新手盒子应用时分配的APP秘钥 |
 | code  | 是 | 上一步返回的authorization code。如果用户成功登录并授权，则会跳转到指定的回调地址，并在URL中带上。 位于回调URL中的查询参数为`code`| 

### 返回结果
| 参数名   | 类型   | 描述         | 
|----------|--------|--------------|
| code  | number | 请求状态码 `1` 是正常返回 |
| data  | object | 返回的数据 | 
| data.openid  | string | 获取授权用户信息时使用的新手盒子用户ID(平台唯一) | 
| data.access_token  | string | 获取此次授权用户信息时需要使用的Access Token |
| data.expire_in  | number | Access Token的有效期，单位是秒。默认是180天 | 
| time  | number | 请求耗时 | 

### 返回示例
```json
{
    "code": 1,
    "data": {
        "openid": "nb67c9228a8344d5eeb0",
        "access_token": "Z5ccsoss2KSRZ7j78N29vfo2kPOyB2Ok8cKpy8Jt0nSWRAHSlG7QYrE8mjSFCnU",
        "expire_in": 15552000
    },
    "time": 31
}
```

## 第三步: 通过Access Token获取用户基础信息

### 接口信息
请求方向: `应用服务器 -> 资源服务器` \
请求方法: `POST` \
请求地址: `https://open.newbeebox.com/api/user/get_user_info`\
参数类型: `JSON`\
查询参数:
- `openid`: 上一步中获取到的新手盒子用户ID
- `app_id`: 申请新手盒子应用时分配的APPID
- `access_token`: 上一步获取到的令牌

### 参数说明

| 参数名   | 是否必须   | 描述         | 
|----------|--------|--------------|
| openid  | 是 | 上一步中获取到的新手盒子用户ID |
| app_id  | 是 | 申请新手盒子应用时分配的APPID | 
| access_token  | 是 | 上一步中获取到的令牌 |

### 返回结果
| 参数名   | 类型   | 描述         | 
|----------|--------|--------------|
| code  | number | 请求状态码 `1` 是正常返回 |
| message  | string | 返回信息 | 
| data  | object | 返回的数据 | 
| data.openid  | string | 新手盒子用户ID(平台唯一) | 
| data.reg_time  | string | 用户注册时间 |
| data.nickname  | string | 用户昵称 | 
| data.avatar  | string | 用户头像 | 
| time  | number | 请求耗时 | 

### 返回示例
```json
{
    "code": 1,
    "message": "SUCCESS",
    "data": {
        "avatar": "https://cdn2.newbeebox.com/user_avatar/7/caf8581d0bb085d9f9bf194ce6c0e693png?x-oss-process=image/resize,m_fill,h_100,w_100/format,webp",
        "reg_time": "2023-11-13 15:43:38",
        "openid": "nb67c9228a8344d5eeb0",
        "nickname": "Kyuu"
    },
    "time": 37
}
```

## 响应状态码
参数名称: `code`
|  值  | 说明 |
|----------|--------|
|  1  | 请求处理成功 |
| -1 | 请求处理失败 |
| -4 | 参数错误 |
|  -7 | 签名校验失败 |
|  -100000 | 应用信息不存在 |
|  -100001 | 应用ID校验错误 |
|  -100002 | 应用秘钥校验错误 |
|  -100003 | 令牌信息错误 |
|  -100004 | 授权码信息错误 |
|  -100005 | 令牌没有访问权限 |