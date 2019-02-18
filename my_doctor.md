# 我的私人医生接口

> url: https://www.yiyadr.com/my-doctor/doctor/my_doctor

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id


## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
userId |否 | 医生id
name |否 | 医生姓名
professionTitle |否 | 职称
orgName |否 | 所在医院
skillInfo |否 | 擅长
describe |否 | 简介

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
    skillInfo: "擅长",
    describe: "简介"
  }]
}

```