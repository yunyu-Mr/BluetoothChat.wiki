# Welcome to the BluetoothChat wiki!

### 首次Android应用开发，环境如下
* **UbuntuKylin14**
* **JDK1.7**
* **ADT for Linux**

### ADT下载方法
虽然官网登不上，但是链接可以下载。我找到这个链接，  
http://dl.google.com/android/adt/adt-bundle-linux-x86_64-20131030.zip  
把后缀改改就可以请求URL了，例如我要下20140702，  
http://dl.google.com/android/adt/adt-bundle-linux-x86_64-20140702.zip 

### SDK management 无法fetch 的问题（google被墙）
解决方法如下：  
1. 在/etc/hosts中加入：  
`#For android sdk managerment install`  
`203.208.46.146 www.google.com`  
`74.125.113.121 developer.android.com`  
`203.208.46.146 dl.google.com`  
`203.208.46.146 dl-ssl.google.com`  

2. 在~/.android中新建androidtool.cfg  
加入`sdkman.force.http=true`

### eclipse崩溃  bug解决办法  
修改eclipse.ini文件  
最后一行添加  
`-Dorg.eclipse.swt.browser.DefaultType=mozilla`  
注意，要在终端启动`./eclipse`

### Adroid NDK 的问题（对于要跑C层的app）
不使用NDK编译是无法生成动态库的，执行apk会有问题。  
  

准备Android NDK, 我用的是android-ndk-r9d。  
安装使用说明略过...  
GAClient for Android 的依赖文件在all-in-one中并没有给出，在官网上提供了依赖包：  
      [deps.android.7z](http://gaminganywhere.org/dl/android/deps.android.7z)  
解压后，将里面的include 和 lib 文件夹放入ga/android/jni下（我把share也放进去了，虽然薛少说不必）。  
完了之后就可以make了，在项目根目录执行`ndk-build`，生成动态库文件。  
ADT导入，ok！
