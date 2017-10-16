### 基本的目录结构

* 先建一个个人目录
```
cd ~/
mkdir user
mkdir software # 软件一般放到software里面的一级目录
软件安装时，先在software里面新建一个目录，其它操作在这一目录内进行
```

### 项目的目录管理
* 一个整体的项目，放到一个文件夹中
```
cd ~/user/yak_genome
mkdir 01.genome_assembly
mkdir 02.genome_annotation #每个目录代表一个工作，前面加两位数字的序号，一般不从00开始；按照时间和分析的大致顺序往后创建目录
```

* 尽量目录不要建的太深，一般不超过三层，以两层为宜；一项独立的工作，就可以作为一个目录  

* 保持目录里面文件为最新版，其它不用的，在当前目录建archive，并且移动进去
```
cd ~/user/yak_genome/01.genome_assembly/
mkdir archive
mv soap_assembly archive/
```

* 文件夹和文件的命名要有确切的含义，不要有old，data，file这种没有实际意义的单词，文件要带后缀，例如fasta文件，要加.fa，gff文件要加.gff，tab格式要加.txt  
