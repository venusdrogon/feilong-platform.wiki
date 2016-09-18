Reduce development, Release ideas (减少开发,释放思想)

[![License](http://img.shields.io/:license-apache-blue.svg)](http://www.apache.org/licenses/LICENSE-2.0.html)
![build](https://img.shields.io/jenkins/s/https/jenkins.qa.ubuntu.com/precise-desktop-amd64_default.svg "build") 
![JDK 1.7](https://img.shields.io/badge/JDK-1.7-green.svg "JDK 1.7")
[![jar size 19K](https://img.shields.io/badge/size-19K-green.svg "size 19K")](https://github.com/venusdrogon/feilong-platform/tree/repository/com/feilong/platform/feilong-core/1.8.8)

#Welcome to feilong-net-filetransfer

`文件传输工具类`


# 简介:

文件传输 是开发中常见的功能,使用 `feilong-net-filetransfer` 可以大幅度减少开发工作量

市面上流传的工具类,有以下缺点:

1.  比较分散孤立(即独立封装ftp 独立封装sftp 两者没有任何关系)
2.  参数硬编码在java 类里面

基于上面缺点,不利于做ftp 和sftp 的快速切换,以及修改参数配置

最近xxx项目就有需求,原来传递数据使用的 ftp,现在需要改成sftp,两者区别还是蛮大的


# 飞龙文件传输特点:

1. 支持`spring DI` 配置参数

   2.完备详细的log输出

   ![open](http://venusdrogon.github.io/feilong-platform/mysource/filetransfer/log.png) 


1. 支持常用功能,API简单易懂

   **3.1 	上传** 
   *      单个文件上传 
   *      整个文件夹上传 
   *      多个不定路径文件上传 
   *      多个不定路径文件夹上传 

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

          **3.2下载**  
   *      单个文件下载 
   *      整个文件夹下载 
   *      多个不定路径文件下载 
   *      多个不定路径文件夹下载 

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

          **3.3删除(注:不支持删除  / 根路径)** 
   *      单个文件删除 
   *      整个文件夹删除 
   *      多个不定路径文件删除 
   *      多个不定路径文件夹删除 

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

   4.快速切换 ftp和sftp模式



# :dragon: Maven使用配置

feilong-net-filetransfer jar你可以在 [仓库](https://github.com/venusdrogon/feilong-platform/tree/repository/com/feilong/platform/tools/feilong-net-filetransfer "仓库") 浏览 

在maven `pom.xml` 中,您可以通过以下方式来配置:

```XML

	<project>
	
		....
		<properties>
			<version.feilong-platform>1.9.0</version.feilong-platform>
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
​		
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
	<bean id="sftpFileTransfer" class="com.feilong.tools.net.filetransfer.sftp.SFTPFileTransfer">
		<property name="sftpFileTransferConfig">
			<bean class="com.feilong.tools.net.filetransfer.sftp.SFTPFileTransferConfig">
				<property name="hostName" value="#{p_sftp['fileTransfer.sftp.hostName']}" />
				<property name="userName" value="#{p_sftp['fileTransfer.sftp.userName']}" />
				<property name="password">
					<value><![CDATA[#{p_sftp['fileTransfer.sftp.password']}]]></value>
				</property>
				<property name="port" value="#{p_sftp['fileTransfer.sftp.port']}" />
	
				<property name="sessionTimeout" value="#{p_sftp['fileTransfer.sftp.sessionTimeout']}" />
				<property name="sshConfig" ref="p_sftp-sshConfig" />
			</bean>
		</property>
	</bean>
```

## 3.step3.需要使用文件传输的manager类上注入bean

使用 `@Qualifier`来精确指定bean
​		
```JAVA

	@Autowired
	@Qualifier("sftpFileTransfer") 
	private FileTransfer        fileTransfer;
```

## 4.step4 这样就可以调用方法了

```JAVA

    private final String        remoteDirectory = "/home/feilong/test/20160616/201606160101";

    @Override
    @Test
    public void upload() throws Exception{
        String singleLocalFileFullPath = "E:\\1.txt";
        fileTransfer.upload(remoteDirectory, singleLocalFileFullPath);
    }

```


以后如果需要 ftp 切换到 sftp,仅需要更换 `@Qualifier` 值以及`目录参数` 就可以了 


# FTP 篇 

`FTP(File Transfer Protocol, FTP)`是TCP/IP网络上两台计算机传送文件的协议,FTP是在TCP/IP网络和INTERNET上最早使用的协议之一,它属于网络协议组的应用层.

## 1.step1.首先我们准备参数配置文件

**fileTransfer-ftp.properties**  (用于ftp)
​			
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
	<bean id="ftpFileTransfer" class="com.feilong.tools.net.filetransfer.ftp.FTPFileTransfer">
		<property name="ftpFileTransferConfig">
			<bean class="com.feilong.tools.net.filetransfer.ftp.FTPFileTransferConfig">
				<property name="hostName" value="#{p_ftp['ftpFileTransfer.ftp.hostName']}" />
				<property name="userName" value="#{p_ftp['ftpFileTransfer.ftp.userName']}" />
				<property name="password">
					<value><![CDATA[#{p_ftp['ftpFileTransfer.ftp.password']}]]></value>
				</property>
			</bean>
		</property>
	
		<property name="ftpClient">
			<!-- FTPClient -->
			<bean class="org.apache.commons.net.ftp.FTPClient">
				<property name="controlEncoding" value="#{p_ftp['ftpFileTransfer.ftp.FTPClient.controlEncoding']}" />
				<property name="defaultPort" value="#{p_ftp['ftpFileTransfer.ftp.FTPClient.defaultPort']}" />
				<property name="dataTimeout" value="#{p_ftp['ftpFileTransfer.ftp.FTPClient.dataTimeout']}" />
			</bean>
		</property>
	</bean>
		 
```

## 3.step3.需要使用文件传输的manager类上注入bean

使用 `@Qualifier`来精确指定bean
​		
```JAVA

	@Autowired
	@Qualifier("ftpFileTransfer")
	private FileTransfer        fileTransfer;
```

## 4.step4 这样就可以调用方法了

```JAVA

	@Override
	@Test
	public void deleteDirEmpty() throws Exception{
	    String remoteAbsolutePath = "/webstore/InlineSales_Test/a/";
	    fileTransfer.delete(remoteAbsolutePath);
	}
	
	@Override
	@Test
	public void deleteNotExist() throws Exception{
	    String remoteAbsolutePath = "/webstore/InlineSales_Test/2011-07-051/";
	    fileTransfer.delete(remoteAbsolutePath);
	}

```

以后如果需要 ftp 切换到 sftp,仅需要更换 `@Qualifier` 值以及`目录参数` 就可以了 

# about FileTransfer

该接口,提供四个方法

![open](http://venusdrogon.github.io/feilong-platform/mysource/filetransfer/FileTransfer.png) 

具体可以参见 类的 javadoc


```JAVA

    /**
     * 打开一次链接,将一批远程文件/文件夹循环下载到本地目录.
     * 
     * <pre class="code">
     * 
     * String[] remotePaths = {&quot;/webstore/InlineSales_Test/nikestore_china_cancel20130103.csv&quot,&quot;/webstore/InlineSales_Test/test&quot;};
     * String   localAbsoluteDirectoryPath  = &quot;E:\\test\\1&quot;;
     * 
     * 如果 localAbsoluteDirectoryPath 不存在, 会级联创建
     * 
     * 如果  remotePath 是个文件(file), 会将此文件 直接下载到 localAbsoluteDirectoryPath 目录下面
     * 如果  remotePath 是个文件夹(Directory), 首先 会先在 localAbsoluteDirectoryPath 下面创建同名文件夹,并<b>递归下载</b>文件(相当于整个文件夹下载下来)
     * 
     * </pre>
     *
     * @param localAbsoluteDirectoryPath
     *            本地绝对的目录,如果不存在 支持级联创建 <br>
     *            不能为 Null Or Empty,否则 {@link IllegalArgumentException}
     * @param remotePaths
     *            一批 远程文件远程路径 可以是文件 也可以文件夹 <br>
     *            不能为 Null Or Empty,否则 {@link IllegalArgumentException}<br>
     *            任意一个值 Null Or Empty, {@link IllegalArgumentException}
     */
    void download(String localAbsoluteDirectoryPath,String...remotePaths);

    /**
     * 支持将多个不定路径文件上传到远程文件夹.
     * 
     * <pre class="code">
     * 
     * String[] batchLocalFileFullPaths = { "E:\\test", "E:\\1.jpg" };
     * 
     * String remoteDirectory = "/webstore/InlineSales_Test/2011-07-05/";
     * </pre>
     * 
     * <p>
     * 如果 localFileFullPath 是个文件(file), 会将此文件直接上传到 remoteDirectory 目录下面<br>
     * 如果 localFileFullPath 是个文件夹(Directory), 首先会先在 remoteDirectory 下面创建同名文件夹,并<b>递归上传</b>文件(相当于整个文件夹上传)
     * 注:新的文件的名称和你上传文件的名称一样的,也就是,你传的什么名称文件/文件夹 到服务器就是什么名称文件/文件夹 <br>
     * </p>
     *
     * @param remoteDirectory
     *            远程文件夹名称,你要传到哪个文件夹下面
     * @param batchLocalFileFullPaths
     *            上传的文件名(数组),全路径 <br>
     *            不能为 Null Or Empty,否则 {@link IllegalArgumentException}<br>
     *            任意一个值 Null Or Empty, {@link IllegalArgumentException}<br>
     *            任意一个值localFileFullPath文件不存在, {@link IllegalArgumentException}
     * @return 全部成功返回true,否则一旦有失败则返回false<br>
     *         如果 <code>remoteDirectory</code> 是null,抛出 {@link NullPointerException}<br>
     *         如果 <code>remoteDirectory</code> 是blank,抛出 {@link IllegalArgumentException}<br>
     */
    boolean upload(String remoteDirectory,String...batchLocalFileFullPaths);

    /**
     * 删除远程的一组文件.
     * 
     * <p>
     * tips:不管是windows还是linux、unix,都不能在同一目录结构下创建同名的文件夹和文件
     * </p>
     * 
     * <pre class="code">
     * String[] remoteAbsolutePaths={"/webstore/InlineSales_Test/2011-07-05/test","/webstore/InlineSales_Test/2011-07-05/1.cvs"};
     *  
     *  如果  remoteAbsolutePath 是个文件(file), 会将此文件直接删除
     *  如果  remoteAbsolutePath 是个文件夹(Directory),首先<b>递归删除</b>该文件夹下面 所有的文件/文件夹再删除此文件夹
     * 
     * 注意:unsupported delete '/'remotePath  (危险)
     * </pre>
     * 
     * @param remoteAbsolutePaths
     *            一组文件,绝对路径 <br>
     *            不能为 Null Or Empty,否则 {@link IllegalArgumentException}<br>
     *            任意一个值 Null Or Empty, {@link IllegalArgumentException}<br>
     *            任意一个值= / , {@link IllegalArgumentException} 危险!!
     * @return 删除成功返回true,否则false<br>
     *         不支持 删除全部 危险<br>
     *         一旦 有一个文件 null or empty 抛错
     */
    boolean delete(String...remoteAbsolutePaths);

    /**
     * 获得某特定文件夹下面指定文件名相关信息.
     *
     * @param remotePath
     *            远程地址
     * @param fileNames
     *            文件名称组
     * @return 如果fileNames 有文件不在 remotePath 路径下面, 则返回的map中这条数据的value 是null
     */
    Map<String, FileInfoEntity> getFileEntityMap(String remotePath,String[] fileNames);



```

# class-diagram

![open](http://venusdrogon.github.io/feilong-platform/mysource/filetransfer/class-diagram.png) 


# :memo: 说明

1. 基于`Apache2` 协议,您可以下载代码用于闭源项目,但每个修改的过的文件必须放置版权说明;
2. 基于`maven3.3`构建;

# :panda_face: About

如果您对feilong core 有任何建议和批评,可以使用下面的联系方式：

* iteye博客:http://feitianbenyue.iteye.com/