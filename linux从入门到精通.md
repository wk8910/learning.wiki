## linux命令的实质是什么？
- linux是文件构成的系统，每一个命令，实际上都是对应了一个二进制文件，我们告诉终端这个二进制文件，它就会告诉系统去执行这个二进制文件
- 为什么是二进制文件？  
> 因为计算机只能直接认识010101这种二进制的东西
- 用file命令可以看一个文件的属性，二进制文件是binary file，文本文件是ASCII text file
- 为什么我可以直接跑脚本，这个是文本文件，没有涉及到二进制文件，是不是你说错了？  
> 我们去跑一个脚本的时候，实际上计算机并不是直接跑这个脚本，而是先去找这个脚本的解释器，用这个解释器去运行脚本，这个解释器是二进制的。有时候跑脚本出错，就是因为找不到解释器
## 什么是权限？
- linux系统的权限分为三种，可读、可写、可执行
- 我们从网上直接下载的程序，有些虽然是二进制，但没有可执行权限，也不能直接运行，会提示“Permission denied”
- 对路径必须有执行权限，否则对这个路径下的所有文件，都没有执行权限
- chmod +w xx.file 给xx.file加上写权限; chmod +r xx.file 加读取权限; chmod +x xx.file 加执行权限; 如果是chmod -w xx.file，就是去除这个文件的写入权限
> w为write的缩写  
> r为read的缩写  
> x为execute的缩写  
- linux对权限的管理分为三层，从小到大是：用户、用户组、所有用户。用ls -l就可以看到每个文件在每一层中的权限。可以用1(x) 2(w) 4(r)三个数字的组合来管理一个文件的权限。例如chmod 777 xx.file，就是给所有用户所有的权限。chmod 751 xx.file，就是给自己所有权限，给自己所在用户组读取和执行权限，给全部用户执行权限
## 什么是bash、zsh
bash和zsh属于cui(command user interface)，是命令行操作界面的意思  
我们对windows或者android这种pc或者手机的操作见面都很熟悉，可以通过鼠标和手指对图形界面进行点击、拖动等操作，这种叫做gui(graphical user interface)
这两者并没有本质的区别，都是通过提供了人类向计算机操作的用户界面  
而cui相对于gui来说，可以进行更为精细、高效的操作，同时对网络带宽的消耗也很小，非常适合作为服务器使用  
### 绝对路径和相对路径
cui交互的基本逻辑是
```
指令+参数
```

## 环境变量
```
export PATH=$PATH:
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:
export C_INCLUDE_PATH=$C_INCLUDE_PATH:
export CPLUS_INCLUDE_PATH=$CPLUS_INCLUDE_PATH:
```

## 如何找到软件
- google搜索  
- github, sourceforge  
- 优先下载二进制的版本  

## 如何编译软件
- 常见C程序
```
./configure --prefix=/path/software-v1-build
make -j 10
make install
```
- 修改MakeFile中的prefix
- 编译不成功的原因
  - 缺少库
```
cannot find -lbz2 
```
  - boost或者gcc等版本不对
## 如何运行软件
- 学会查看manual，理解参数的含义  
- 寻找网上的案例  
- 用小数据进行测试  
- 用google查询错误  
