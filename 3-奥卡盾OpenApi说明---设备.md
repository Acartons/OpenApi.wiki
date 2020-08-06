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

