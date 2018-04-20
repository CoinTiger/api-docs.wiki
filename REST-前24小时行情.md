# [前24小时行情]()

#### [GET {Market_Macro}/market/detail 获取 Market Detail 24小时成交量数据]()

NOTE

替换$symbol$为tchbtc, ethbtc等相应币对

------

请求参数:

| 参数名称 | 是否必须 |  类型  |       描述        | 默认值 | 取值范围                          |
| :------: | :------: | :----: | :---------------: | :----: | :-------------------------------- |
| api_key  |   true   | String | 平台分配的api key |        |                                   |
|  symbol  |   true   | String |      交易对       |        | tchbtc, ethbtc,btcbitcny,eosbtc.. |

------

响应数据:

| 参数名称 | 是否必须 |  类型  |                             描述                             | 取值范围                    |
| :------: | :------: | :----: | :----------------------------------------------------------: | --------------------------- |
|   code   |   true   | String |                         请求处理状态                         | 0成功 <br />非0具体错误原因 |
|   msg    |   true   | String |                    具体错误描述or成功描述                    |                             |
|    ch    |   true   | String | 数据所属的 channel，<br />格式：market.$ symbol_depth.$type<br /> |                             |
|    ts    |   true   |  long  |                   数据产生时间，单位：毫秒                   |                             |

------

tick 说明:

```
"tick": {
            "amount": 8848738.84824509, //交易额
            "vol": 176.2158, //交易量
            "high": 52892.62357326, //最高价
            "low": 49262.16, //最低价
            "rose": -0.03721117, //涨幅
            "close": 50281.60548325, //收盘价
            "open": 52743.50380325 //开盘价
        }
```

------

请求响应示例:

```
/* GET /api/market/detail?api_key=101311001&symbol=btcbitcny
{
    "code": "0",
    "msg": "suc",
    "data": {
        "ch": "market.btcbitcny.ticker",
        "trade_ticker_data": {
            "tick": {
                "amount": 7418370.49115073,
                "vol": 148.5636,
                "high": 52494.09797291,
                "low": 48645.1,
                "rose": -0.00656059,
                "close": 49375.30927674,
                "open": 51196.00406763
            },
            "ts": 1521747255985
        }
    }
}

/* GET /api/market/detail?api_key=101311001&symbol=btcbitcny
{
    "code": "2",
    "msg": "您已超出API调用次数限制",
    "data": null
}

/* GET /api/market/detail?api_key=not-exist&symbol=btcbitcny
{
    "code": "2",
    "msg": "api_key 不能为空",
    "data": null
}

/* GET /api/market/detail?api_key=101311001&symbol=not-exist
{
    "code": "2",
    "msg": "symbol 不能为空",
    "data": null
}
```

