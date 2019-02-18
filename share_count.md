# 推荐统计接口

> url: https://www.yiyadr.com/my-doctor/user/score/recommend_count

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id


## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
num | 是 | 推荐总个数
score | 是 | 消费总积分

返回结果示例：
```
{
code: 200,
message: "ok"，
data: [
{
score: 500,
num: 1
}
]
}

```