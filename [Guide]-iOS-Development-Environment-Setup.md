iOS开发需要Mac OS，常用IDE有XCode和AppCode，第三方库管理常用CocoaPods。

## XCode 7
请从[App Store](https://itunes.apple.com/us/app/xcode/id497799835?mt=12)上下载最新的XCode 7版本，如果遇到流量和网速问题可考虑使用IPv6代理或翻墙。

下载完毕之后第一次运行时会安装命令行工具，会自动安装上`git`等工具。

## CocoaPods
在终端（Terminal.app）中运行`sudo gem install cocoapods`或参考官网上的[教程](https://guides.cocoapods.org/using/getting-started.html)进行安装。下面是简要步骤：
 * Install [CocoaPods](https://cocoapods.org/#install):
   + Make sure you have Ruby on your computer.
   + Open Terminal and then as described [here](http://www.raywenderlich.com/64546/introduction-to-cocoapods-2):
    ```shell
    sudo gem update --system
    sudo gem install cocoapods
    pod setup
    ```
   + Change directory to this repo, then:
    ```shell
    pod install
    ```
 * Use **App.xcworkspace** rather than App.xcodeproj

You can also try the [CocoaPods App](https://cocoapods.org/app) instead of using CLI.

## AppCode(可选)
AppCode是JetBrain公司推出的进行iOS OS X开发的工具，其代码格式化等功能比XCode更完善一些，可在[官网](https://www.jetbrains.com/objc/)下载。

作为一家良心公司，JetBrain旗下各种IDE对学生免费，请自行使用学校邮箱进行[申请](https://www.jetbrains.com/student/)。

