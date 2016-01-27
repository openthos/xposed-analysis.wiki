# **Xposed Framework编译脚本分析**

Xposed Framework的官方编译方法是通过[XposedTools](https://github.com/rovo89/XposedTools)中的编译脚本进行的。这里我们就是来分析XposedTools中的编译脚本到底都干了什么事情？

编译脚本是用Perl写的，所以您最好要懂一些Perl，否则对脚本理解起来还是有一些困难。

XposedTools中和编译脚本相关的有三个文件，分别是build.pl（编译脚本文件，也就是我们编译时要执行的命令）、xposed.pm（perl模块，build.pl会调用此模块中的一些子程序以完成对应的工作）、build.conf（配置文件，build.pl在执行时会读取其中的配置信息）。busybox.pl也算是和编译脚本相关的，但是它是用来编译busybox的，这是一个可选项，和我们关系不大，所以这里也不考虑了。

另外，zipstatic文件夹中的东西，这些是编译完成后，制作zip升级包的工具；signapk.jar、signkey.pk8、signkey.x509.pem是签名zip升级包用的。这些都不在本文的讨论范围内，后面不再讨论。

下面重点将对build.conf、build.pl、xposed.pm这三个文件进行分析

## **build.conf配置文件分析**

build.conf文件是一个INI格式的文件。我们知道INI文件是由Section、Key、Value组成的。下面我们逐一分析。

* **[General]**
 
    * **outdir：** 定义编译输出目录。其实此目录并不是编译过程中临时文件和最终文件的保存目录，这些编译过程中的文件依然按照安卓源码指定的目录保存。此目录大概有两个作用，其一是保存编译过程中产生的log文件；其二是在编译过程完成后，将目标文件复制到此目录，并完成后续的制作zip升级包等工作。

* **[Build]**

    * **version：** 定义Xposed的版本信息，并可以（应该说是必须，否则编译会报错）附加用户自己的一些信息。比如```version = 65 （my comment， my version1.0）```

    * **makeflags：** 为编译时使用的```make```命令增加的参数。此参数会原样附加到```make```命令的命令行参数中。若不定义，默认值是```-j4```

* **[AospDir]**

    这里用来指定每个安卓版本对应的源码目录。其中key是该安卓版本对应的SDK版本，value是该版本对应的源码目录。比如：
     ```
     22 = /home/username/aosp5.1.1/  
     21 = /home/username/aosp5.0.1/
    ```

* **[BusyBox]**

    用来编译BusyBox，这个和我们的目的没直接关系，这里就不讨论了。此项在我们编译时可以不设置。


## **build.pl和xposed.pm注释**

在阅读build.pl和xposed.pm脚本的时候，我给这两个脚本文件增加了比较详细的注释。文件中我增加的注释行都是以```###```开头的，而以一个```#```开头的注释行是脚本文件原有的注释。

由于阅读此Perl脚本之前我完全不懂Perl，所以找了本Perl的书粗略的看了一遍。其中开始的注释还包括一些对Perl脚本关键字的解释等，希望对Perl脚本知识匮乏的人能有一些帮助。

其中的注释主要集中在编译阶段及以前的部分。编译完成后的制作zip升级包等过程的注释较少，因为这个和我们关心的事情关系不大。

增加注释的两个脚本文件请参考如下链接：

* **[build.pl](xposed-framework-build-script-analysis/build.pl)**

* **[xposed.pm](xposed-framework-build-script-analysis/xposed.pm)**

## **编译过程分析**

Xposed Framework是通过执行```./build.pl```进行编译的，下面我们就通过对build.pl的脚本执行过程的分析，了解编译时到底都做了什么事情。

这里我们用一个执行命令的例子，来更直观的分析说明。假设我们编译是执行的命令是```./build.pl -t x86:22/arm,arm64:22,21```

build.pl的执行命令只有一句话，就是build.pl文件尾部的```@main();```。那么我们就从build.pl中的```main```子程序开始。

* **main子程序**

```main```子程序首先调用```getopts('a:fis:t:v', \%opts) || usage(2);```（此函数属于Getopt::Std模块，此模块在build.pl的开头已通过```use```引用，类似的后面不再说明）获取```./build.pl -t x86:22/arm,arm64:22,21```命令的参数，参数存入```%opts```哈希表中，我们的执行命令只有-t参数，因此```%opts```中将只存入一个键值对：```$opts{'t'}='x86:22/arm,arm64:22,21'```

接着调用```$Xposed::cfg = Xposed::load_config("$Bin/build.conf") || exit 1;```子程序读取build.conf的信息。```load_config```子程序属于xposed模块，可以在xposed.pm文件中找到，类似的Xposed相关的方法都在此文件中定义，后面不再说明。读取过程是使用```Config::IniFiles```模块对应的函数，具体这里就不描述了。这里读取了build.conf文件的所有信息，并保存于以```$Xposed::cfg```标识的句柄内（这么说可能不太准确，意思就是后面要使用这些数据，可以通过此句柄获得）。

接着调用```Xposed::check_requirements() || exit 1;```子程序进行合法性检查。这里检查了build.conf中定义的```outdir```是否存在；```version```格式是否正确；```$outdir/java/XposedBridge.jar是否存在并可读（前面如何编译Xposed Framework中提到过需要复制此文件到此处）。

接着调用```my $action = $opts{'a'} || 'build';```读取命令行参数中```-a```选项的参数，若读取失败，默认使用```build```。我们的命令中并未定义```-a```选项，所以对于我们，这里```$action```的值会取默认的```build```。

接着调用```my $target_spec = $opts{'t'} || '';```读取命令行参数中```-t```选项的参数，若读取失败，默认使用空串。根据我们命令，这里```$target_spec```的值为```x86:22/arm,arm64:22,21```

接着调用```@targets = Xposed::expand_targets($target_spec, 1);```将各个编译目标展开解析出来，结果存入```@target```数组，而数组的每个元素是一个```{ platform => $pf, sdk => $sdk }```格式的哈希表。具体的解析过程请参考注释的[xposed.pm](xposed-framework-build-script-analysis/xposed.pm)文件，这里不再细述了。

对于我们的-t参数```x86:22/arm,arm64:22,21```，其展开后的```@target```数组的值为：

```
{ platform => x86, sdk => 22 }
{ platform => arm, sdk => 22 }
{ platform => arm64, sdk => 22 }
{ platform => arm, sdk => 21 }
{ platform => arm64, sdk => 21 }
```

接着执行如下代码：

```Perl
foreach my $target (@targets) {
    all_in_one($target->{'platform'}, $target->{'sdk'}, !$opts{'v'}) || exit 1;
```

对```@target```数组中的每个元素，调用```all_in_one```子程序进行处理。

至此，```main```子程序结束。后面我们对```all_in_one```继续进行分析。

* **all_in_one子程序**

我们这里用前面```@target```数组的第一个元素```{ platform => x86, sdk => 22 }```举例。

首先调用```compile($platform, $sdk, $silent) || return 0;```来完成源代码的编译工作。此子函数后面我们详细描述，这里先把```all_in_one```说完。

接着调用```collect($platform, $sdk) || return 0;```将编译出来的目标文件复制到build.conf文件定义的```outdir```中的相应目录。我们的例子中的目录是```$outdir/sdk22/x86/```。

接着调用```create_xposed_prop($platform, $sdk, !$silent) || return 0;```来产生xposed.prop文件。此文件是xposed运行时进行读写的配置文件，简单的记录了一些配置属性，这里不再细述。

接着调用```create_xposed_prop($platform, $sdk, !$silent) || return 0;```来制作zip升级包。

到这里```all_in_one```的工作完成了。最后的Xposed Framework的安装zip包也已经产生。

由于```compile```子程序后面的步骤不是我们的重点，这里不再细述。后面继续分析```compile```子程序。

* **compile子程序**

首先调用```my @params = Xposed::get_make_parameters($platform, $sdk);```获取```make```命令的参数列表。这里首先读取build.conf中的设定参数；然后根据给定的平台和SDK值再增加对应的参数。在我们的例子中，最终这里获取的参数是```-j4 TARGET_CPU_SMP=true```。

接着定义编译的目标```@targets```列表、编译使用的```@makefiles```。并根据SDK的版本给这两个列表增加对应的文件。在我们的例子中，这两个值分别为```@targets=qw/xposed libxposed_art libart libart-compiler libart-disassembler libsigchain dex2oat oatdump patchoat/```、```@makefiles=qw/frameworks/base/cmds/xposed/Android.mk art/Android.mk/```。

接着调用```my $result = Xposed::compile($platform, $sdk, \@params, \@targets, \@makefiles, $opts{'i'}, $silent);```来进行编译。

到这里```compile```子程序完成工作。后面继续分析```Xposed::compile```子程序。

* **Xposed::compile子程序**

首先调用```my $rootdir = get_rootdir($sdk) || return 0;```获取build.conf中定义的安卓源码的路径。

然后使用```get_lunch_mode```获取```lunch```命令的参数等等等。

最后组织成执行编译命令的完整命令行参数。

对于我们的例子，这个完整的命令行参数是```cd /home/quillon/workspace/agit/5.1.1_r14_aosp-xposed && . build/envsetup.sh >/dev/null && lunch aosp_x86-eng >/dev/null && make -j4 TARGET_CPU_SMP=true xposed libxposed_art libart libart-compiler libart-disassembler libsigchain dex2oat oatdump patchoat```

然后调用```my $rc = system("bash -c \"$cmd\"");```启动编译命令。

到这里，整个编译分析就完成了。

## **直接编译尝试**

既然编译过程我们已经分析出来了，如果只考虑编译过程的话，那么其实有用的东西就是最后组织出来的命令。

不用XposedTools中的编译脚本，我们直接在安卓源码里执行这个命令能否成功编译呢？

* **尝试一**

尝试执行如下命令：

```
source build/envsetup.sh
lunch aosp_x86-eng
make -j4 TARGET_CPU_SMP=true xposed libxposed_art libart libart-compiler libart-disassembler libsigchain dex2oat oatdump patchoat
```

最后编译成功！

* **尝试二**

把上面最后make命令中的```TARGET_CPU_SMP=true```去掉，再次编译。

最后编译成功！

* **尝试三**

上面两种情况，实际上相当于安卓源码的不完全编译或者说增量编译模式，就是只编译我们需要的部分。那么不这么编译，直接完整编译呢？

执行命令：
```
make -j4
```

结果出错，没有编译成功！

**通过这三个尝试，既然单独编译可以，那么完整编译理论上Xposed这块应该也没问题，出错的地方很可能不是Xposed这块，而是由于Xposed的修改，导致安卓其他的模块编译不成功。**











