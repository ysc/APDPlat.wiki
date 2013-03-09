以用户apdplat为例子：

1、使用git客户端检出项目

    git clone https://github.com/apdplat/APDPlat.git

    cd APDPlat

2、配置eclipse

    点击eclipse菜单栏Help > Eclipse Marketplace 搜索插件 Maven Integration for Eclipse 并点击安装即可

3、导入APDPlat_Core

    cd APDPlat_Core

    mvn eclipse:eclipse

    mvn install

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Core目录 > 取消选中Copy projects into workspace > Finish

    在项目APDPlat_Core上单击右键 > Properties > Resource > Text file encoding > Other: UTF-8

    在项目APDPlat_Core上单击右键 > Build Path > Configure Build Path...   >  选中Libraries选项 > Add Variable... >  Configure Variables... > News... > 输入Name: M2_REPO Path:C:/Users/ysc/.m2/repository

    以后如果修改了代码，可以在项目APDPlat_Core下的pom.xml上单击右键 > Run As > Maven install来使更改生效

4、导入APDPlat_Module

    cd APDPlat_Module

    mvn eclipse:eclipse

    mvn install

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Module目录 > 取消选中Copy projects into workspace > Finish

    在项目APDPlat_Module上单击右键 > Properties > Resource > Text file encoding > Other: UTF-8

    以后如果修改了代码，可以在项目APDPlat_Module下的pom.xml上单击右键 > Run As > Maven install来使更改生效

5、导入APDPlat_Web

    cd APDPlat_Web

    mvn eclipse:eclipse

    mvn install

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Web目录 > 取消选中Copy projects into workspace > Finish

    在项目APDPlat_Web上单击右键 > Properties > Resource > Text file encoding > Other: UTF-8

    以后如果修改了代码，可以在项目APDPlat_Web下的pom.xml上单击右键 > Run As > Maven install来使更改生效

    第一次：在项目APDPlat_Web下的pom.xml上单击右键 > Run As > Maven build... > jetty:run-war

    之后：在项目APDPlat_Web下的pom.xml上单击右键 > Run As > Run Configurations... > 左部Maven Build - APDPlat_Web > Run