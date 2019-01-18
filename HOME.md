支持所有在CoinTiger站交易中的交易对

域名：api.cointiger.com

备用域名：api.cointiger.pro

注：CoinTiger API 请去官网 - 个人中心 - API管理 页面进行申请，
    rest API调用次数限制为每秒6次,请控制好频率，否则会触碰我们的安全机制，建议两个域名做轮询动态切换，以防止一个域名访问不通的情况，
    如调用API时发现被拦截，说明已触碰我们的安全机制，如果需要更高频次的访问，请与商务联系！


  ### 一、API请求地址

  **Trading rest v2 api** (新版本)

  ```
     Trading_Macro_v2 = https://api.cointiger.pro/exchange/trading/api/v2
  ```

  **Trading rest api**  (旧版本)

  ```
     Trading_Macro = https://api.cointiger.pro/exchange/trading
  ```
  **Market rest api**  
  ```
     Market_Macro = https://api.cointiger.pro/exchange/trading/api/market
  ```
  ##### Market  detail api  (适用于行情展示平台使用)

  ```
  https://www.cointiger.pro/exchange/api/public/market/detail (get)：
  ```

  **wss api**

  ```
     wss://api.cointiger.pro/exchange-market/ws
  ```

    注：header必须携带参数,要符合 RFC 标准则

    Language:语言；如zh_CN,en_US
    User-Agent:Mozilla/5.0(Macintosh;U;IntelMacOSX10_6_8;en-us)AppleWebKit/534.50(KHTML,likeGecko)Version/5.1Safari/534.50
    Referer:https://api.cointiger.pro

  ------

  ​

###    二、Public API接口	


  ```
  适用于coinTiger.pro ，coinTiger.com（rest API调用次数限制为每秒6次）
  ```
  #### （1）Websocket API

 - [请求与订阅说明](/cointiger/api-docs/wiki/Public-请求与订阅说明)
 - [K线行情](/cointiger/api-docs/wiki/Public-K线行情)
 - [前24小时行情](/cointiger/api-docs/wiki/Public-前24小时行情)
 - [实时成交信息](/cointiger/api-docs/wiki/Public-实时成交信息)
 - [深度盘口](/cointiger/api-docs/wiki/Public-深度盘口)
 - [K线历史数据](/cointiger/api-docs/wiki/Public-K线历史数据)
 - [成交历史数据](/cointiger/api-docs/wiki/Public-成交历史数据)

#### （2)  v2-版本 REST API 
 - [查询系统当前时间](/cointiger/api-docs/wiki/查询系统当前时间-（v2-版本）)
 - [查询cointiger站支持的所有币种](/cointiger/api-docs/wiki/查询cointiger站支持的所有币种-（v2-版本）)


  ####  （3） REST API

  - [前24小时行情](/cointiger/api-docs/wiki/REST-前24小时行情)
  - [深度盘口](/cointiger/api-docs/wiki/REST-深度盘口)
  - [K线历史数据](/cointiger/api-docs/wiki/REST-K线历史数据)
  - [成交历史数据](/cointiger/api-docs/wiki/REST-成交历史数据)
  - [前24小时行情（适用于行情展示平台使用）](/cointiger/api-docs/wiki/前24小时行情-(适用于行情展示平台使用))


------

###     三、v2版本 - Trading API接口 （https）

```
 适用于coinTiger.pro ，coinTiger.com （API调用次数限制为每秒6次）
```

- [创建订单](/cointiger/api-docs/wiki/创建订单-（v2版本）)

- [查询当前委托、历史委托](/cointiger/api-docs/wiki/查询当前委托、历史委托-（v2-版本）)

- [查询当前成交、历史成交](/cointiger/api-docs/wiki/查询当前成交、历史成交（v2-版本）)

- [查询某个订单的成交明细](/cointiger/api-docs/wiki/查询某个订单的成交明细-（v2-版本）)

- [查询某个订单详情](/cointiger/api-docs/wiki/查询某个订单详情-（v2-版本）)

- [批量撤销订单](/cointiger/api-docs/wiki/批量撤销订单-（v2-版本）)

### 四、Trading API接口（https）

  ```
  适用于coinTiger.pro ，coinTiger.com （API调用次数限制为每秒6次）
  ```
- [交易API签名规则](/cointiger/api-docs/wiki/Trading-API-签名规则)

 - [创建订单](/cointiger/api-docs/wiki/Trading-创建订单)

 - [获取当前委托](/cointiger/api-docs/wiki/Trading-获取当前委托)

 - [取消订单](/cointiger/api-docs/wiki/Trading-取消订单)

 - [获取历史委托](/cointiger/api-docs/wiki/Trading-获取历史委托)

 - [获取成交记录](/cointiger/api-docs/wiki/Trading-获取成交记录)

 - [获取资金状况](/cointiger/api-docs/wiki/Trading-获取资金状况)

