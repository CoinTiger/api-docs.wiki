# 前24小时行情

> NOTE
>
> 替换$symbol$为tchbtc, ethbtc等相应币对

**请求**

 

```
{
 "event":"sub",
 "params":{
 	    "channel":"market_$symbol$_ticker",
 	    "cb_id":"自定义"
 	  }
}
```

 

**返回订阅状态1次**

 

```
{
  "event_rep":"subed",
  "channel":"market_$symbol$_ticker",
  "cb_id":"原路返回",
  "ts":1506584998239,
  "status":"ok"
}
```

 

**持续返回订阅消息**

 

```
{
	"channel":"market_$symbol$_ticker",
	"ts":1506584998239,//请求时间
	"tick":{
		"id":1506584998,//冗余，无实际意义，时间戳
		"amount":123.1221,//交易额
		"vol":1212.12211,//交易量
		"open":2233.22,//开盘价
		"close":1221.11,//收盘价
		"high":22322.22,//最高价
		"low":2321.22,//最低价
		"rose":-0.2922,//涨幅
		"ts":1506584998239//数据产生时间
	       }
}

```

 