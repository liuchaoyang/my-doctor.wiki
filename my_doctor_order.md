# 我的挂号接口

> url: https://www.yiyadr.com/my-doctor/doctor_order/list_by_user

> Request Method: POST

## 请求参数
参数名 | 必传 | 说明
---|:--:|---:
userId | 是 | 用户id


## 返回参数
参数名 | 必传 | 说明
---|:--:|---:
id |否 | 预约id
code |否 | 预约码
doctorName |否 | 医生姓名
orgName |否 | 医院名
deptName |否 | 科室名
professionTitle |否 | 职称
yprice |否 | 原挂号费
price |否 | 挂号费优惠价
skillInfo |否 | 擅长
description |否 | 简介
patientName |是 | 患者姓名
patientMobile |是 | 患者手机号
patientDesc |是 | 患者描述
makeDate |是 | 预约时间
makeType |是 | 1，上午；2:下午
pay |是 | 实际支付金额
createTime |是 | 申请时间

返回结果示例：
```
{
    "code":200,
    "message":"ok",
    "data":[
        {
            "id":3,
            "doctorId":"4028803567b0a97b0167b0ac5a490003",
            "doctorName":"海淀医生",
            "orgName":"海淀医院",
            "professionTitle":"教授",
            "deptName":"内科",
            "skillInfo":"擅长",
            "description":"简介",
            "patientName":"3",
            "patientMobile":"4",
            "patientDesc":"5",
            "makeDate":"2018-12-29",
            "makeType":1,
            "pay":0,
            "yprice":111,
            "price":11,
            "createTime":"2018-12-19 11:58:18"
        }
    ]
}

```