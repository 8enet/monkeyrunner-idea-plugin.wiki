Welcome to the monkeyrunner-idea-plugin wiki!   
运行在[PyCharm](https://www.jetbrains.com/pycharm/) 或者 [idea](https://www.jetbrains.com/idea)+Python Community Edition plugin   

如果插件出现`java.lang.UnsupportedClassVersionError: ... Unsupported major.minor version 51.0`的错误，这是因为高版本jdk编译出的jar无法在低版本上运行，请重新用 Ant编译:Toolbars 上找到 Build -> Generate Ant Build -> 勾选Generate Single-file ant build,文件名不要改变，ok生成 ant 配置,打开生成的mkrunner_plugin.xml,修改javac 节点，添加属性target="1.7" ,1.7就是你要编译的版本-> 在 terminal 下跳转项目目录，使用 `ant -f mkrunner_plugin.xml` ,编译即可生成 mkrunner_plugin.jar 。
