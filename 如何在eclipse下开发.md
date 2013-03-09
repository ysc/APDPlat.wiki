以用户apdplat为例子：

1、检出项目

    git clone https://github.com/apdplat/APDPlat.git

    cd APDPlat

2、打开eclipse

3、导入APDPlat_Core

    cd APDPlat_Core

    mvn eclipse:eclipse

    mvn install

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Core目录 > 取消选中Copy projects into workspace

4、在项目APDPlat_Core上单击右键 > Build Path > Configure Build Path...   >  选中Libraries选项 > Add Variable... >  Configure Variables... > News... > 输入Name: M2_REPO Path:C:/Users/ysc/.m2/repository

5、在项目APDPlat_Core上单击右键 > Properties > Resource > Text file encoding > Other: UTF-8

6、导入APDPlat_Module

    cd APDPlat_Module

    mvn eclipse:eclipse

    mvn install

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Module目录 > 取消选中Copy projects into workspace

7、在项目APDPlat_Module上单击右键 > Properties > Resource > Text file encoding > Other: UTF-8

8、导入APDPlat_Web

    cd APDPlat_Web

    mvn eclipse:eclipse

    mvn install

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Web目录 > 取消选中Copy projects into workspace

9、在项目APDPlat_Web上单击右键 > Properties > Resource > Text file encoding > Other: UTF-8