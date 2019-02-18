# 地区查询接口

> url: https://www.yiyadr.com/my-doctor/org/list_by_parentId

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
parentId |否 | 不传，则返回第一级地区列表


## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
id |否 | id
parentId |否 | 父id
orgname |否 | 地区/医院名称，数据库层级结构：北京-海淀-海淀医院
address |否 | 医院位置
showText |否 | 医院称号，三级甲等...

返回结果示例：
```
{
code: 200,
message: "ok",
data: [
  {
    id: "122",
    orgname: "河北",
    showText: "摩云"
  },
  {
    id: "136",
    parentId: "129",
    orgname: "海淀医院",
    address: "海淀中关村1号",
    showText: "三级甲等"
  }]
}

```