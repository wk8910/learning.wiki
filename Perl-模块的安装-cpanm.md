#下载cpanm

wget  http://xrl.us/cpanm

mv cpanm.1 cpanm
 

#配置

在bashrc或zshrc里面加入下面的几句话

最好把相对路径改成绝度路径（将~换成你根目录的绝对路径）

export PERL_LOCAL_LIB_ROOT=$PERL_LOCAL_LIB_ROOT:~/perl5;  
export PERL_MB_OPT="--install_base ~/perl5";  
export PERL_MM_OPT="INSTALL_BASE=~/perl5";  
export PERL5LIB=$PERL5LIB:~/perl5/lib/perl5;  

 

#运行，已安装Bio::SeqIO为例：

cpanm Bio::SeqIO