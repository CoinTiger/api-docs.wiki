CoinTiger REST API有两种权限，行情和交易。

### Public API

用户可通过Public API获取最新的市场行情，Public API是公共的，面向所有API用户开放。

| 功能                   | API                                                 | 详情 |
| ---------------------- | --------------------------------------------------- | ---- |
| 获取所有交易对信息     | GET {base_url}/{Trading_Macro_v2}/currencys         | 查看 |
| 查询系统当前时间       | GET {base_url}/{Trading_Macro_v2}/timestamp         | 查看 |
| 所有币对最新24小时行情 | GET {base_url}/exchange/api/public/market/detail    | 查看 |
| 单个币对最新24小时行情 | GET {base_url}/{Market_Macro}/market/detail         | 查看 |
| 单个币对成交历史数据   | GET {base_url}/ {Market_Macro}/market/history/trade | 查看 |
| 单个币对k线历史数据    | GET {base_url}/ {Market_Macro}/market/history/kline | 查看 |
| 单个币对盘口数据       | GET {base_url}/ {Market_Macro}/market/depth         | 查看 |

### Private Trading API

Private Trading API使用时，需要使用在CoinTiger申请的Api key和Secret进行签名,[签名规则](/cointiger/api-docs/wiki/签名认证)。 

| 功能                   | API                                                   | 详情 |
| ---------------------- | ----------------------------------------------------- | ---- |
| 创建订单               | POST {base_url}/{Trading_Macro_v2}/order              | 查看 |
| 批量取消订单           | POST {base_url}/{Trading_Macro_v2}/order/batch_cancel | 查看 |
| 查询当前委托和历史委托 | GET {base_url}/{Trading_Macro_v2}/order/orders        | 查看 |
| 查询当前成交和历史成交 | GET {base_url}/{Trading_Macro_v2}/order/match_results | 查看 |
| 查询成交明细           | GET {base_url}/{Trading_Macro_v2}/order/make_detail   | 查看 |
| 查询订单详情           | GET {base_url}/{Trading_Macro_v2}/order/details       | 查看 |
| 账户余额               | GET {base_url}/{Trading_Macro}/api/user/balance       | 查看 |

Private Trading Api曾做过做过接口升级，新版本[Private Trading Api](/cointiger/api-docs/wiki/REST-Api-List)兼容老版本，新用户可直接使用新版本Api。曾经使用过历史版本用户点击[Private Trading Api](/cointiger/api-docs/wiki/Private-Trading-Api-历史版本) 历史版本查看。