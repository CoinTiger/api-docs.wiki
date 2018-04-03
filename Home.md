# HOME

支持**所有在CoinTiger站**交易中的交易对

域名：api.cointiger.com

**注：CoinTiger API 目前为内测阶段，如需开通，请将用户名和联系方式发送至support@cointiger.com**

## 一、API请求地址

  **Trading rest api**  
```
   https://api.cointiger.com/exchange/trading/api
```
  **Market rest api**  
```
   https://api.cointiger.com/api/
```

 **wss api**<br/>
```
   wss://api.cointiger.com/exchange-market/ws
```

  注：header必须携带参数

  Language:语言；如zh_CN,en_US



## 二、Public API接口(Websocket)


```
适用于coinTiger.com
```
- [请求与订阅说明](/cointiger/api-docs/wiki/Public-请求与订阅说明)

- [K线行情](/cointiger/api-docs/wiki/Public-K线行情)

- [前24小时行情](/cointiger/api-docs/wiki/Public-前24小时行情)

- [实时成交信息](/cointiger/api-docs/wiki/Public-实时成交信息)

- [深度盘口](/cointiger/api-docs/wiki/Public-深度盘口)

- [K线历史数据](/cointiger/api-docs/wiki/Public-K线历史数据)

- [成交历史数据](/cointiger/api-docs/wiki/Public-成交历史数据)

### 三、Trading API接口（https）

```
适用于coinTiger.com （API调用次数限制为每秒6次）
```
- [交易API签名规则](/cointiger/api-docs/wiki/Trading-API-签名规则)

- [创建订单](/cointiger/api-docs/wiki/Trading-创建订单)

- [获取当前委托](/cointiger/api-docs/wiki/Trading-获取当前委托)

- [取消订单](/cointiger/api-docs/wiki/Trading-取消订单)

- [获取历史委托](/cointiger/api-docs/wiki/Trading-获取历史委托)

- [获取成交记录](/cointiger/api-docs/wiki/Trading-获取成交记录)

- [获取资金状况](/cointiger/api-docs/wiki/Trading-获取资金状况)

### 四、Public API接口(REST)
```
适用于CoinTiger.com
```
- [前24小时行情](/cointiger/api-docs/wiki/REST-前24小时行情)

- [深度盘口](/cointiger/api-docs/wiki/REST-深度盘口)

- [K线历史数据](/cointiger/api-docs/wiki/REST-K线历史数据)

- [成交历史数据](/cointiger/api-docs/wiki/REST-成交历史数据)