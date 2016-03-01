Xposed分析
==========

###**介绍**
Xposed是一个针对Android平台的动态劫持项目，通过替换/system/bin/app_process程序控制zygote进程，使得app_process在启动过程中会加载XposedBridge.jar这个jar包，从而完成对系统应用的劫持。


###**目标**

利用Xposed，在现有安卓权限选项（允许/禁止）的基础上，增加‘伪装’权限。对于伪装这个权限，用户实际使用时，类似于允许，区别就是实际访问到的该权限数据并不是真实的，而是一些虚假信息。以此达到为了能够使用某些应用程序，而不让其拥有某些其申请的权限的目的。


###**相关资源**

* [**Xposed源码**](https://github.com/rovo89/)
里面包含了Xposed的作者rovo89开发的Xposed相关项目的源码。

* [**Xposed官方介绍**](https://github.com/rovo89/XposedBridge/wiki/Development-tutorial)
这是Xposed作者rovo89本人撰写的一篇Xposed的简介。

* [**Xposed论坛**](http://forum.xda-developers.com/xposed)
这里是关于Xposed讨论，以及一些特定版本的发布等，包括Xposed作者rovo89的发布，算是Xposed的官方论坛。

* [**Xposed模块**](http://repo.xposed.info/)
里面有很多已开发出来的Xposed模块（包括源码和Apk包），是Xposed模块开发一个不错的参考。


###**开始**

* [**如何编译Xposed Framework**](how-to-build-xposed-framework)

* [**如何安装Xposed Framework**](how-to-install-xposed-framework)

* [**Xposed Framework编译脚本分析**](xposed-framework-build-script-analysis/xposed-framework-build-script-analysis)

* [**Xposed Framework源码分析**](xposed-framework-analysis/xposed-framework-analysis)

