Welcome to the linux_study wiki!
linux有很多发行版本，例如：Red Hat、Fedora Core、CentOs、SUSE、Solaris、Ubuntu、Debian等，主流的linux发行版都自带帮助文档，使用man command，可以查看具体命令的详细说明和用法。使用linux安装一个新的软件的时候，先看README,再看INSTALL,然后看FAQ，最后再动手安装。
linux初级阶段：
1、学习常用命令，大概80个左右
2、linux软件包常用安装方法，源码安装、rpm、apt-get等
3、安装设备驱动，比如声卡、显卡、网卡驱动等
4、熟悉Grub/Lilo引导程序及修复
5、熟悉linux文件系统和目录结构以及linux基本运行原理
6、掌握vi/gcc/gdb等常用编辑器，编译器，调试器
7、理解shell别名、管道、I/O重定向、输入和输出以及shell简单脚本编程
8、学习linux环境下的网络基本组建
linux高级阶段：
1、尝试阅读linux内核源码
这需要具有一定的C、C++语言基础，因为C、C++是linux的核心语言，系统代码都是C写的。
2、尝试编译安装和调试自己的linux内核
在阅读源码，了解linux底层运行原理后，编译一个适合自己的linux系统来
3、深入学习shell，perl,cgi等脚本语言
4、构建企业级linux高可用集群系统


如果要在一台电脑上安装linux和windows系统，不用虚拟机的话，有两个办法：
一是装多个硬盘，每个硬盘装一个操作系统。这个方法比较昂贵。
二是在一个硬盘上装双系统。这个方法不够安全，因为系统盘的MBR是操作系统的必争之地，windows每次重装系统都要重写系统的MBR，导致其他操作系统的引导盘起不来。
因此，利用虚拟机学习linux既省钱又安全。


linux的应用领域：
1、服务器领域，linux作为企业级服务器应用广泛，可以构架www服务器、代理服务器、邮件服务器、DNS服务器、透明网关、路由器等等。

2、嵌入式系统

linux有两种安装方式，字符和图形。
在boot:后输入linux text，按Enter则进入字符安装界面。
不输入任何信息，直接按Enter，则进入图形安装界面。

如果已经安装的系统出现了问题，可以按F5，然后在boot：后输入linux rescue，就可以进入系统修复模式。如果系统的GRUB没有写到MBR上，就用这种模式来恢复。


硬盘安装过程：

1、下载好光盘镜像文件，放到磁盘某个分区，例如：E:\linux目录中
2、下载Grub for DOS软件，http://sysoft.zdwx.com/grub/download.html，要下载的软件是all_fs_g.zip
3、解压all_fs_g.zip文件，然后将解压后的目录放到磁盘的任意分区，这是我们放到D盘，并且重命名为grub，同时将d:\grub\grldr复制到D盘根目录下。
4、解压缩linux光盘镜像文件，将其中的isolinux目录完全复制到D盘根目录下。
5、编辑d:\boot.ini文件，在文件末行增加d:\grldr="Start from grub"。boot.ini是隐藏文件，如果D盘没有，把C盘的复制过来。
6、重启windows系统，可以看到两个引导选项，选择从“Start from grub”启动。
7、启动完毕，系统提示符变为grub>.
8、从本步骤开始，进行引导设置，首先输入：
grub>root (hd1,1)
其实在输入root后，按下TAB键，就会列出所有可识别的硬盘。
9、紧接上面的，输入如下命令，装入linux内核：
grub>kernel (hd1,1)/isolinux/vmlinuz
或者：grub>kernel /isolinux/vmlinuz
10、装入RedHat的安装文件，执行如下命令：
grub>initrd (hd1,1)/isolinux/initrd.img
或者：grub>initrd /isolinux/initrd.img
11、最后，启动安装程序，输入如下命令：
grub>boot
12、在选择linux安装方式时，选择“硬盘驱动器”


Ctrl + Alt + F1-F6可以打开不同的terminal,在命令行输入startx或者按下Ctrl + Alt + F7可以切换到图形界面。


