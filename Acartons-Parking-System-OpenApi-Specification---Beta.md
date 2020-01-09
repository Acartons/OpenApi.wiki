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

## 车辆出入推送设置

**Url**: Post /v1/pushConfig 

**Body**: 
```json
{
   "enable": true,
   "entryEventPushUrl": "http://domain/carEntry",
   "exitEventPushUrl": "http://domain/carExit",
   "entryBeforeEventPushUrl": "http://domain/carEntryBefore" ,
   "exitBeforeEventPushUrl": "http://domain/carExitBefore",
   "parkChangeEventPushUrl": "http://domain/parkChange",
   "signatureSecret": "xxxx",
}
```

**返回内容**： 200 Ok

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| enable | 是否启用 | bool |
| entryEventPushUrl | 入场事件推送地址 | string |
| exitEventPushUrl | 出场事件推送地址 | string |
| entryBeforeEventPushUrl | 待入场事件推送地址 | string |
| exitBeforeEventPushUrl | 待出场事件推送地址 | string |
| parkChangeEventPushUrl | 车场结构变更推送地址 | string |
| signatureSecret | 签名密钥 | string |

## 车辆入场推送

系统将向配置的地址发送Post请求

**Header**: X-Park-Signature: {signature} 

**Body**:
```
{
  "appId": "",
  "eventType": "vehicle.entry",
  "resource": {
    "id": 0,
    "license": "苏D00000",
    "laneId": 1,
    "laneName": "南门",
    "isInterim": true,
    "color": 0,
    "licenseColor": 0,
    "entryTime": "2018-11-30T05:29:02.220Z",
    "panoramaPictureUrl": "string",
    "licensePictureUrl": "string",
    "panoramaPictureId": 1,
    "licensePictureId": 2
  }
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| appId | 停车场标识 | string |
| eventType | 推送事件名称 | string |
| id | 记录id | int |
| license | 车牌号 | string |
| laneId | 车道id | int |
| laneName | 车道名称 | string |
| isInterim | 是否是临时车 | bool |
| color | 车身颜色。0-其他， 1-白， 2-黑， 3-红， 4-蓝， 5-黄， 6-灰， 7-绿 | int |
| licenseColor | 车牌颜色。0-蓝， 1-黄， 2-白， 3-黑， 4-其他， 5-绿， 6-黄绿 | int |
| entryTime | 入场时间 | datetime |
| panoramaPictureUrl | 全景图url | string |
| licensePictureUrl | 车牌图url | string |
| panoramaPictureId | 全景图id | string |
| licensePictureId | 车牌图id | string |

## 车辆出场推送

系统将向配置的地址发送Post请求

**Body**:
```
{
  "appId": "",
  "eventType": "vehicle.exit",
  "resource": {
    "id": 0,
    "license": "苏D00000",
    "laneId": 1,
    "laneName": "南门",
    "isInterim": true,
    "color": 0,
    "licenseColor": 0,
    "exitTime": "2018-11-30T05:29:02.220Z",
    "panoramaPictureUrl": "string",
    "licensePictureUrl": "string",
    "panoramaPictureId": 1,
    "licensePictureId": 2
    "entryId": 1,
    "entryTime": "2018-11-30T05:29:02.220Z",
    "shouldPay": 0,
    "actualPay": 0,
    "payType": 1
  }
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| appId | 停车场标识 | string |
| eventType | 推送事件名称 | string |
| id | 记录id | int |
| license | 车牌号 | string |
| laneId | 车道id | int |
| laneName | 车道名称 | string |
| isInterim | 是否是临时车 | bool |
| color | 车身颜色。0-其他，1-白，2-黑，3-红，4-蓝，5-黄，6-灰，7-绿 | int |
| licenseColor | 车牌颜色。0-蓝， 1-黄， 2-白， 3-黑， 4-其他， 5-绿， 6-黄绿 | int |
| exitTime | 出场时间 | datetime |
| panoramaPictureUrl | 全景图url | string |
| licensePictureUrl | 车牌图url | string |
| panoramaPictureId | 全景图id | string |
| licensePictureId | 车牌图id | string |
| entryId | 入场记录id，没有则为0 | int |
| entryTime | 日常时间，没有则空 | datetime |
| shouldPay | 应付金额 | double |
| actualPay | 实付金额 | double |
| payType | 支付方式。0-现金，1-支付宝，2-微信，3-银联，4-其他 | int |

## 车辆待入场推送

系统将向配置的地址发送Post请求，仅在`确认开闸`或`不开闸`时推送

**Header**: X-Park-Signature: {signature} 

**Body**:
```
{
  "appId": "",
  "eventType": "vehicle.entryBefore",
  "resource": {
    "license": "苏D00000",
    "laneId": 1,
    "laneName": "南门",
    "isInterim": true,
    "color": 0,
    "licenseColor": 0,
    "entryTime": "2018-11-30T05:29:02.220Z",
    "panoramaPictureUrl": "string",
    "licensePictureUrl": "string",
    "panoramaPictureId": 1,
    "licensePictureId": 2
  }
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| appId | 停车场标识 | string |
| eventType | 推送事件名称 | string |
| id | 记录id | int |
| license | 车牌号 | string |
| laneId | 车道id | int |
| laneName | 车道名称 | string |
| isInterim | 是否是临时车 | bool |
| color | 车身颜色。0-其他， 1-白， 2-黑， 3-红， 4-蓝， 5-黄， 6-灰， 7-绿 | int |
| licenseColor | 车牌颜色。0-蓝， 1-黄， 2-白， 3-黑， 4-其他， 5-绿， 6-黄绿 | int |
| entryTime | 入场时间 | datetime |
| panoramaPictureUrl | 全景图url | string |
| licensePictureUrl | 车牌图url | string |
| panoramaPictureId | 全景图id | string |
| licensePictureId | 车牌图id | string |


## 车辆待出场推送

系统将向配置的地址发送Post请求，仅在`确认开闸`或`不开闸`时推送

**Body**:
```
{
  "appId": "",
  "eventType": "vehicle.exit",
  "resource": {
    "license": "苏D00000",
    "laneId": 1,
    "laneName": "南门",
    "isInterim": true,
    "color": 0,
    "licenseColor": 0,
    "exitTime": "2018-11-30T05:29:02.220Z",
    "panoramaPictureUrl": "string",
    "licensePictureUrl": "string",
    "panoramaPictureId": 1,
    "licensePictureId": 2
    "entryId": 1,
    "entryTime": "2018-11-30T05:29:02.220Z",
    "shouldPay": 0,
    "actualPay": 0,
    "payType": 1
  }
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| appId | 停车场标识 | string |
| eventType | 推送事件名称 | string |
| id | 记录id | int |
| license | 车牌号 | string |
| laneId | 车道id | int |
| laneName | 车道名称 | string |
| isInterim | 是否是临时车 | bool |
| color | 车身颜色。0-其他，1-白，2-黑，3-红，4-蓝，5-黄，6-灰，7-绿 | int |
| licenseColor | 车牌颜色。0-蓝， 1-黄， 2-白， 3-黑， 4-其他， 5-绿， 6-黄绿 | int |
| exitTime | 出场时间 | datetime |
| panoramaPictureUrl | 全景图url | string |
| licensePictureUrl | 车牌图url | string |
| panoramaPictureId | 全景图id | string |
| licensePictureId | 车牌图id | string |
| entryId | 入场记录id，没有则为0 | int |
| entryTime | 日常时间，没有则空 | datetime |
| shouldPay | 应付金额 | double |
| actualPay | 实付金额 | double |
| payType | 支付方式。0-现金，1-支付宝，2-微信，3-银联，4-其他 | int |

## 停车场结构信息变更事件

停车场结构信息发生变动时将向配置的地址发送post请求。事件内容包括停车场信息修改，停车区域信息增、删、改，车道信息增、删、改。
考虑到实际需求与开发时间，目前资源数据仅包含id与name，如果需要更多字段可以沟通继续添加。需要注意的是，将来字段增加后，不同资源(resource)的字段也会不同。

**Body**:
```json
{
  "appId": "",
  "eventType": "",
  "resource": {
    "id": 0,
    "name": "park1"
  }
}
```

**字段说明**

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| appId | 停车场标识 | string |
| eventType | 推送事件名称(park.updated, parkArea.created, parkArea.updated, parkArea.deleted, lane.created, lane.updated, lane.deleted) | string |
| id | 记录id | int |
| name | 名称 | string |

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
| startTime | 必填，开始时间 | datetime |
| endTime | 必填，结束时间 | datetime |

## 停车场结构信息查询

**url**: Get v1/park

**Header**:  Authorization: Bearer {token}

**Body**:
```json
{
   "id": 0,
   "name": "park",
   "parkAreas": [{
     "id": 0,
     "name": "parkArea"
   }],
   "lanes":[{
     "id": 0,
     "name": "lane"
   }]
}
```

**返回内容**： 200 Ok

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id | 车场id | int |
| name | 车场名称 | string |
| parkAreas | 停车区域列表 | string |
| lanes | 车道列表 | string |


## 出入记录查询

**url**: Get v1/traffic

**Header**: Authorization: Bearer {token}

**QueryStrings**:

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| laneId | 车道id，默认为空 | int |
| license | 车牌号，默认为空 | string |
| isInterim | 是否是临时车，默认为空 | bool |
| includeEntry | 是否包含入场记录，默认为true | bool |
| includeExit | 是否包含出场记录，默认为true | string |
| startTime | 开始时间，默认为空 | datatime |
| endTime | 结束时间，默认为空 | datetime |

**返回内容**： 200 Ok

**Body**:

```json
{
  "entries": [{
    "id": 0,
    "license": "苏D00000",
    "laneId": 1,
    "laneName": "南门",
    "isInterim": true,
    "color": 0,
    "entryTime": "2018-11-30T05:29:02.220Z",
    "panoramaPictureUrl": "string",
    "licensePictureUrl": "string",
  }],
  "exits": [{
    "id": 0,
    "license": "苏D00000",
    "laneId": 1,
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
  }]
}
```

## 远程开闸
仅向相机发送开闸指令，不保存通行车辆信息

**url**: Get v1/openGate

**Header**: Authorization: Bearer {token}

**QueryStrings**:

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| laneId | 车道id | int |

**返回内容**： 200 Ok

## 相机抓拍
车道相机进行一次抓拍识别

**url**: Get v1/snap

**Header**: Authorization: Bearer {token}

**QueryStrings**:

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| laneId | 车道id | int |

**返回内容**： 200 Ok