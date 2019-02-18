# 根据医院和理疗查询医生接口

> url: https://www.yiyadr.com/my-doctor/surgery/search_doctor

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
orgId | 是 | 医院id
surgeryId | 是 | 手术id

## 返回参数
无

返回结果示例：
```
{
code: 200,
message: "ok"，
data: [
{
doctorName: "刘朝阳",
doctorId: "2c948a8d679156890167915840ba0002"
}
]
}

```