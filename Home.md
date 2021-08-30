Welcome to the linux_study wiki!
在linux中，：是一个空命令，等价于“NOP”（no op ,一个什么也不干的命令），也可以认为与shell的内建命令（True）作用相同。“：”命令是一个bash的内建命令，它的返回值为0，就是shell返回的true。
#!/bin/bash
:
echo $?
显示为0

:> file
:和>结合使用，把一个文件截断到0长度，没有修改它的权限。如果文件之前并不存在，则创建它。
举例：
[root@linux]$ cat test.sh
#!/bin/bash
echo "\$#=$#"
echo "\$0=$0"
echo "\$1=$1"
echo "\$2=$2"
echo "\$@=$@"
echo "\$?=$?"
[root@linux]$ :> test.sh
[root@linux]$ cat test.sh
[root@linux]$
：>的作用与cat /dev/null > file的作用相同。