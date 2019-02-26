## <center>GOAi API 接口文档 V0.1.0</center>
### 文档声明
 - 接口名称：GOAi开放接口
 - 版本：V0.1.0
 - 接口用途：量化策略通过调用GOAI接口，访问各个不同交易所
 - 是否申请白名单：否
 - 协议：HTTP/websocket
 - 支持接入语言：JAVA
 - 编码：UTF-8
 - 特殊说明：时间戳单位，除了Kline类的time是秒单位，其余为毫秒单位。

### Http接口说明
### <a name="getTicker">getTicker：获取市场心跳</a>
> ##### 函数原型
 - Ticker getTicker();
 - Ticker getTicker(boolean latest);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
latest|boolean|true->获取最新的ticker，有访问过频问题 false->允许不是最新的，3秒
##### 返回参数
字段类型|说明
---|---
Ticker|市场心跳

### <a name="getKlines">getKlines：获取k线</a>
> ##### 函数原型
 - Klines getKlines(); (默认1分钟k线)
 - Klines getKlines(Period period);
 - Klines getKlines(boolean latest);
 - Klines getKlines(Period period, boolean latest);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
period|Period|周期
latest|boolean|true->获取最新的Klines，有访问过频问题 false->允许不是最新的
##### 返回参数
字段类型|说明
---|---
Klines|k线类

### <a name="getDepth">getDepth：获取深度</a>
> ##### 函数原型
 - Depth getDepth();
 - Depth getDepth(boolean latest);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
latest|boolean|true->获取最新的Depth，有访问过频问题 false->允许不是最新的
##### 返回参数
字段类型|说明
---|---
Depth|深度

### <a name="getTrades">getTrades：获取成交记录</a>
> ##### 函数原型
 - Trades getTrades();
 - Trades getTrades(boolean latest);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
latest|boolean|true->获取最新的Trades，有访问过频问题 false->允许不是最新的
##### 返回参数
字段类型|说明
---|---
Trades|成交记录列表

### <a name="getBalances">getBalances：获取账户所有余额</a>
> ##### 函数原型
 - Balances getBalances();
##### 请求参数
 无
##### 返回参数
字段类型|说明
---|---
Balances|账户下所有币余额信息

### <a name="getAccount">getAccount：获取某个币对账户信息</a>
> ##### 函数原型
 - Account getAccount();
 - Account getAccount(boolean latest);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
latest|boolean|true->获取最新的getAccount，有访问过频问题 false->允许不是最新的
##### 返回参数
字段类型|说明
---|---
Account|某个币对账户信息类

> - <a href="#getPrecisions">getPrecisions：获取所有币对精度信息</a>
### <a name="getPrecisions">getPrecisions：获取所有币对精度信息</a>
> ##### 函数原型
 - Precisions getPrecisions();
##### 请求参数
 无
##### 返回参数
字段类型|说明
---|---
getPrecisions|币对账户信息列表

### <a name="getPrecision">getPrecision：获取币对精度信息</a>
##### 函数原型
 - Precision getPrecision();
##### 请求参数
 无
##### 返回参数
字段类型|说明
---|---
Precision|币对账户信息类

### <a name="buyLimit">buyLimit：限价买</a>
##### 说明：自动结算精度，价格向下截断，数量向下截断
> ##### 函数原型
 - String buyLimit(BigDecimal price, BigDecimal amount);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
price|BigDecimal|订单价格
amount|BigDecimal|订单数量
##### 返回参数
字段类型|说明
---|---
String|订单id

### <a name="sellLimit">sellLimit：限价卖</a>
##### 说明：自动结算精度，价格向上截断，数量向上截断
> ##### 函数原型
 - String sellLimit(BigDecimal price, BigDecimal amount);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
price|BigDecimal|订单价格
amount|BigDecimal|订单数量
##### 返回参数
字段类型|说明
---|---
String|订单id

### <a name="multiBuy">multiBuy：多买</a>
> ##### 函数原型
 - List<String> multiBuy(List<Row> bids);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
bids|List<Row>|批量下单row
##### 返回参数
字段类型|说明
---|---
List<String>|批量订单id

### <a name="multiSell">multiSell：多卖</a>
> ##### 函数原型
 - List<String> multiSell(List<Row> asks);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
asks|List<Row>|批量下单row
##### 返回参数
字段类型|说明
---|---
List<String>|批量订单id

### <a name="buyMarket">buyMarket：市价买</a>
##### 说明：自动结算精度，价格向下截断
> ##### 函数原型
 - String buyMarket(BigDecimal quote);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
quote|BigDecimal|订单总价
##### 返回参数
字段类型|说明
---|---
String|订单id

### <a name="sellMarket">sellMarket：市价卖</a>
##### 说明：自动结算精度，数量向上截断
> ##### 函数原型
 - String sellMarket(BigDecimal base);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
base|BigDecimal|订单数量
##### 返回参数
字段类型|说明
---|---
String|订单id

### <a name="cancelOrder">cancelOrder：取消指定订单</a>
> ##### 函数原型
 - boolean cancelOrder(String id);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
id|BigDecimal|订单id
##### 返回参数
字段类型|说明
---|---
boolean|取消是否成功

### <a name="cancelOrders">cancelOrders：取消多个订单</a>
> ##### 函数原型
 - List<String> cancelOrders(List<String> ids);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
ids|List<String>|订单id列表
##### 返回参数
字段类型|说明
---|---
List<String>|成功取消的订单id列表

### <a name="getOrders">getOrders：获取活跃订单</a>
> ##### 函数原型
 - Orders getOrders();
##### 请求参数
 无
##### 返回参数
字段类型|说明
---|---
Orders|活跃订单列表

### <a name="getHistoryOrders">getHistoryOrders：获取历史订单</a>
> ##### 函数原型
 - Orders getHistoryOrders();
##### 请求参数
 无
##### 返回参数
字段类型|说明
---|---
Orders|历史订单

### <a name="getOrder">getOrder：获取指定订单</a>
> ##### 函数原型
 - Order getOrder(String id);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
id|BigDecimal|订单id
##### 返回参数
字段类型|说明
---|---
Orders|订单

### <a name="getOrderDetails">getOrderDetails：获取订单成交明细</a>
> ##### 函数原型
 - OrderDetails getOrderDetails(String id);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
id|BigDecimal|订单id
##### 返回参数
字段类型|说明
---|---
OrderDetails|多个订单成交明细记录

### websocket接口说明
### <a name="onTicker">onTicker：获取市场心跳</a>
##### 说明：重写该方法，可自动对e进行主动推送Ticker
##### 函数原型
> - protected void onTicker(Ticker ticker);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
ticker|Ticker|市场心跳
##### 实例
```
    @Override
    protected void onTicker(Ticker ticker) {
        log.info("{} onTicker --> ticker last: {}", id, exist(ticker) ? ticker.getLast() : null);
    }
```

### <a name="onKlines">onKlines：获取k线</a>
##### 说明：重写该方法，可自动对e进行主动推送Klines
##### 函数原型
> - protected void onKlines(Klines Klines);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
Klines|Klines|k线

### <a name="onDepth">onDepth：获取盘口深度</a>
##### 说明：重写该方法，可自动对e进行主动推送Depth
##### 函数原型
> - protected void onDepth(Depth depth);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
depth|Depth|深度

### <a name="onTrades">onTrades：获取成交订单信息</a>
##### 说明：重写该方法，可自动对e进行主动推送Trades
##### 函数原型
> - protected void onTrades(Trades trades);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
trades|Trades|成交订单列表

### <a name="onAccount">onAccount：获取币对余额</a>
##### 说明：重写该方法，可自动对e进行主动推送币对余额
##### 函数原型
> - protected void onAccount(Account account);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
account|Account|币对余额

### <a name="onOrders">onOrders：获取订单信息</a>
##### 说明：重写该方法，可自动对e进行主动推送Orders
##### 函数原型
> - protected void onOrders(Orders orders);
##### 请求参数
字段名|字段类型|说明
---|:--:|---
orders|Orders |订单列表







### 类型说明
### <a name="Ticker">Ticker：市场心跳类</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
time|Long|时间戳
open|BigDecimal|开盘价
high|BigDecimal|最高价
low|BigDecimal|最低价
last|BigDecimal|收盘价
volume|BigDecimal|交易量


### <a name="Kline">Kline：K线类</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
time|Long|时间戳(秒)
open|BigDecimal|开盘价
high|BigDecimal|最高价
low|BigDecimal|最低价
close|BigDecimal|收盘价
volume|BigDecimal|交易量
### <a name="Depth">Depth：深度类</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
time|Long|时间戳
asks|Rows|卖盘数据，由低到高
bids|Rows|买盘数据，由高到低

### <a name="Trade">Trade：成交订单类</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
time|Long|时间戳
id|String|交易id
side|Side|方向
price|BigDecimal|价格
amount|BigDecimal|数量

### <a name="Balance">Balance：某个币余额类</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
Currency|String|币的名称：BTC、USD等
free|BigDecimal|可用数量
used|BigDecimal|冻结数量

### <a name="Acquote">Acquote：某个币对账户信息类</a>
字段名|字段类型|说明
---|:--:|---
time|Long|时间戳
base|Balance|目标货币 BTC_USD 中的 BTC余额
quote|Balance|目标货币 BTC_USD 中的 USD余额

### <a name="Precision">Precision：币对账户信息类</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
time|Long|时间戳
base|BigDecimal|交易时币精度，amount
quote|BigDecimal|计价货币精度
baseStep|BigDecimal|最小币步长
quoteStep|BigDecimal|最小价格步长
minBase|BigDecimal|最小买卖数量
minquote|BigDecimal|最小买价格
maxBase|BigDecimal|最大买卖数量
maxquote|BigDecimal|最大买价格

### <a name="Order">Order：订单</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
time|Long|时间戳
id|String|订单id
side|Side|买卖方向
type|Type|订单类型
state|State|订单状态
price|BigDecimal|下单价格
amount|BigDecimal|下单数量
deal|BigDecimal|成交数量
average|BigDecimal|成交均价

### <a name="OrderDetail">OrderDetail：订单的一条成交明细记录类</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
time|Long|时间戳
orderId|String|订单id
detailId|String|成交明细id
price|BigDecimal|成交价格
amount|BigDecimal|成交数量
fee|BigDecimal|手续费
feeCurrency|String|手续费货币
side|Side|买卖方向

### <a name="Row">Row：档位类</a>
字段名|字段类型|说明
---|:--:|---
data|String|交易所返回的原始数据, 防止有些用户需要一些特殊的数据
price|BigDecimal|成交价格
amount|BigDecimal|成交数量


### <a name="Period">Period：k线周期枚举类</a>
```
public enum Period {
    // 1分钟
    MIN1    (60),
    // 3分钟
    MIN3    (60 * 3),
    // 5分钟
    MIN5    (60 * 5),
    // 15分钟
    MIN15   (60 * 15),
    // 30分钟
    MIN30   (60 * 30),
    // 1小时
    HOUR1   (60 * 60),
    // 2小时
    HOUR2   (60 * 60 * 2),
    // 3小时
    HOUR3   (60 * 60 * 3),
    // 4小时
    HOUR4   (60 * 60 * 4),
    // 6小时
    HOUR6   (60 * 60 * 6),
    // 12小时
    HOUR12  (60 * 60 * 12),
    // 1天
    DAY1    (60 * 60 * 24),
    // 3天
    DAY3    (60 * 60 * 24 * 3),
    // 1周
    WEEK1   (60 * 60 * 24 * 7),
    // 2周
    WEEK2   (60 * 60 * 24 * 14),
    // 1月
    MONTH1  (60 * 60 * 24 * 30);
}
```

### <a name="Side">Side：买卖方向枚举类</a>
```
public enum Side {
    // 买
    BUY,
    // 卖
    SELL,
}
```

### <a name="Type">Type：订单类型枚举类</a>
```
public enum Type {
    // 限价单
    LIMIT,
    // 市价单
    MARKET,
    // FOK
    FILL_OR_KILL,
    // IOC
    IMMEDIATE_OR_CANCEL,
}
```

### <a name="State">State：订单状态枚举类</a>
```
public enum State {
    // 已提交
    SUBMIT,
    // 已成交
    FILLED,
    // 已取消
    CANCEL,
    // 部分成交
    PARTIAL,
    // 部分成交后取消
    UNDONE,
}
```
