feilong unex orderdesc
======

## 1. 普通做法,properties 全局配置

在 provider-unex.properties 中 

```properties
unex.orderDesc=Reebok香港官方網上商店商品
```

示例:

![1](image/pay/orderdesc/1.png "1")


## 2. 使用 com.feilong.netpay.handler.gotopay.GotopayRequest.setTradeDescription(String) 方法

示例:

```JAVA

GotopayRequest gotopayRequest = new DefaultGotopayRequest();

...
gotopayRequest.setTradeDescription("feilong商城");
...

```

注意: 这种做法 优先级 高于 第一种





# :cyclone: feilong 即时交流

|QQ 群 `243306798`
|:---------
|![](http://i.imgur.com/cIfglCa.png)

# :panda_face: About

如果您对本项目有任何建议和批评,可以使用下面的联系方式：

* iteye博客:http://feitianbenyue.iteye.com/
