# 满意评价接口

> url: https://www.yiyadr.com/my-doctor/judge/insert

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 登陆用户ID
orderId | 是 | 商品/预约医生/预约理疗/预约手术的订单ID
type | 是 | 订单类型，0:商品评价，1:预约医生评价，2:理疗评价，3:手术评价
judgeLevel | 是 | 评价星级，数字1～5
comment | 是 | 文字描述

## 返回参数
无

返回结果示例：
```
{
code: 200,
message: "ok"
}

```