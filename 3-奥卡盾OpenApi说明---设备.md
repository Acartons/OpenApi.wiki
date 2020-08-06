## 人员信息查询

**url**: Get v1/stuffs

**Header**: Authorization: Bearer {token}

**QueryStrings**:

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| page| 页码 | int |
| size | 每页数量 | int |
| number | 工号，默认为空 | string |
| name | 名称，默认为空 | string |
| phone | 电话，默认为空 | string |

**返回内容**： 200 Ok

**Body**:

```json
{
  "total": 0,
  "data": [
    {
      "id": 0,
      "departmentName": "人事部",
      "pictureUrl": "http://127.0.0.1/picures/xxxx.png",
      "name": "张三",
      "number": "0000001",
      "sex": 0,
      "address": "地址",
      "idCard": "320000000000",
      "phone": "15111111111",
      "nativePlace": "江苏",
      "notes": "备注"
    }
  ]
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id |  | int |
| departmentName | 部门名称 | string |
| pictureUrl | 照片地址 | string |
| name | 姓名 | string |
| number| 工号 | string |
| sex| 性别，0-女 1-男 | int |
| address| 地址 | string |
| phone| 手机号 | string |
| idCard| 身份证号 | string |
| nativePlace | 籍贯 | string |
| notes | 备注 | string |


## 设备信息查询

**url**: Get v1/devices

**Header**: Authorization: Bearer {token}

**返回内容**： 200 Ok

**Body**:

```json
 [
    {
      "id": 0,
      "deviceAreaName": "默认区域",
      "enable": true,
      "name": "南门",
      "notes": "备注",
      "number": 0,
      "ip": "192.168.0.11",
      "type": 0,
      "usageType": 0,
    }
  ]
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id |  | int |
| deviceAreaName| 区域名称 | string |
| enable | 是否启用 | bool |
| name | 名称 | string |
| number | 机号 | string |
| notes | 备注 | string |
| ip | ip | string |
| type | 类型 0-门禁控制器，1-人脸识别机，2-电梯控制器，3-消费机 | int |
| usageType | 应用类型 0-门禁，1-考勤，2-门禁和考勤 | int |


## 设备事件查询

**url**: Get v1/deviceEvents

**Header**: Authorization: Bearer {token}

**QueryStrings**:

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| page| 页码 | int |
| size | 每页数量 | int |
| deviceId | 设备id，默认为空 | int |
| eventFlag | 事件标识，默认为空 | string |
| recordDateStart | 事件时间开始，默认为空 | string |
| recordDateEnd | 事件时间结束，默认为空 | string |

**返回内容**： 200 Ok

**Body**:

```json
{
  "total": 0,
  "data": [
    {
      "id": 0,,
      "deviceId": 0,
      "recordTime": "2020-08-06T07:12:45.521Z",
      "deviceAreaName": "默认区域",
      "deviceName": "门禁机",
      "deviceNumber": 1,
      "deviceType": 0,
      "doorName": "门1",
      "doorType": 0,
      "cardNumber": "1111111111111",
      "eventFlag": 0,
      "eventName": "开门"
    }
  ]
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id |  | int |
| recordTime | 事件时间 | string |
| deviceId | 设备id | int |
| deviceAreaName | 区域名称 | string |
| deviceName | 设备名称 | string |
| deviceNumber | 设备机号 | int |
| deviceType | 设备类型 0-门禁控制器，1-人脸识别机，2-电梯控制器，3-消费机 | int |
| doorName | 门名称 | string |
| doorType | 门类型 0-进门，1-出门，2-无 | int |
| cardNumber | 卡号 | string |
| eventFlag | 事件标识 | int |
| eventName | 事件名称 | string |


## 考勤记录查询

**url**: Get v1/attendRecords

**Header**: Authorization: Bearer {token}

**QueryStrings**:

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| page| 页码 | int |
| size | 每页数量 | int |
| deviceId | 设备id，默认为空 | int |
| stuffId | 人员id，默认为空 | int |
| recordDateStart | 事件时间开始，默认为空 | string |
| recordDateEnd | 事件时间结束，默认为空 | string |

**返回内容**： 200 Ok

**Body**:

```json
{
  "total": 0,
  "data": [
    {
      "id": 0, 
      "deviceId": 0,
      "stuffId": 0,
      "recordTime": "2020-08-06T08:14:39.742Z",
      "deviceAreaName": "默认区域",
      "deviceName": "门禁机",
      "deviceNumber": 0,
      "deviceType": 0,
      "stuffName": "张三",
      "stuffNumber": "000001",
      "cardNumber": "10000000",
    }
  ]
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id |  | int |
| recordTime | 事件时间 | string |
| deviceAreaName | 区域名称 | string |
| deviceId | 设备id | int |
| deviceName | 设备名称 | string |
| deviceNumber | 设备机号 | int |
| deviceType | 设备类型 0-门禁控制器，1-人脸识别机，2-电梯控制器，3-消费机 | int |
| cardNumber | 卡号 | string |
| stuffId| 人员id | int |
| stuffName | 人员姓名 | string |
| stuffNumber | 人员工号 | string |

## 通行记录查询

**url**: Get v1/attendRecords

**Header**: Authorization: Bearer {token}

**QueryStrings**:

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| page| 页码 | int |
| size | 每页数量 | int |
| deviceId | 设备id，默认为空 | int |
| stuffId | 人员id，默认为空 | int |
| recordDateStart | 事件时间开始，默认为空 | string |
| recordDateEnd | 事件时间结束，默认为空 | string |

**返回内容**： 200 Ok

**Body**:

```json
{
  "total": 0,
  "data": [
    {
      "id": 0,
      "stuffId": 0,
      "recordDate": "2020-08-06T08:23:15.171Z",
      "recordTime": "2020-08-06T08:23:15.171Z",
      "deviceAreaName": "默认区域",
      "deviceId": 0,
      "deviceName": "门禁机",
      "deviceNumber": 0,
      "deviceType": 0,
      "doorName": "门1",
      "doorType": 0,
      "stuffName": "张三",
      "stuffNumber": "000001"
      "cardNumber": "10000000"
    }
  ]
}
```

**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id |  | int |
| recordTime | 事件时间 | string |
| deviceAreaName | 区域名称 | string |
| deviceId | 设备id | int |
| deviceName | 设备名称 | string |
| deviceNumber | 设备机号 | int |
| deviceType | 设备类型 0-门禁控制器，1-人脸识别机，2-电梯控制器，3-消费机 | int |
| doorName | 门名称 | string |
| doorType | 门类型 0-进门，1-出门，2-无 | int |
| cardNumber | 卡号 | string |
| stuffId| 人员id | int |
| stuffName | 人员姓名 | string |
| stuffNumber | 人员工号 | string |

