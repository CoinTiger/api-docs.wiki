

# 取消订单

**{Trading_Macro}/api/order  (DELETE)**

 **请求参数**

| 参数       | 填写类型 | 说明            |
| -------- | ---- | ------------- |
| api_key  | 必填   | 平台分配的api key  |
| order_id | 必填   | 订单ID          |
| symbol   | 必填   | 如，tchbtc, ethbtc |
| time     | 必填   | 时间戳           |
| sign     | 必填   | 签名            |

 

**响应体**

 

| 字段   | 实例    | 解释        |
| ---- | ----- | --------- |
| code | 0     |           |
| msg  | "suc" | code>0 失败 |
| data |       |           |

 

