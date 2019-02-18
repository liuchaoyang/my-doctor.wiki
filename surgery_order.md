# 理疗预约下单接口

> url: https://www.yiyadr.com/my-doctor/surgery/order/insert

> Request Method: POST
> 请求参数格式为：application/json（参考理疗预约）
## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 登陆用户ID
userName | 是 | 患者姓名
userMobile | 是 | 患者手机号
orderTime | 是 | 预约时间
orgId | 是 | 医院id
surgeryId | 是 | 理疗id
doctorId | 是 | 医生id

## 返回参数
无

返回结果示例：
```
{
code: 200,
message: "ok"
}

```