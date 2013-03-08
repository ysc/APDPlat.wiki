1、在每一个项目的pom.xml文件中找到maven-antrun-plugin插件，注释或是取消注释插件就能控制是否执行对Jar的混淆。

2、在每一个项目的pom.xml文件中找到yuicompressor-maven-plugin插件，注释或是取消注释插件就能控制是否执行对JS和CSS的混淆压缩。

3、当然经过1和2的修改之后，要按照依赖顺序重新运行每一个项目。