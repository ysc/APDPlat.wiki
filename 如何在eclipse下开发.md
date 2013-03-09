以用户apdplat为例子：

1、检出项目

    git clone https://github.com/apdplat/APDPlat.git

    cd APDPlat

2、打开eclipse

3、导入APDPlat_Core

    cd APDPlat_Core

    mvn eclipse:eclipse

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Core目录 > 取消选中Copy projects into workspace

4、导入APDPlat_Module

    cd APDPlat_Module

    mvn eclipse:eclipse

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Module目录 > 取消选中Copy projects into workspace


5、导入APDPlat_Web

    cd APDPlat_Web

    mvn eclipse:eclipse

    cd ..

    File > Import... > Existing Projects into Workspace > Select root directory: APDPlat_Web目录 > 取消选中Copy projects into workspace

