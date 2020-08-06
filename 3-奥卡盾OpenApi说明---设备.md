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
      "pictureUrl": "照片url",
      "name": "张三",
      "number": "0000001",
      "sex": 0,
      "address": "住址",
      "idCard": "320000000000",
      "phone": "15111111111",
      "nativePlace": "江苏",
      "notes": "备注",
      "pictureId": 0,
      "departmentId": 0,
    }
  ]
}
```


**字段说明**： 

| 名称 | 描述 | 类型 |
| ----------- | ----------- | ----------|
| id | 是否启用 | bool |
| departmentName| 入场事件推送地址 | string |
| pictureUrl| 出场事件推送地址 | string |
| number| 待入场事件推送地址 | string |
| sex| 待出场事件推送地址 | string |
| address| 车场结构变更推送地址 | string |
| idCard| 签名密钥 | string |
| idCard| 签名密钥 | string |
| idCard| 签名密钥 | string |
| idCard| 签名密钥 | string |