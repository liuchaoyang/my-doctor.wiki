# 推荐记录接口

> url: https://www.yiyadr.com/my-doctor/user/score/recommend_list

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id


## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
userName | 是 | 推荐好友
payAmount | 是 | 消费金额
createTime | 是 | 消费时间
score | 是 | 豆芽

返回结果示例：
```
{
code: 200,
message: "ok"，
data: [
{
score: 500,
payAmount: 500,
createTime: "2019-01-24 19:31:27",
userName: "刘朝阳"
}
]
}

```