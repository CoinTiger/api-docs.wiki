# [K线历史数据]()

#### [GET {Market_Macro}/market/history/kline 获取K线数据]()

NOTE

替换$symbol$为tchbtc, ethbtc等相应币对

------

请求参数:

| 参数名称 | 是否必须 | 类型    |       描述        | 默认值 | 取值范围                                           |
| :------- | :------: | :------ | :---------------: | :----: | :------------------------------------------------- |
| api_key  |   true   | String  | 平台分配的api key |        |                                                    |
| symbol   |   true   | String  |      交易对       |        | tchbtc, ethbtc,btcbitcny,eosbtc                    |
| period   |   true   | String  |      K线类型      |        | 1min,5min,15min,30min<br />60min,1day,1week,1month |
| size     |  false   | Integer |     获取数量      |  150   | [1,2000]                                           |

------

响应数据:

| 参数名称 | 是否必须 |  类型  |                             描述                             | 取值范围                    |
| :------: | :------: | :----: | :----------------------------------------------------------: | --------------------------- |
|   code   |   true   | String |                         请求处理状态                         | 0成功 <br />非0具体错误原因 |
|   msg    |   true   | String |                    具体错误描述or成功描述                    |                             |
|    ch    |   true   | String | 数据所属的 channel，<br />格式：market.$symbol$.kline.$period$<br /> |                             |

------

data 说明:

```
 "kline_data": [
            {
                "amount": 0.0004,//交易额
                "vol": 1,        //交易量
                "high": 0.0004,  //最高价
                "low": 0.0004,   //最低价
                "id": 1510416000,//时间刻度起始值
                "close": 0.0004, //收盘价
                "open": 0.0004   //开盘价
            }
        ]
```



------

请求响应示例:

```
/* GET /api/market/history/kline?api_key=110311001&symbol=btcbitcny&period=1day&size=200 */

{
    "code": "0",
    "msg": "suc",
    "data": {
        "ch": "market.btcbitcny_kline.1day",
        "kline_data": [
            {
                "amount": 0.0004,
                "vol": 1,
                "high": 0.0004,
                "low": 0.0004,
                "id": 1510416000,
                "close": 0.0004,
                "open": 0.0004
            }
        ]
    }
}

/* GET /api/market/history/kline?api_key=110311001&symbol=btcbitcny&period=1day&size=200 */
{
    "code": "2",
    "msg": "您已超出API调用次数限制",
    "ch": null,
    "ts": 0,
    "data": null
}

/* GET /api/market/history/kline?api_key=not-exist&symbol=btcbitcny&period=1day&size=200 */
{
    "code": "2",
    "msg": "api_key 不能为空",
    "data": null
}

/* GET /api/market/history/kline?api_key=110311001&symbol=not-exist&period=1day&size=200 */
{
    "code": "2",
    "msg": "symbol 不能为空",
    "data": null
}

/* GET /api/market/history/kline?api_key=110311001&symbol=btcbitcny&period=not-exist&size=200 */
{
    "code": "2",
    "msg": "period 不能为空",
    "data": null
}

/*GET /api/market/history/kline?api_key=110311001&symbol=btcbitcny&period=1day&size=not-exist */
{
    "code": "2",
    "msg": "size 请求参数不合法", //参数范围: [1,2000]
    "data": null
}

```

