# **app_process_xposed源码分析**

app_process_xposed是对安卓源码下的```frameworks/base/cmds/app_process```模块的重写，在其代码中增加了Xposed相关的代码段，以实现注入。

另外，这里我们只说明代码中Xposed增加的部分，其他安卓系统本身的代码，不在我们这里的讨论范围内。

## **代码注释**

在阅读xposed的源码的时候，我给他们增加了比较详细的注释。文件中我增加的注释行都是以如下形式体现的：

```C++
//#####################################
// 增加了对‘xposed.h’头文件的引用
//######################################
```
而用```//```或者```/*  */```进行的注释行是文件原有的注释。

增加注释的文件请参考如下链接：

* **[app_main2.cpp](xposed-framework-analysis/app_main2.cpp)**

* **[libxposed_art.cpp](xposed-framework-analysis/libxposed_art.cpp)**

* **[xposed.cpp](xposed-framework-analysis/xposed.cpp)**

下面我们就从```app_main2.cpp```开始（由于这里我们用的是安卓5.1.1,所以是```app_main2.cpp```，若是低于5.1.1的版本，使用的是```app_main.cpp```）。

## **main函数**

main函数首先调用```xposed::handleOptions(argc, argv)```来对main函数的参数做判断处理。此函数在```xposed.cpp```中定义。里面只是对main只有一个参数并和xposed相关时，做对应的处理，而且这块目前也不是我们讨论的重点，不细讨论了；然后就是记录了一下参数的信息到几个变量。

然后调用```xposed::initialize(zygote, startSystemServer, className, argc, argv);```对xposed进行初始化工作（此```initialize```函数在```xposed.cpp```中定义）。此函数主要做了如下几项工作：1. 初始化一个```XposedShared```类型的全局变量```xposed```；2. 调用```xposed::logcat::start();```来移动一个logcat进程用来截取自己的log，保存；3. 调用```xposed::service::startAll()```在SELinux启用的情况下，fork出来新的服务进程，这主要是为了规避SELinux的限制；4. 把```/system/framework/XposedBridge.jar```加到```CLASSPATH```环境变量中

然后调用```appmain2.cpp```中定义的```runtimeStart```函数，下面我们会继续分析```runtimeStart```函数所做的工作。

## **runtimeStart函数**

在以前的版本中，main函数在最后一步是直接调用```AppRuntime```类（```app_main2.cpp```中定义）的start方法的（start若未定义，则使用其父类的start方法），在当前版本中，改为了调用此```runtimeStart```函数。

而此函数中，其实就干了一件事，使用dlsym分别尝试加载并调用
```_ZN7android14AndroidRuntime5startEPKcRKNS_6VectorINS_7String8EEEb```方法和```_ZN7android14AndroidRuntime5startEPKcRKNS_6VectorINS_7String8EEE```。当第一个失败时，才尝试第二个。

虽然现在找不到这两个方法，但是根据名字的分解和历史版本，大概八九不离十的推断，其调用的是```android::AndroidRuntime::start```方法，其实和历史版本一样的。

下面我们会分析这个start方法。

## **android::AndroidRuntime::start**

此函数在```framework/base/core/jni/AndroidRuntime.cpp```中被实现，其中详细功能不做细述，因为都是安卓的源码。其中调用了```onVmCreated```方法，此方法会转到```app_main2.cpp```中```AppRuntime::onVmCreated```方法。此方法中增加了一部分xposed相关的代码。

### **android::AppRuntime::onVmCreated**

此方法中增加了对```xposed::onVmCreated(env);```的调用（此```onVmCreated```函数在```xposed.cpp```中定义）。

### **xposed::onVmCreated（xposed.cpp）**

此函数首先调用```determineRuntime(&xposedLibPath)```判断当前安卓系统使用的是art虚拟机还是delvik虚拟机，以确定要加载的库是```libxposed_art.so```，还是```libxposed_dalvik.so```。这里对于5.1.1版本的安卓来说，使用的是```libxposed_art.so```。

然后调用```void* xposedLibHandle = dlopen(xposedLibPath, RTLD_NOW);```函数加载上面确定的库文件。

然后调用```*(void **) (&xposedInitLib) = dlsym(xposedLibHandle, "xposedInitLib");```加载此库中的```xposedInitLib```方法。此方法在```libxposed_art.cpp```中定义。

然后调用```xposedInitLib(xposed)```，此函数的主要工作是执行```xposed->onVmCreated = &onVmCreated;```。也就是将```xposedInitLib```中的```onVmCreated```方法，赋值给参数xposed的onVmCreated项。

然后调用```xposed->onVmCreated(env);```，执行```xposedInitLib```中的```onVmCreated```方法。

### **xposed::onVmCreated（libxposed_art.cpp）**

此函数的工作就是将```XposedBridge.jar```注册为native库，并加载它。
