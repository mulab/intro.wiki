## 安装JDK
Install [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html) first.

[JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)选择自己电脑系统的对应版本即可。
JDK的全称是Java SE Development Kit，也就是Java 开发工具箱。JDK是Java的核心，包含了Java的运行环境（Java Runtime Environment），一堆Java工具和给开发者开发应用程序时调用的Java类库。

### 配置Windows上JDK的变量环境
#### `JAVA_HOME`
先设置这个系统变量名称，变量值为JDK在你电脑上的安装路径，例如：`C:\Program Files\Java\jdk1.8.0_20`。创建好后则可以利用`%JAVA_HOME%`作为JDK安装目录的统一引用路径。
#### `PATH`
`PATH`属性已存在，可直接编辑，在原来变量后追加：`;%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin` 。
#### `CLASSPATH` 
设置系统变量名为：`CLASSPATH`  变量值为：`.;%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\lib\tools.jar` 。

注意变量值字符串前面有一个"."表示当前目录，设置CLASSPATH 的目的，在于告诉Java执行环境，在哪些目录下可以找到您所要执行的Java程序所需要的类或者包。

##下载安装Android Studio
(You can utilize IPv6 and your weapons to cross the GFW and download things in the SDK.)

* Android Studio官方网站地址 http://developer.android.com/sdk/installing/studio.html
* Android Studio/SDK Manager各个平台单独下载地址 http://developer.android.com/sdk/index.html#Other
* Android安卓开发国内镜像 http://wear.techbrood.com/sdk/installing/studio.html
* Android国内镜像站列表 http://www.androiddevtools.cn/

在Android SDK Manager中，可以下载更新build tools，sdk，support library等。
It is recommended to keep only one copy of SDK on your computer, and share it among multiple IDEs.