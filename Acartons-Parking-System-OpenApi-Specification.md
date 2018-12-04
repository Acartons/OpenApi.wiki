# 访问授权
每个停车场将为OpenApi发放`AppId`与`AppSecret`，其中:

`AppId`: 表示该停车场的身份标识

`AppSecret`: 表示该停车场认证的密钥

访问Api前必须通过指定接口获取认证token，得到token后，将其放入每个请求的头信息`Authorization`中，

示例：`Authorization: Bearer {token}`。

token将在2小时后过期，过期前需要重新获取。（内网部署时，可以配置为永不过期）

# 接口说明

每个Api接口采用application/json的方式接收和返回内容，如调用成功，将返回状态码200及相应内容；如调用失败，将返回如下内容：
 
- 授权失败： 401 Unauthorized
- 发生错误： 400 BadRequest  ```{"errorCode": 0, "message": "参数不正确"}```

关于`时间类型`，json中返回的时间类型都表达为ISO8601标准，接收参数实例也表达为ISO8601标准，但实际上普通的时间表达方式都可以正确识别，如`yyyy-MM-dd HH:mm:ss`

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

## 车辆出入推送设置

**Url**: Post /v1/pushConfig 

**Body**: 
```json
{
   "enable": true,
   "entryEventPushUrl": "http://domain/carEntry" ,
   "exitEventPushUrl": "http://domain/carExit"
}
```

**返回内容**： 200 Ok

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| enable | 是否启用 | bool |
| entryEventPushUrl | 入场事件推送地址 | string |
| exitEventPushUrl | 出场事件推送地址 | string |

## 车辆入场推送

系统将向配置的地址发送Post请求

**Body**:
```
{
  "id": 0,
  "license": "苏D00000"
  "laneId": 1
  "laneName": "南门",
  "isInterim": true,
  "color": 0,
  "entryTime": "2018-11-30T05:29:02.220Z",
  "panoramaPictureUrl": "string",
  "licensePictureUrl": "string",
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id | 记录id | int |
| license | 车牌号 | string |
| laneId | 车道id | int |
| laneName | 车道名称 | date |
| isInterim | 是否是临时车 | bool |
| color | 车身颜色。0-其他， 1-白， 2-黑， 3-红， 4-蓝， 5-黄， 6-灰， 7-绿 | int |
| entryTime | 入场时间 | date |
| panoramaPictureUrl | 全景图url | string |
| licensePictureUrl | 车牌图url | string |


## 车辆出场推送

系统将向配置的地址发送Post请求

**Body**:
```
{
  "id": 0,
  "license": "苏D00000"
  "laneId": 1
  "laneName": "南门",
  "isInterim": true,
  "color": 0,
  "exitTime": "2018-11-30T05:29:02.220Z",
  "panoramaPictureUrl": "string",
  "licensePictureUrl": "string",
  "entryId": 1,
  "entryTime": "2018-11-30T05:29:02.220Z",
  "shouldPay": 0,
  "actualPay": 0,
  "payType": 1
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id | 记录id | int |
| license | 车牌号 | string |
| laneId | 车道id | int |
| laneName | 车道名称 | date |
| isInterim | 是否是临时车 | bool |
| color | 车身颜色。0-其他，1-白，2-黑，3-红，4-蓝，5-黄，6-灰，7-绿 | int |
| exitTime | 出场时间 | date |
| panoramaPictureUrl | 全景图url | string |
| licensePictureUrl | 车牌图url | string |
| entryId | 入场记录id，没有则为0 | int |
| entryTime | 日常时间，没有则空 | date |
| shouldPay | 应付金额 | double |
| actualPay | 实付金额 | double |
| payType | 支付方式。0-现金，1-支付宝，2-微信，3-银联，4-其他 | int |

## 添加临时访客

**Url**: Post /v1/visitors 

**Header**: Authorization: Bearer {token}

**Body**: 
```json
{
   "name": "访客",
   "tel": "13100000000",
   "notes": "hi" ,
   "license": "车牌号",
   "startTime": "2018-07-01T00:00:00+08:00",
   "endTime": "2018-07-01T00:00:00+08:00"
}
```

**返回内容**： 200 Ok

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| name | 必填，访客名称 | string|
| tel | 联系电话 | string |
| notes | 备注 | string |
| license | 车牌号| string |
| startTime | 必填，开始时间 | date |
| endTime | 必填，结束时间 | date |
