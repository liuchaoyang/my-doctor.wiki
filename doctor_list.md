# 医生查询接口

> url: https://www.yiyadr.com/my-doctor/doctor/list_by_orgId

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
orgId | 是 | 地区查询获得的id(第三级id，北京-海淀-海淀医院，这里传海淀医院的id)


## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
userId |否 | 医生id
name |否 | 医生姓名
professionTitle |否 | 职称
yprice |否 | 原挂号费
price |否 | 挂号费优惠价
skillInfo |否 | 擅长
description |否 | 简介

返回结果示例：
```
{
code: 200,
message: "ok",
data: [
  {
    userId: "4028803567b0a97b0167b0ac5a490003",
    name: "海淀医生",
    professionTitle: "教授",
    orgName: "海淀医院",
    yprice: "1000",
    price: "800",
    skillInfo: "擅长",
    description: "简介"
  }]
}

```