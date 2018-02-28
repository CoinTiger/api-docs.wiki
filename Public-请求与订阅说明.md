# 请求与订阅说明



### 1. 访问地址

```
wss://api.cointiger.com/exchange-market/ws
```

### 2. 数据压缩

WebSocket API 返回的所有数据都进行了 GZIP 压缩，需要 client 在收到数据之后解压。

### 3. 心跳

WebSocket API 支持双向心跳，无论是 Server 还是 Client 都可以发起 `ping` message，对方返回 `pong` message。

WebSocket Server 发送心跳：

```
{"ping": 1519789122605}
```

WebSocket Client 应该返回：

```
{"pong": 1519789122605}
```



### 4. 订阅数据(sub)

#### 订阅数据的格式

成功建立和 WebSocket API 的连接之后，向 Server 发送如下格式的数据来订阅数据：

```
{
 "event":"sub",
 "params":{
 	    "channel":"xxx",// xxx为对应的要订阅的频道名称
 	    "cb_id":"自定义"
          }
}
```



### 5. 取消订阅(unsub)

#### 取消订阅的格式

WebSocket Client 订阅数据之后，可以取消订阅，取消订阅之后 WebSocket Server 将不会再发送该 topic 的数据，取消订阅的格式如下：

```
{
 "event":"unsub",
 "params":{
 	    "channel":"xxx",// xxx为对应的要订阅的频道名称
 	    "cb_id":"自定义"
 	  }
}
```