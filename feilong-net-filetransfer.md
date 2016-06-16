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

文件传输 是开发中常见的功能,使用 `feilong-net-filetransfer` 可以大幅度减少开发工作量

市面上流传的工具类,有以下缺点:

1.  比较分散孤立(即独立封装ftp 独立封装sftp 两者没有任何关系)
1.  参数硬编码在java 类里面
 
基于上面缺点,不利于做ftp 和sftp 的快速切换,以及修改参数配置

最近xxx项目就有需求,原来传递数据使用的 ftp,现在需要改成sftp,两者区别还是蛮大的


# 飞龙文件传输特点:
 
1.	支持`spring DI` 配置参数
 
2.	完备详细的log输出

	![open](http://venusdrogon.github.io/feilong-platform/mysource/filetransfer/log.png) 

 
3.	支持常用功能,API简单易懂
 
	**3.1 	上传** 
	*   单个文件上传 
	*   整个文件夹上传 
	*   多个不定路径文件上传 
	*   多个不定路径文件夹上传 
	
		```JAVA
		
			   /**
			     * 传送单个文件.
			     */
			    @Override
			    @Test
			    public void upload() throws Exception{
			        String singleLocalFileFullPath = "E:\\1.txt";
			        fileTransfer.upload(remoteDirectory, singleLocalFileFullPath);
			    }
			
			    /**
			     * 传送文件夹.
			     */
			    @Override
			    @Test
			    public void uploadDir() throws Exception{
			        String singleLocalFileFullPath = "F:\\2013-12-04-1938";
			        fileTransfer.upload(remoteDirectory, singleLocalFileFullPath);
			    }
			
			    /**
			     * 批量传文件.
			     */
			    @Override
			    @Test
			    public void uploadDirs() throws Exception{
			        String[] batchLocalFileFullPaths = { "E:\\test", "E:\\1.jpg" };
			        fileTransfer.upload(remoteDirectory, batchLocalFileFullPaths);
			
			        String singleLocalFileFullPath = "E:\\config.jsp";
			        fileTransfer.upload(remoteDirectory, singleLocalFileFullPath);
			    }
		
		```
 
	**3.2	下载**  
	*   单个文件下载 
	*   整个文件夹下载 
	*   多个不定路径文件下载 
	*   多个不定路径文件夹下载 
	
		```JAVA
		
		    /**
		     * 下载单个文件
		     */
		    @Override
		    @Test
		    public void downloadFile() throws Exception{
		        String remotePath = "/webstore/InlineSales_Test/nikestore_china_cancel20130103.csv";
		        String localAbsoluteDirectoryPath = "E:\\test\\1";
		        fileTransfer.download(remotePath, localAbsoluteDirectoryPath);
		    }
		
		    /**
		     * 下载整个目录
		     */
		    @Override
		    @Test
		    public void downloadDir() throws Exception{
		        String remotePath = "/webstore/InlineSales_Test/2011-07-05";
		        String localAbsoluteDirectoryPath = "E:\\test\\1";
		        fileTransfer.download(remotePath, localAbsoluteDirectoryPath);
		    }
		
		```
 
	**3.3	删除(注:不支持删除  / 根路径)** 
	*   单个文件删除 
	*   整个文件夹删除 
	*   多个不定路径文件删除 
	*   多个不定路径文件夹删除 
	
		```JAVA
		
		    /**
		     * 删除单个文件
		     */
		    @Override
		    @Test
		    public void delete() throws Exception{
		        String remoteAbsolutePath = "/webstore/InlineSales_Test/2011-07-05/1.jpg";
		        fileTransfer.delete(remoteAbsolutePath);
		    }
		
		    /**
		     * 删除整个目录
		     */
		    @Override
		    @Test
		    public void deleteDir() throws Exception{
		        String remoteAbsolutePath = "/webstore/InlineSales_Test/2011-07-05/test";
		        fileTransfer.delete(remoteAbsolutePath);
		    }
		
		```
	
4.	快速切换 ftp和sftp模式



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

## 1.step1.首先我们准备参数配置文件
			
**fileTransfer-sftp.properties**    (用于sftp)
		
```JAVA	

	fileTransfer.sftp.hostName=*******
	fileTransfer.sftp.userName=*******
	fileTransfer.sftp.password=*******
	 
	fileTransfer.sftp.port=22
	 
	#默认0 
	fileTransfer.sftp.sessionTimeout=0

```

**fileTransfer-sftp-sshConfig.properties**   (sftp 可以配置session 参数信息)

```JAVA	

	StrictHostKeyChecking=no
```

		
## 2.step2, 我们准备spring-fileTransfer.xml

注意:需要自行处理文件分`不同环境`的问题

```XML
		
		<util:properties id="p_sftp" location="classpath:config/fileTransfer-sftp.properties"></util:properties>
		 
		<util:properties id="p_sftp-sshConfig" location="classpath:config/fileTransfer-sftp-sshConfig.properties"></util:properties>
		 
		<!-- sftp -->
		<bean id="sftpFileTransfer" class="com.feilong.tools.net.filetransfer.SFTPFileTransfer">
			<property name="hostName" value="#{p_sftp['fileTransfer.sftp.hostName']}" />
			<property name="userName" value="#{p_sftp['fileTransfer.sftp.userName']}" />
			<property name="password">
				<value><![CDATA[#{p_sftp['fileTransfer.sftp.password']}]]></value>
			</property>
			<property name="port" value="#{p_sftp['fileTransfer.sftp.port']}" />
			<property name="sessionTimeout" value="#{p_sftp['fileTransfer.sftp.sessionTimeout']}" />
		 
			<property name="sshConfig" ref="p_sftp-sshConfig" />
		</bean>
```		  
		
## 3.step3.需要使用文件传输的manager类上注入bean
		
使用 `@Qualifier`来精确指定bean
		
```JAVA

	@Autowired
	@Qualifier("sftpFileTransfer") 
	private FileTransfer        fileTransfer;
```
		
## 4.step4 这样就可以调用方法了
以后如果需要 ftp 切换到 sftp,仅需要更换 `@Qualifier` 值以及`目录参数` 就可以了 


# FTP 篇 

FTP(File Transfer Protocol, FTP)是TCP/IP网络上两台计算机传送文件的协议,FTP是在TCP/IP网络和INTERNET上最早使用的协议之一,它属于网络协议组的应用层.

## 1.step1.首先我们准备参数配置文件
			
**fileTransfer-ftp.properties**  (用于ftp)
			
```JAVA		
	
	fileTransfer.ftp.hostName=********
	fileTransfer.ftp.userName=********
	fileTransfer.ftp.password=********
	 
	#可以解决 FTPClient的listNames方法得到当前目录下所有文件的列表. 中文文件名是乱码. 
	fileTransfer.ftp.FTPClient.controlEncoding=gbk
	fileTransfer.ftp.FTPClient.defaultPort=21
	fileTransfer.ftp.FTPClient.dataTimeout=120000
```
		
## 2.step2, 我们准备spring-fileTransfer.xml

注意:需要自行处理文件分`不同环境`的问题

```XML
		
		<util:properties id="p_ftp" location="classpath:config/fileTransfer-ftp.properties"></util:properties>
		 
		<!-- ftp -->
		<bean id="ftpFileTransfer" class="com.feilong.tools.net.filetransfer.FTPFileTransfer">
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
		 
```		  
		
## 3.step3.需要使用文件传输的manager类上注入bean
		
使用 `@Qualifier`来精确指定bean
		
```JAVA

	@Autowired
	@Qualifier("ftpFileTransfer")
	private FileTransfer        fileTransfer;
```
		
## 4.step4 这样就可以调用方法了
以后如果需要 ftp 切换到 sftp,仅需要更换 `@Qualifier` 值以及`目录参数` 就可以了 

# about FileTransfer

该接口,提供四个方法

![open](http://venusdrogon.github.io/feilong-platform/mysource/filetransfer/FileTransfer.png) 

具体可以参见 类的 javadoc

#说明

1. 基于`Apache2` 协议,您可以下载代码用于闭源项目,但每个修改的过的文件必须放置版权说明;
1. 基于`maven3.3`构建;


# About

如果您对feilong core 有任何建议和批评,可以使用下面的联系方式：

* iteye博客:http://feitianbenyue.iteye.com/