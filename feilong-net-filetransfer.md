Reduce development, Release ideas (减少开发,释放思想)

[![License](http://img.shields.io/:license-apache-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0.html)

            .--.
           /    \
          ## a  a
          (   '._)
           |'-- |
         _.\___/_    __feilong__
       ."\> \Y/|<'.  '._.-'
      /  \ \_\/ /  '-' /
      | --'\_/|/ |   _/
      |___.-' |  |`'`
        |     |  |
        |    / './
       /__./` | |
          \   | |
           \  | |
           ;  | |
           /  | |
          |___\_.\_
          `-"--'---'

#Welcome to feilong-net-filetransfer

`文件传输工具类`

# 简介:

1. 文件传输 是开发中常见的功能,使用 feilong-net-filetransfer 可以大幅度减少开发工作量

# Maven使用配置

```XML

	<project>
	
		....
		<properties>
			<version.feilong-platform>1.7.0</version.feilong-platform>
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
				<groupId>com.feilong.platform.tools</groupId>
				<artifactId>feilong-net-filetransfer</artifactId>
				<version>${version.feilong-platform}</version>
			</dependency>
			....
		</dependencies>
		....
	</project>
```

# SFTP 篇 
		
1.引入 spring-fileTransfer.xml

```XML
		
		<util:properties id="p_ftp" location="classpath:config/fileTransfer-ftp.properties"></util:properties>
		<util:properties id="p_sftp" location="classpath:config/fileTransfer-sftp.properties"></util:properties>
		 
		<util:properties id="p_sftp-sshConfig" location="classpath:config/fileTransfer-sftp-sshConfig.properties"></util:properties>
		 
		<!-- ftp -->
		<bean id="nikeFTPFileTransfer" class="com.feilong.tools.net.filetransfer.FTPFileTransfer">
			<property name="hostName" value="#{p_ftp['fileTransfer.ftp.hostName']}" />
			<property name="userName" value="#{p_ftp['fileTransfer.ftp.userName']}" />
			<property name="password">
				<value><![CDATA[#{p_ftp['fileTransfer.ftp.password']}]]></value>
			</property>
			<property name="ftpClient">
				<!-- FTPClient -->
				<bean class="org.apache.commons.net.ftp.FTPClient">
					<property name="controlEncoding" value="#{p_ftp['fileTransfer.ftp.FTPClient.controlEncoding']}" />
					<property name="defaultPort" value="#{p_ftp['fileTransfer.ftp.FTPClient.defaultPort']}" />
					<property name="dataTimeout" value="#{p_ftp['fileTransfer.ftp.FTPClient.dataTimeout']}" />
				</bean>
			</property>
		</bean>
		 
		<!-- sftp -->
		<bean id="sftpUtil" class="com.feilong.tools.net.filetransfer.SFTPFileTransfer">
			<property name="hostName" value="#{p_sftp['fileTransfer.sftp.hostName']}" />
			<property name="userName" value="#{p_sftp['fileTransfer.sftp.userName']}" />
			<property name="password">
				<value><![CDATA[#{p_sftp['fileTransfer.sftp.password']}]]></value>
			</property>
			<property name="port" value="#{p_sftp['fileTransfer.sftp.port']}" />
			<property name="connectTimeout" value="#{p_sftp['fileTransfer.sftp.connectTimeout']}" />
		 
			<property name="sshConfig" ref="p_sftp-sshConfig" />
		</bean>
```		  
定义好 ftp功能, sftp功能
		
		
3.设置 参数配置properties
			
fileTransfer-ftp.properties  (用于ftp)
			
```JAVA		
	
	fileTransfer.ftp.hostName=********
	fileTransfer.ftp.userName=********
	fileTransfer.ftp.password=********
	 
	#可以解决 FTPClient的listNames方法得到当前目录下所有文件的列表.  中文文件名是乱码. 
	fileTransfer.ftp.FTPClient.controlEncoding=gbk
	fileTransfer.ftp.FTPClient.defaultPort=21
	fileTransfer.ftp.FTPClient.dataTimeout=120000
```
			 
fileTransfer-sftp.properties   (用于sftp)
		
```JAVA	

	fileTransfer.sftp.hostName=*******
	fileTransfer.sftp.userName=*******
	fileTransfer.sftp.password=*******
	 
	fileTransfer.sftp.port=22
	 
	#默认0 
	fileTransfer.sftp.connectTimeout=0
	
	fileTransfer-sftp-sshConfig.properties  (sftp 可以配置session 参数信息)
	
	StrictHostKeyChecking=no
```
			
4.需要使用文件传输的 manager类 上 引用 spring bean
		
使用 @Qualifier来精确指定bean
		
```JAVA

	@Autowired
	@Qualifier("sftpUtil")  //  @Qualifier("nikeFTPFileTransfer")
	private FileTransfer        fileTransfer;
```
		
5.这样,就可以调用方法了(见上文中的特点部分)
以后 如果需要 ftp 切换到 sftp,仅需要更换 @Qualifier 值以及目录参数 就可以了 


#说明

1. 基于`Apache2` 协议,您可以下载代码用于闭源项目,但每个修改的过的文件必须放置版权说明;
1. 基于`maven3.3`构建;


# About

如果您对feilong core 有任何建议和批评,可以使用下面的联系方式：

* iteye博客:http://feitianbenyue.iteye.com/