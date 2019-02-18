# 我的理疗接口

> url: https://www.yiyadr.com/my-doctor/physical/order/list

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id

## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
id | 是 | 理疗订单id
name | 是 | 理疗名称
orderTime | 是 | 预约时间
status | 是 | 理疗状态，0:未到院，1:已到院，2:已经评价

返回结果示例：
```
{
code: 200,
message: "ok"，
"data": [
        {
            "orderTime": "2018-01-01 01:01:01",
            "name": "理疗1",
            "id": 1,
            "status": 0
        }
    ]
}

```