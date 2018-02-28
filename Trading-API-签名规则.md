# Trading API 签名规则

#### 1. 通用规则	

1. &nbsp;&nbsp; 所有api，除白名单(public api)外，需要携带参数sign

2. &nbsp;&nbsp; 所有api需携带参数time(时间戳)，及sign(签名，白名单内api除外)

3. &nbsp;&nbsp; sign签名验证规则： 

    1)    POST请求，SRV会合并post及get的所有参数，请勿设置相同的key，POST时，time,token,sign也放到get参数中

    2)    分配给用户的apikey和apisecret为加密秘钥，请安全保存

    3)    sign的生成规则：sign=HMAC-SHA512(key1+value1+key2+value2+secret)

    4)    所有参数的key按字母升序排列，为避免排序问题，key只能使用小写字母及"_"，并且"_"的排序在“z”之前，“”的排序"_"在“_”之前，生成sign时，需先按key排序后，按上述方法加密，同时替换掉所有空格

4. &nbsp;&nbsp; 返回值结构外层固定{“code”:0,"msg":"suc","data":“”}

    1)    code:0为成功，大于0时，可以参考msg返回

    2)    msg:返回错误信息

    3)    data:有三种返回值，“”、{}、[]，需要根据接口返回值解析


#### 2. 通用返回码

注：100001-110000，系统错误保留段

100001：系统异常

100002：系统升级，暂停服务

100003：请求非法

