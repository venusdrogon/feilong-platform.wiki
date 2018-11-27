Welcome to feilong-json-jsonlib
======

`基于jsonlib 的json 工具类`

[![License](http://img.shields.io/:license-apache-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0.html)
![JDK 1.7](https://img.shields.io/badge/JDK-1.7-green.svg "JDK 1.7")
[![jar size 19K](https://img.shields.io/badge/size-19K-green.svg "size 19K")](https://github.com/venusdrogon/feilong-platform/tree/repository/com/feilong/platform/tools/feilong-json-jsonlib/1.10.1)


# 1.简介:

json的处理,是开发中常见的功能,经常会接到需求,

> 日志输出下这个对象
> 这个json字符串转成map

市面上流传的工具类,**有以下缺点:**

1.  功能不全,比如bean 格式化成 json,需要排除掉某些属性

而 `feilong-json-jsonlib` 避免了这些

# 2.`feilong-json-jsonlib` 特点:

1. 支持常用功能,API简单易懂

# 3.:dragon: Maven使用配置

`feilong-json-jsonlib` jar你可以在 [仓库](https://github.com/venusdrogon/feilong-platform/tree/repository/com/feilong/json/feilong-json-jsonlib "仓库") 浏览

如果你使用 `maven`, 您可以通过以下方式来配置 `pom.xml`:

```XML

<project>

	....
	<properties>
		<version.feilong-platform>1.12.10</version.feilong-platform>
		....
	</properties>

	....
	<repositories>
		<repository>
			<id>feilong-repository</id>
			<url>https://raw.github.com/venusdrogon/feilong-platform/repository</url>
		</repository>
	</repositories>

	....
	<dependencies>
		....
		<dependency>
			<groupId>com.feilong.json</groupId>
			<artifactId>feilong-json-jsonlib</artifactId>
			<version>${version.feilong-platform}</version>
		</dependency>
		....
	</dependencies>
	....
</project>
```


此外强烈建议你使用 feilong 工具类全家桶(含IO操作,Net操作,Json,XML,自定义标签等等工具类)


```XML
<project>

	....
	<properties>
		<version.feilong-platform>1.12.10</version.feilong-platform>
		....
	</properties>

	....
	<repositories>
		<repository>
			<id>feilong-repository</id>
			<url>https://raw.github.com/venusdrogon/feilong-platform/repository</url>
		</repository>
	</repositories>

	....
	<dependencies>
		....
		<dependency>
			<groupId>com.feilong.platform</groupId>
			<artifactId>feilong-util-all</artifactId>
			<version>${version.feilong-platform}</version>
		</dependency>
		....
	</dependencies>
	....
</project>
```


# 4 关于 JsonUtil api

该接口,提供以下方法

![open](http://venusdrogon.github.io/feilong-platform/mysource/jsonlib/api.png)


# 5.`JsonUtil` 使用篇


# 10. 参考

* http://baike.baidu.com/view/65352.htm

# :cyclone: feilong 即时交流

|QQ 群 `243306798`
|:---------
|![](http://i.imgur.com/cIfglCa.png)

# :panda_face: About

如果您对本项目有任何建议和批评,可以使用下面的联系方式：

* iteye博客:http://feitianbenyue.iteye.com/
