loxia like 防止 sql 注入
======

# 0. loxia 简介:

loxia https://github.com/benjaliu/loxia2-repo/tree/master/releases/loxia2 是一款类似于 mybatis 的优秀持久层框架，支持定制化 SQL、存储过程以及高级映射。

loxia 避免了几乎所有的 JDBC 代码和手动设置参数以及获取结果集。

可以使用简单的 XML 或注解来配置和映射原生信息，将接口和 Java 的 POJOs(Plain Old Java Objects,普通的 Java对象)映射成数据库中的记录。

# 1. loxia like 背景

前些天, 雷哥找我咨询 like 避免 sql 注入的问题, 我提供了简单的思路


# 2.使用方式 -xml

```XML
<bean id="HypeRiskResult.findMaliciousMemberByEmail" class="loxia.dao.support.DynamicQueryHolder">
    <constructor-arg>
        <value>
			<![CDATA[  
				SELECT id as memberId FROM t_mem_member 
				WHERE login_email LIKE `:emailRex` 
             ]]>
        </value>
    </constructor-arg>
</bean>
```

# 3 java 调用

```JAVA
List<HypeRiskResultCommand> results = riskResultDao.findMaliciousMemberByEmail("%" + email.getRestrictions() + "%");
```

# 4 原理

`PreparedStatement` 使用like  https://blog.csdn.net/wangcunhuazi/article/details/47067389

在使用`PreparedStatement`进行模糊查询的时候废了一番周折，一般情况下我们进行精确查询，sql语句类似：`select * from table where name =?`，然后调用 `PreparedStatement` 的 setString 等方法给?指定值。

那么模糊查询的时候应该怎么写呢?

## 4.1 尝试1

先尝试了：`select * from customer where name like '%?%'` 

此时程序报错，因为 `?` 被包含在了单引号中，`PreparedStatement` 并不视它为一个参数。

## 4.2 尝试2

发现可以这样写 `select * from table where name like ?`  但是在指定参数的时候把 `?` 指定为 `”%”+name+”%”` ，name是指定的查询条件, 这样就OK了。

一般情况下，我总是潜意识的认定了 `?` 就是取代所指定的参数，

但是实际上我们可以对指定的参数进行了一定的包装之后再传给`?`，比如这里我们在参数的前后都加了一个`%`，然后再传给?   

```JAVA
String expr = "select * from table where url like ?";
pstmt = con.prepareStatement(expr);

String a="a";
pstmt.setString(1, "%"+a+"%");//自动添加单引号 （包装后的参数）
pstmt.execute();

System.out.println(pstmt.toString());//打印sql
//会默认生成sql： select * from  table where url like '%http%'
```


# :cyclone: feilong 即时交流

|QQ 群 `243306798`
|:---------
|![](http://i.imgur.com/cIfglCa.png)

# :panda_face: About

如果您对本项目有任何建议和批评,可以使用下面的联系方式：

* iteye博客:http://feitianbenyue.iteye.com/
