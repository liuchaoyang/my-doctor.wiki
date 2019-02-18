# 聊天接口

> url: https://www.yiyadr.com/my-doctor/doctor/chat_list

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id
doctorId | 是 | 医生id

## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id
doctorId | 是 | 医生id
sendId | 是 | 发送方id
message | 是 | 消息

返回结果示例：
```
{
code: 200,
message: "ok"
}

```