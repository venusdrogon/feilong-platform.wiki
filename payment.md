支付
======

# 1.简介:

# 2. 小技巧:

参数可配置

多线程


## 2.1 关于配置文件 spring-pay-advanceProvider.xml 配置文件

默认 读取的是 `config/payment/alipay/advanceProvider-alipay.properties`

```xml
<util:properties id="p_AlipayAdvance" local-override="true" location="classpath:config/payment/alipay/advanceProvider-alipay.properties"></util:properties>
```

问题来了, 如果现在的项目中已经有了支付的配置文件, 但是路径在其他目录, 比如 

```XML
<encryption:encryptable-properties
    id="alipay" encryptor="configurationEncryptor" location="classpath:config/alipay.properties" />

```

内部有参数值 加密处理, 以及可能存储在 运维组,  如果依然再使用 `config/payment/alipay/advanceProvider-alipay.properties` 路径,会出现两套

解决方案:

1. **plan A(不推荐):**  加载 新建 `spring-pay-advanceProvider-nebula.xml` 

然后 将 import 从
```XML
<import resource="classpath*:spring/payment/**/advanceProvider-**.xml" />
```

  修改成
  
```XML
<import resource="classpath*:spring/payment/**/advanceProvider-**-nebula.xml" />
```


2. **plan B(推荐):**  首先 修改 `spring-pay-advanceProvider.xml`

```XML
	<!-- <util:properties id="p_AlipayAdvance" local-override="true" location="classpath:config/payment/alipay/advanceProvider-alipay.properties"></util:properties> -->
	<!-- 支持项目组重新 -->
	<bean id="p_AlipayAdvance" class="org.springframework.beans.factory.config.PropertiesFactoryBean">
		<property name="ignoreResourceNotFound" value="true" />
		<property name="locations">
			<list>
				<value>classpath:config/payment/alipay/advanceProvider-alipay.properties</value>
			</list>
		</property>
	</bean>
```

**其次** ,  项目中, 重写 p_AlipayAdvance,使用自己项目中的规则

```XML
    <!--********************* 有新的支付方式 ,请在下面扩展配置**************** -->
    <import resource="classpath*:spring/payment/**/advanceProvider-**.xml" />

    <util:properties id="p_AlipayAdvance" local-override="true">
        <prop key="partner">#{alipay['param.partner']}</prop>
        <prop key="key">#{alipay['param.key']}</prop>
        <prop key="gateway">#{alipay['payment_gateway']}</prop>
        <prop key="_input_charset">UTF-8</prop>
        <prop key="service.close_trade">close_trade</prop>
        <prop key="service.single_trade_query">single_trade_query</prop>
    </util:properties>
```

注意 : spring 3 系列,  util:properties 中不支持 `ignore-resource-not-found` 参数

```XML
<util:properties id="p_AlipayAdvanceNotExist" local-override="true" location="classpath:test1.properties" ignore-resource-not-found="true"/>

```

报错

```XML
Caused by: org.xml.sax.SAXParseException; lineNumber: 13; columnNumber: 138; cvc-complex-type.3.2.2: 元素 'util:properties' 中不允许出现属性 'ignore-resource-not-found'。
	at com.sun.org.apache.xerces.internal.util.ErrorHandlerWrapper.createSAXParseException(ErrorHandlerWrapper.java:198)
	at com.sun.org.apache.xerces.internal.util.ErrorHandlerWrapper.error(ErrorHandlerWrapper.java:134)
	at com.sun.org.apache.xerces.internal.impl.XMLErrorReporter.reportError(XMLErrorReporter.java:437)
	at com.sun.org.apache.xerces.internal.impl.XMLErrorReporter.reportError(XMLErrorReporter.java:368)
	at com.sun.org.apache.xerces.internal.impl.XMLErrorReporter.reportError(XMLErrorReporter.java:325)
	at com.sun.org.apache.xerces.internal.impl.xs.XMLSchemaValidator$XSIErrorReporter.reportError(XMLSchemaValidator.java:458)
	at com.sun.org.apache.xerces.internal.impl.xs.XMLSchemaValidator.report
```

他的  PropertiesBeanDefinitionParser 实现


```JAVA


private static class PropertiesBeanDefinitionParser extends AbstractSimpleBeanDefinitionParser {

    @Override
    protected Class getBeanClass(Element element) {
        return PropertiesFactoryBean.class;
    }

    @Override
    protected boolean isEligibleAttribute(String attributeName) {
        return super.isEligibleAttribute(attributeName) && !SCOPE_ATTRIBUTE.equals(attributeName);
    }

    @Override
    protected void doParse(Element element, ParserContext parserContext, BeanDefinitionBuilder builder) {
        super.doParse(element, parserContext, builder);
        Properties parsedProps = parserContext.getDelegate().parsePropsElement(element);
        builder.addPropertyValue("properties", parsedProps);
        String scope = element.getAttribute(SCOPE_ATTRIBUTE);
        if (StringUtils.hasLength(scope)) {
            builder.setScope(scope);
        }
    }
}

```


而 spring 4 是支持的 

他的实现 


```JAVA
private static class PropertiesBeanDefinitionParser extends AbstractSingleBeanDefinitionParser {

    @Override
    protected Class<?> getBeanClass(Element element) {
        return PropertiesFactoryBean.class;
    }

    @Override
    protected void doParse(Element element, ParserContext parserContext, BeanDefinitionBuilder builder) {
        Properties parsedProps = parserContext.getDelegate().parsePropsElement(element);
        builder.addPropertyValue("properties", parsedProps);

        String location = element.getAttribute("location");
        if (StringUtils.hasLength(location)) {
            location = parserContext.getReaderContext().getEnvironment().resolvePlaceholders(location);
            String[] locations = StringUtils.commaDelimitedListToStringArray(location);
            builder.addPropertyValue("locations", locations);
        }

        builder.addPropertyValue("ignoreResourceNotFound",
                Boolean.valueOf(element.getAttribute("ignore-resource-not-found")));

        builder.addPropertyValue("localOverride",
                Boolean.valueOf(element.getAttribute("local-override")));

        String scope = element.getAttribute(SCOPE_ATTRIBUTE);
        if (StringUtils.hasLength(scope)) {
            builder.setScope(scope);
        }
    }
}

```




# :cyclone: feilong 即时交流

|QQ 群 `243306798`
|:---------
|![](http://i.imgur.com/cIfglCa.png)

# :panda_face: About

如果您对本项目有任何建议和批评,可以使用下面的联系方式：

* iteye博客:http://feitianbenyue.iteye.com/
