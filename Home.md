<a href="http://apdplat.org/" target="_blank">![APDPlat LOGO](https://github.com/ysc/APDPlat/wiki/images/logo_apdplat.png)</a>

欢迎来到APDPlat的官方Wiki，这里汇集了关于APDPlat的所有文档，其他信息请访问：<a href="http://apdplat.org/" target="_blank">APDPlat官方网站</a>   

**重要提示：APDPlat所在路径不能包含中文！**

# 快速体验

Linux:

1. apt-get install openjdk-8-jdk
2. apt-get install git
3. apt-get install maven2
4. git clone https://github.com/ysc/APDPlat.git
5. cd APDPlat
6. chmod +x startup.sh
7. ./startup.sh

Windows:

1. 下载并安装JDK8（至少要JDK8），<a href="http://www.oracle.com/technetwork/java/javase/downloads/index.html" target="_blank">下载地址</a>
2. 下载并解压Maven 3.2.1，将解压后的apache-maven-3.2.1/bin目录加入Path环境变量，<a href="http://maven.apache.org/download.cgi" target="_blank">下载地址</a>
3. 下载最新的源代码，<a href="https://codeload.github.com/ysc/APDPlat/zip/master" target="_blank">下载地址</a>
4. 解压APDPlat-master.zip到当前文件夹
5. 进入文件夹APDPlat-master，双击运行startup.bat

运行startup脚本后，Maven会自动下载第三方依赖jar包、编译代码、运行单元测试、复制类文件和资源并生成jar包和war包、部署war包、启动jetty应用服务器，APDPlat会自动启动HSQLDB内存数据库（关闭应用后数据丢失，非持久化）、自动创建数据库和表、自动导入初始数据。

启动过程会比较长，请耐心等待，如果启动过程没有报错并最终提示：

[INFO] Started SelectChannelConnector@0.0.0.0:8080

[INFO] Started Jetty Server

那就说明启动成功，接下来就可以打开浏览器访问：<a href="http://localhost:8080/APDPlat_Web" target="_blank">http://localhost:8080/APDPlat_Web</a>

利用机器码计算注册码的页面地址为：<a href="http://localhost:8080/APDPlat_Web/public/reg.jsp" target="_blank">http://localhost:8080/APDPlat_Web/public/reg.jsp</a>
# 二次开发

<a href="https://github.com/ysc/APDPlat/wiki/%E6%96%B0%E6%89%8B%E5%BF%85%E7%9C%8B" target="_blank">新手必看</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E5%85%A5%E9%97%A8%E6%8C%87%E5%8D%97" target="_blank">入门指南</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90" target="_blank">代码生成</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E5%A6%82%E4%BD%95%E8%A7%A3%E5%86%B3BUG%EF%BC%9F" target="_blank">如何解决BUG？</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E5%A6%82%E4%BD%95%E5%9C%A8eclipse%E4%B8%8B%E5%BC%80%E5%8F%91" target="_blank">如何在eclipse下开发（给不用Netbeans的朋友准备的）</a>

<a href="http://my.oschina.net/apdplat/blog/402634" target="_blank">如何使用Intellij IDEA开发Maven项目？</a>

<a href="http://my.oschina.net/apdplat/blog/403394" target="_blank">如何使用Eclipse在Github上开发使用Java8的Maven项目？</a>

<a href="https://github.com/ysc/APDPlat/wiki/TortoiseGit%E5%AF%86%E9%92%A5%E7%9A%84%E9%85%8D%E7%BD%AE" target="_blank">TortoiseGit密钥的配置</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E5%B8%B8%E8%A7%81%E9%94%99%E8%AF%AF" target="_blank">常见错误</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E6%94%AF%E6%8C%81%E7%9A%84%E6%95%B0%E6%8D%AE%E5%BA%93" target="_blank">支持的数据库</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E5%A6%82%E4%BD%95%E5%AF%B9%E9%85%8D%E7%BD%AE%E4%BF%A1%E6%81%AF%E8%BF%9B%E8%A1%8C%E5%8A%A0%E5%AF%86" target="_blank">如何对配置信息进行加密</a>

<a href="https://github.com/ysc/APDPlat/wiki/CSS%E5%92%8CJS%E5%90%88%E5%B9%B6%E8%AF%B4%E6%98%8E" target="_blank">CSS和JS合并说明</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E5%A6%82%E4%BD%95%E6%B7%B7%E6%B7%86JAVA%E4%BB%A3%E7%A0%81%E4%BB%A5%E5%8F%8A%E5%A6%82%E4%BD%95%E6%B7%B7%E6%B7%86%E5%8E%8B%E7%BC%A9JS%E5%92%8CCSS" target="_blank">如何混淆JAVA代码以及如何混淆压缩JS和CSS</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E9%85%8D%E7%BD%AEAPDPlat%E4%BD%BF%E7%94%A8Memcached" target="_blank">配置APDPlat使用Memcached</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E9%83%A8%E7%BD%B2APDPlat%E5%88%B0JBOSS%E7%9A%84%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9" target="_blank">部署APDPlat到JBOSS的注意事项</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E9%83%A8%E7%BD%B2APDPlat%E5%88%B0Weblogic%E7%9A%84%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9" target="_blank">部署APDPlat到Weblogic的注意事项</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E9%83%A8%E7%BD%B2%E5%88%B0Ubuntu%E7%9A%84%E6%80%A7%E8%83%BD%E4%BC%98%E5%8C%96%E4%BA%8B%E9%A1%B9" target="_blank">部署到Ubuntu的性能优化事项</a>

# 演示版本

<a href="https://github.com/ysc/APDPlat/wiki/APDPlat%E6%BC%94%E7%A4%BA%E7%89%88%E6%9C%AC%E4%B8%8B%E8%BD%BD%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E" target="_blank">APDPlat 演示版本下载使用说明</a>

# 架构设计实现

<a href="http://pan.baidu.com/share/link?shareid=346617&uk=3157595467#dir/path=%2Fuml%E8%AE%BE%E8%AE%A1%E5%9B%BE" target="_blank">APDPlat UML设计图</a>

<a href="http://pan.baidu.com/share/link?shareid=3429368996&uk=3157595467" target="_blank">APDPlat表结构MySQL</a>

<a href="http://yangshangchuan.iteye.com/blog/2010808" target="_blank">APDPlat的系统启动和关闭流程剖析</a>

<a href="http://yangshangchuan.iteye.com/blog/2010734" target="_blank">APDPlat中领域模型的自描述机制与事件通知机制</a>

<a href="http://yangshangchuan.iteye.com/blog/2012220" target="_blank">APDPlat如何自动建库建表并初始化数据？</a>

<a href="http://yangshangchuan.iteye.com/blog/2029367" target="_blank">APDPlat中的用户密码安全策略</a>

<a href="http://yangshangchuan.iteye.com/blog/2010755" target="_blank">APDPlat拓展搜索之集成ElasticSearch</a>

<a href="http://yangshangchuan.iteye.com/blog/2010760" target="_blank">APDPlat拓展搜索之集成Solr</a>

<a href="http://yangshangchuan.iteye.com/blog/1974027" target="_blank">APDPlat的日志国际化实现方式</a>

<a href="http://yangshangchuan.iteye.com/blog/2010571" target="_blank">APDPlat中业务日志和监控日志的设计与实现</a>

<a href="http://yangshangchuan.iteye.com/blog/2010680" target="_blank">APDPlat中数据库备份恢复的设计与实现</a>

<a href="http://yangshangchuan.iteye.com/blog/2010750" target="_blank">APDPlat中备份文件异地容灾机制之FTP上传</a>

<a href="http://yangshangchuan.iteye.com/blog/2012401" target="_blank">APDPlat中的机器码生成机制</a>

<a href="http://my.oschina.net/apdplat/blog/403561" target="_blank">struts2和spring mvc，孰优孰劣？</a>

<a href="http://my.oschina.net/apdplat/blog/404695" target="_blank">关于解析配置文件的一点思考</a>

<a href="http://my.oschina.net/apdplat/blog/405306" target="_blank">如何在你的应用中使用Jasypt来保护你的数据库用户名和密码</a>

<a href="http://my.oschina.net/apdplat/blog/396415" target="_blank">给JAVA源代码文件统一地添加licence信息头</a>

# 参与开发

<a href="https://github.com/ysc/APDPlat/wiki/%E4%BB%A3%E7%A0%81%E8%B4%A8%E9%87%8F" target="_blank">代码质量</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E5%A6%82%E4%BD%95%E8%B4%A1%E7%8C%AE" target="_blank">如何贡献</a>

<a href="https://github.com/ysc/APDPlat/wiki/%E5%A6%82%E4%BD%95%E6%9B%B4%E6%96%B0%E8%87%AA%E5%B7%B1Fork%E7%9A%84%E4%BB%A3%E7%A0%81" target="_blank">如何更新自己Fork的代码</a>

# API文档

<a href="http://ysc.github.com/APDPlat/APDPlat_Core/apidocs/index.html" target="_blank">APDPlat_Core API文档</a>

<a href="http://ysc.github.com/APDPlat/APDPlat_Module/apidocs/index.html" target="_blank">APDPlat_Module API文档</a>

# 在线源码

<a href="http://ysc.github.com/APDPlat/APDPlat_Core/xref/index.html" target="_blank">APDPlat_Core 在线源代码阅读</a>

<a href="http://ysc.github.com/APDPlat/APDPlat_Module/xref/index.html" target="_blank">APDPlat_Module 在线源代码阅读</a>

# 其他

<a href="https://github.com/ysc/APDPlat/wiki/%E8%8D%A3%E8%AA%89%E8%AF%81%E4%B9%A6" target="_blank">荣誉证书</a>

<a href="https://github.com/ysc/APDPlat/wiki/Java%E5%BA%94%E7%94%A8%E7%BA%A7%E4%BA%A7%E5%93%81%E5%BC%80%E5%8F%91%E5%B9%B3%E5%8F%B0APDPlat%E4%BD%9C%E8%80%85%E6%9D%A8%E5%B0%9A%E5%B7%9D%E4%B8%93%E8%AE%BF" target="_blank">Java应用级产品开发平台APDPlat作者杨尚川专访</a>

<a href="http://user.qzone.qq.com/281032878/blog/1363369435" target="_blank">APDPlat应用级产品开发平台应用案例</a>