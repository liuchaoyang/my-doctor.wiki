# 聊天接口

> url: https://www.yiyadr.com/my-doctor/doctor_order/insert

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id
doctorId | 是 | 医生id
userName | 是 | 患者姓名
userMobile | 是 | 患者手机号
description |  | 描述
makeDate | 是 | 预约时间，eg：2018-12-19
makeType | 是 | 预约时间：1，上午；2:下午
file | 否 | 上传文件，post form表单的multipart file文件上传即可


## 返回参数
无

返回结果示例：
```
{
code: 200,
message: "ok"
}

```