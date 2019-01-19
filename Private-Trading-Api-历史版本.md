## Private Trading Api 历史版本

由于CoinTiger Private Trading Api做过版本升级，此页面内容面向曾经使用v1版本用户。新用户可以直接使用最新版本，点击查看最新版本Private Trading Api。（tips，超链点击跳转到REST Api List页面）

Private Trading API

Private Trading API使用时，需要使用在CoinTiger申请的Api key和Secret进行签名， [ 签名规则](cointiger/api-docs/wiki/签名认证)。

| 功能         | API                                   | 详情                                                  |
| ------------ | ------------------------------------- | ----------------------------------------------------- |
| 创建订单     | POST {Trading_Macro}/api/order        | [查看](/cointiger/api-docs/wiki/Trading-创建订单)     |
| 取消订单     | DELETE {Trading_Macro}/api/order      | [查看](/cointiger/api-docs/wiki/Trading-取消订单)     |
| 获取当前委托 | GET {Trading_Macro}/api/order/new     | [查看](/cointiger/api-docs/wiki/Trading-获取当前委托) |
| 获取历史委托 | GET {Trading_Macro}/api/order/history | [查看](/cointiger/api-docs/wiki/Trading-获取历史委托) |
| 获取成交记录 | GET {Trading_Macro}/api/order/trade   | [查看](/cointiger/api-docs/wiki/Trading-获取成交记录) |
| 获取资金情况 | GET {Trading_Macro}/api/user/balance  | [查看](/cointiger/api-docs/wiki/Trading-获取资金状况) |