# HOME

支持**所有在CoinTiger站**交易中的交易对

域名：服务器使用api.cointiger.com

## 一、API请求地址

  **rest api**  
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;http://59.110.224.255/exchange/trading/api  (测试)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;https://www.cointiger.com/exchange/trading/api  (生产)
```

 **wss api**<br/>
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ws://59.110.224.255/exchange-market/ws (测试) 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;wss://www.cointiger.com/exchange-market/ws (生产)
```

  注：header必须携带参数

  Language:语言；如zh_CN,en_US



#### 1. 通用规则	

1. &nbsp;&nbsp; 所有api，除白名单(public api)外，需要携带参数sign

2. &nbsp;&nbsp; 所有api需携带参数time(时间戳)，及sign(签名，白名单内api除外)

3. &nbsp;&nbsp; sign签名验证规则： 

    1)    POST请求，SRV会合并post及get的所有参数，请勿设置相同的key，POST时，time,token,sign也放到get参数中

    2)    分配给用户的apikey和apisecret为加密秘钥，请安全保存

    3)    sign的生成规则：sign=HMAC-SHA512(key1+value1+key2+value2+secret)

    4)    所有参数的key按字母升序排列，为避免排序问题，key只能使用小写字母及"_"，并且“_”的排序在“z”之前，“”的排序在“_”之前，生成sign时，需先按key排序后，按上述方法加密，同时替换掉所有空格

4. &nbsp;&nbsp; 返回值结构外层固定{“code”:0,"msg":"suc","data":“”}

    1)    code:0为成功，大于0时，可以参考msg返回

    2)    msg:返回错误信息

    3)    data:有三种返回值，“”、{}、[]，需要根据接口返回值解析


#### 2. 通用返回码

注：100001-110000，系统错误保留段

100001：系统异常

100002：系统升级，暂停服务

100003：请求非法



## 二、Public API接口(websocket)


```
适用于CoinTiger.com
```

- [K线行情](/cointiger/api-docs/wiki/Public-K线行情)

- [前24小时行情](/cointiger/api-docs/wiki/Public-前24小时行情)

- [实时成交信息](/cointiger/api-docs/wiki/Public-实时成交信息)

- [深度盘口](/cointiger/api-docs/wiki/Public-深度盘口)

- [K线历史数据](/cointiger/api-docs/wiki/Public-K线历史数据)

- [成交历史数据](/cointiger/api-docs/wiki/Public-成交历史数据)

### 三、Trading API接口（https）

```
适用于CoinTiger.com
```

- [创建订单](/cointiger/api-docs/wiki/Trading-创建订单)

- [获取当前委托](/cointiger/api-docs/wiki/Trading-获取当前委托)

- [取消订单](/cointiger/api-docs/wiki/Trading-取消订单)

- [获取历史委托](/cointiger/api-docs/wiki/Trading-获取历史委托)

- [获取成交记录](/cointiger/api-docs/wiki/Trading-获取成交记录)

- [获取资金状况](/cointiger/api-docs/wiki/Trading-获取资金状况)
