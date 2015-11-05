# 环境配置

## 安装JDK
Install [Java Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/index.html) first.

[JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)选择自己电脑系统的对应版本即可。
JDK的全称是Java SE Development Kit，也就是Java 开发工具箱。JDK是Java的核心，包含了Java的运行环境（Java Runtime Environment），一堆Java工具和给开发者开发应用程序时调用的Java类库。

## 配置Windows上JDK的变量环境
### JAVA_HOME
先设置这个系统变量名称，变量值为JDK在你电脑上的安装路径，例如：`C:\Program Files\Java\jdk1.8.0_20`。创建好后则可以利用%JAVA_HOME%作为JDK安装目录的统一引用路径。
### Path
PATH属性已存在，可直接编辑，在原来变量后追加：;%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin 。
### CLASSPATH 
设置系统变量名为：CLASSPATH  变量值为：.;%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\lib\tools.jar 。

注意变量值字符串前面有一个"."表示当前目录，设置CLASSPATH 的目的，在于告诉Java执行环境，在哪些目录下可以找到您所要执行的Java程序所需要的类或者包。

##下载安装Android Studio
You can download Android SDK manager and Android Studio from [here](http://developer.android.com/sdk/index.html#Other). (You can utilize IPv6 and your weapons to cross the GFW and download things in the SDK.)

* Android Studio官方网站地址 http://developer.android.com/sdk/installing/studio.html
* Android安卓开发国内镜像 http://wear.techbrood.com/sdk/installing/studio.html

## Android SDK Manager
下载更新build tools，sdk，support library等。

It is recommended to keep only one copy of SDK on your computer, and share it among multiple IDEs.

# git
跟着河神的练习进度即可。

# 可用的第三方库
## [Butterknife](https://github.com/JakeWharton/butterknife)
视图注入框架，简化视图代码编写。
## [okhttp](http://square.github.io/okhttp/)
用于同步网络请求，OkHttp会从很多常用的连接问题中自动恢复。如果您的服务器配置了多个IP地址，当第一个IP连接失败的时候，OkHttp会自动尝试下一个IP。OkHttp还处理了代理服务器问题和SSL握手失败问题。
## [reactive-android](https://github.com/ReactiveX/RxAndroid)
响应式编程框架。
## ~~AsyncHttpClient~~
用于异步网络请求。目前和android6不兼容，计划完全抛弃。

# 学习任务
开始之前请先找[胡皓宇](mailto:im@huhaoyu.com)确认具体任务:D，前期可能以写ui为主。
* 学习java可以考虑各大mooc在线教育网站。
* Android官方[training](http://cs.szpt.edu.cn/android/training/index.html)。
* 熟悉和掌握生命周期。
* 熟悉xml，掌握ui页面的编写。
* 掌握activity和fragment，包括页面跳转、传值等。
* 使用Listview、RecyclerView生成列表。
* 学会导入第三方库。
* 网络请求。
* 解析json/html等。
* 运用上面的技能实现一个小app。