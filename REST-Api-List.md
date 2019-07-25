CoinTiger REST API有两种权限，行情和交易。

### Public API

用户可通过Public API获取最新的市场行情，Public API是公共的，面向所有API用户开放。

| 功能                           | API                                     | 详情                                                         |
| ------------------------------ | --------------------------------------- | ------------------------------------------------------------ |
| 获取所有交易对信息             | GET {Trading_Macro_v2}/currencys/v2     | [查看](/CoinTiger/api-docs/wiki/GET-%7BTrading_Macro_v2%7D-currencys-查询cointiger站支持的所有币种-(V2版本)) |
| 获取所有交易对信息(不推荐使用) | GET {Trading_Macro_v2}/currencys        | [查看](/CoinTiger/api-docs/wiki/查询cointiger站支持的所有币种) |
| 查询系统当前时间               | GET {Trading_Macro_v2}/timestamp        | [查看](/cointiger/api-docs/wiki/查询系统当前时间-（v2-版本）) |
| 所有币对最新24小时行情         | GET exchange/api/public/market/detail   | [查看](/cointiger/api-docs/wiki/前24小时行情-(适用于行情展示平台使用)) |
| 单个币对最新24小时行情         | GET {Market_Macro}/market/detail        | [查看](/cointiger/api-docs/wiki/REST-前24小时行情)           |
| 单个币对成交历史数据           | GET {Market_Macro}/market/history/trade | [查看](/cointiger/api-docs/wiki/REST-成交历史数据)           |
| 单个币对k线历史数据            | GET {Market_Macro}/market/history/kline | [查看](/cointiger/api-docs/wiki/REST-K线历史数据)            |
| 单个币对盘口数据               | GET {Market_Macro}/market/depth         | [查看](/cointiger/api-docs/wiki/REST-深度盘口)               |

### Private Trading API

Private Trading API使用时，需要使用在CoinTiger申请的Api key和Secret进行签名,[签名规则](/cointiger/api-docs/wiki/签名认证)。 

| 功能                   | API                                           | 详情                                                         |
| ---------------------- | --------------------------------------------- | ------------------------------------------------------------ |
| 创建订单               | POST {Trading_Macro_v2}/order                 | [查看](/cointiger/api-docs/wiki/创建订单-（v2版本）)         |
| 批量取消订单           | POST {Trading_Macro_v2}/order/batch_cancel    | [查看](/cointiger/api-docs/wiki/批量撤销订单-（v2-版本）)    |
| 查询当前委托           | POST {Trading_Macro_v2}/order/current         | [查看](/CoinTiger/api-docs/wiki/查询当前委托)                |
| 查询历史委托           | POST {Trading_Macro_v2}/order/history         | [查看](/CoinTiger/api-docs/wiki/查询历史委托)                |
| 查询当前成交和历史成交 | GET {Trading_Macro_v2}/order/match_results/v2 | [查看](/cointiger/api-docs/wiki/查询当前成交、历史成交（v2-版本）) |
| 查询成交明细           | GET {Trading_Macro_v2}/order/make_detail      | [查看](/cointiger/api-docs/wiki/查询某个订单的成交明细-（v2-版本）) |
| 查询订单详情           | GET {Trading_Macro_v2}/order/details          | [查看](/cointiger/api-docs/wiki/查询某个订单详情-（v2-版本）) |
| 账户余额               | GET {Trading_Macro}/api/user/balance          | [查看](/cointiger/api-docs/wiki/Trading-获取资金状况)        |


Private Trading Api曾做过做过接口升级，新版本[Private Trading Api](/cointiger/api-docs/wiki/REST-Api-List)兼容老版本，新用户可直接使用新版本Api。曾经使用过历史版本用户点击[Private Trading Api](/cointiger/api-docs/wiki/Private-Trading-Api-历史版本) 历史版本查看。