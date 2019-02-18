# 下单接口

> url: https://www.yiyadr.com/my-doctor/order/{productId}/{userId}

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id
productId | 是 | 商品id
count | 是 | 个数
pay | 是 | 支付金额


## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
data | 是 | 订单id

返回结果示例：
```
{
code: 200,
message: "ok",
data: 5
}

```