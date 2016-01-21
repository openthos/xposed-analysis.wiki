如何编译Xposed Framework
========================

这里假定您已经具备了如下的能力：  

* 对git有一定的了解
* 已学会下载AOSP版的安卓源码以及x86版本的源码

若对上面的能力有欠缺，请到[Openthos](https://github.com/openthos/openthos/wiki)中的相关页面去学习。

> 注意！！！本编译说明使用的软硬件环境如下面所示，在其他不同环境下，不保证本文所述流程仍然能够正确编译。另外，随着后续Xposed的更新，也有可能造成本文所述流程无法正常编译的情况，请知晓！  
硬件配置：  
-Master Pro（MP S6-LM01）笔记本  
-CPU：Interl（R） Core（TM） i7-4720HQ CPU @ 2.60GHz  
-内存：16G  
操作系统：  
-Ubuntu15.10 x64  
安卓源码版本：  
-5.1.1  


### **下载必要资源**

* Android_5.1.1，AOSP版本

下载方法参考[Openthos](https://github.com/openthos/openthos/wiki)中的相关页面。  

* Android_5.1.1，x86版本

下载方法参考[Openthos](https://github.com/openthos/openthos/wiki)中的相关页面。  

* XposedTools

下载网页：[https://github.com/rovo89/XposedTools](https://github.com/rovo89/XposedTools)    
git clone或者直接下载zip包都可。

* XposedBridge.jar

下载网页：[http://forum.xda-developers.com/showthread.php?t=3034811](http://forum.xda-developers.com/showthread.php?t=3034811)  
下载其中的XposedBridgeApi-20150213.jar。这是目前最新的版本，后续若有更新是否还在此贴中，难说。  
下载后，将文件更名为XposedBridge.jar备用。
另外，自行下载其源码编译也可。编译方法后续可能会提供。


### **编译环境搭建**

* **安卓AOSP源码编译环境**  

    由于Xposed Framework是放置到安卓源码中编译的，所以安卓源码的编译环境必不可少。
	
   * **安装JDK**  

	```
	sudo apt-get update
	sudo apt-get install openjdk-7-jdk
	sudo update-alternatives --config java
	sudo update-alternatives --config javac
	```

	* **安装必要的工具包**  

	```
	sudo apt-get install git-core gnupg flex bison gperf build-essential zip curl zlib1g-dev gcc-multilib g++-multilib libc6-dev-i386 lib32ncurses5-dev x11proto-core-dev libx11-dev lib32z-dev ccache libgl1-mesa-dev libxml2-utils xsltproc unzip
	sudo apt-get install libc6-dev libncurses5-dev x11proto-core-dev libx11-dev libreadline6-dev libgl1-mesa-dev g++-multilib schedtool tofrodos python-markdown pngquant libxml2-utils xsltproc zlib1g-dev libxext-dev gettext bc mtools lib32z1 lib32ncurses5 python-pip libyaml-dev python-dev
	sudo pip install prettytable Mako pyaml dateutils --upgrade
	```

* **安卓x86源码编译环境**  

   x86源码除了上面AOSP源码编译环境外，还需安装下面的工具，若您不在安卓x86上编译Xposed Framework，可忽略此节。

	* **安装必要的工具包**

	```
	sudo apt-get install squashfs-tools
	```

* **Xposed Framework编译环境**

	* **安装必要的工具包**

	```
	perl -MCPAN -e 'install Perl::OSType'
	perl -MCPAN -e 'install Module::Install'
	```

* **创建输出目录**  

假设这里我创建的输出目录位于```/home/username/```下。  
```
cd /home/username/
mkdir XposedOut
cd XposedOut
mkdir java
```

* **复制XposedBridge.jar**  

将前面下载好的XposedBridge.jar复制到刚刚创建的java目录下。

### **在AOSP源码的基础上编译Xposed Framework**  

这里假设：AOSP所在目录为```/home/username/aosp5.1.1/```；XposedTools所在目录为```/home/username/XposedTools/```。  

* **准备Xposed Framework源码**  

在```/home/username/XposedTools/README.md```中有提及如何将Xposed Framework的源码整合进安卓源码中，这里我们采用其中比较简单的一种：  
```
cd /home/username/aosp5.1.1/.repo
mkdir local_manifests
cd local_manifests
ln -s /home/username/XposedTools/local_manifests/xposed_sdk22.xml .
cd /home/username/aosp5.1.1/
repo sync --force-sync
```

由于我们使用的是5.1.1版本的安卓源码，而5.1.1版本对应的api版本是22，故我们这里使用的是xposed_sdk22.xml这个。  

* **配置build.conf**  

修改（若不存在则创建之）```/home/username/XposedTools/```目录下的build.conf文件，修改后的内容如下：

```
[General]
outdir = /home/username/XposedOut/
[Build]
version = 65 (test)
[AospDir]
22 = /home/username/aosp5.1.1/
[BusyBox]
```
若要了解此文件的说明，请参考```/home/username/XposedTools/README.md```中的相关部分。  

* **编译**  

```
cd /home/username/XposedTools/
./build.pl -t arm:22
```

有关build.pl的参数，请参考```/home/username/XposedTools/README.md```中的相关部分。  



### **在x86源码的基础上编译Xposed Framework**  

（有待补充）  






