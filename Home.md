java JDK环境的配置:
jdk默认安装在C盘位置:
JAVA_HOME:C:\Program Files\Java\jre1.8.0_121
CLASSPATH使用的是相对路径，"."代表当前路径
CLASSPATH:.%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\lib\tool.jar;
直接将JAVA_HOME和CLASSPATH的路径结合起来。当需要修改时直接改JAVA_HOME和CLASSPATH的就行了。其实就是便于修改。
jre/bin 该目录下有许多.exe文件是java程序的工具包。里面有jvm和java的基础类库
path:%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin;