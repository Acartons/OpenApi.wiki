# 访问授权
每个公司将为OpenApi发放`AppId`与`AppSecret`，其中:

`AppId`: 表示该公司的身份标识

`AppSecret`: 表示该公司认证的密钥

访问Api前必须通过指定接口获取认证token，得到token后，将其放入每个请求的头信息`Authorization`中，

示例：`Authorization: Bearer {token}`。

token将在2小时后过期，过期前需要重新获取。（内网部署时，可以配置为永不过期）

# 接口说明

每个Api接口采用application/json的方式接收和返回内容，如调用成功，将返回状态码200及相应内容；如调用失败，将返回如下内容：
 
- 授权失败： 401 Unauthorized
- 发生错误： 400 BadRequest  ```{"errorCode": 0, "message": "参数不正确"}```

关于`时间类型`，json中返回的时间类型都表达为ISO8601标准，接收参数实例也表达为ISO8601标准，但实际上普通的时间表达方式都可以正确识别，如`yyyy-MM-dd HH:mm:ss`

# 推送验签说明

数据推送时将提供签名验证，签名的生成算法为SHA256 HMAC，签名密钥可以在系统`车场设置`或者`推送设置api`中变更，签名文本为推送的HttpBody中的原始字符串。签名生成后，将附带在Http头信息`X-Park-Signature`中，例如 "X-Park-Signature:3364ad93c083dc76d7976b875912442615cc6f7e3ce727b2316173800ca32b3a"。 **假如签名密钥为空，则不提供签名头信息。**

# 接口定义

## 获取access_token

**Url**: Post /v1/token 

**Body**: 
```json
{
   "appId": "xxxx",
   "appSecret": "xxxx" 
}
```

**返回内容**： 200 Ok

```json
{
   "accessToken": "xxxx",
   "expiryMiniutes": "120"
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| accessToken | 访问token | string |
| expiryMiniutes | 过期时间（分钟，永不过期则为0）| int |