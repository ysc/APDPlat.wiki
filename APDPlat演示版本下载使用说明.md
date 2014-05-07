注意：hsqldb的数据备份功能不可用，如果您在运行程序的过程中遇到问题，请给我发邮件ysc@apdplat.org。

APDPlat演示版本已经整合了tomcat、hsqldb、APDPlat、jre和第三方依赖jar包。使用的软件及版本：

    apache-tomcat-7.0.39
    hsqldb2.0.0
    APDPlat2.3.1
    jre1.7.0_17

APDPlat演示版本下载：

  >未集成JRE的版本：

  ><a href="http://pan.baidu.com/share/link?shareid=399687&uk=1161206290" target="_blank">适合各个操作系统的APDPlat2.3.1下载地址</a>

  >集成JRE的版本：

  ><a href="http://pan.baidu.com/share/link?shareid=401930&uk=1161206290" target="_blank">Windows 32位操作系统的APDPlat2.3.1下载地址</a>

  ><a href="http://pan.baidu.com/share/link?shareid=401931&uk=1161206290" target="_blank">Windows 64位操作系统的APDPlat2.3.1下载地址</a>

  ><a href="http://pan.baidu.com/share/link?shareid=401927&uk=1161206290" target="_blank">Linux 32位操作系统的APDPlat2.3.1下载地址</a>

  ><a href="http://pan.baidu.com/share/link?shareid=401929&uk=1161206290" target="_blank">Linux 64位操作系统的APDPlat2.3.1下载地址</a>

运行未集成JRE的APDPlat演示版本的前提条件：

    系统已经安装好JDK7并配置好JAVA_HOME。
    需要注意的是：如果指定了JRE_HOME，则其值只能为jdk1.7.0_17/jre。

运行APDPlat演示版本的方法：
  
    下载后解压到当前文件夹，进入文件夹APDPlat2.3.1/bin

    Windows下运行startup.bat，Linux下运行startup.sh

    启动成功后访问：http://localhost

Tomcat启动之后会在bin文件夹下产生一个apdplat文件夹，apdplat文件夹里面又有db和logs两个文件夹，其中db文件夹是hsql的数据库，logs文件夹是APDPlat的运行日志