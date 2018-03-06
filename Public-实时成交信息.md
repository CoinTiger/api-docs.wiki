# 实时成交信息

> NOTE
>
> 替换$symbol$为tchbtc, ethbtc等相应币对

**请求**

 

```
{
 "event":"sub",
 "params":{
 	    "channel":"market_$symbol$_trade_ticker",
 	    "cb_id":"自定义"
 	  }
}
```

 

**返回订阅状态1次**

 

```
{
  "event_rep":"subed",
  "channel":"market_$symbol$_trade_ticker",
  "cb_id":"原路返回",
  "ts":1506584998239,
  "status":"ok"
}
```

 

**持续返回订阅消息**

 

```
{
 "channel":"market_$symbol$_trade_ticker",
 "ts":1506584998239,//请求时间
 "tick":{
	"id":12121,//data中最大交易ID
	"ts":1506584998239,//data中最大时间
	"data":[
		{
		   "id":12121,//交易ID
		   "side":"buy",//买卖方向buy,sell
		   "price":32.233,//单价
		   "vol":232,//数量
		   "amount":323,//总额
		   "ts":1506584998239,//数据产生时间
		   "ds":'2017-09-10 23:12:21'
		},
		{
		   "id":12120,//交易ID
		   "side":"buy",//买卖方向buy,sell
		   "price":32.233,//单价
		   "vol":232,//数量
		   "amount":323,//总额
		   "ts":1506584998239,//数据产生时间
		   "ds":'2017-09-10 23:12:21'
		}
	     ]
        }
}

```

 