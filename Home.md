Welcome to the linux_study wiki!
在linux中，：是一个空命令，等价于“NOP”（no op ,一个什么也不干的命令），也可以认为与shell的内建命令（True）作用相同。“：”命令是一个bash的内建命令，它的返回值为0，就是shell返回的true。
#!/bin/bash
:
echo $?
显示为0