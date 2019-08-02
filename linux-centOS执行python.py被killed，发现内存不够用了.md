1. 查询错误：
dmesg | egrep -i -B100 'killed process'

或:
egrep -i 'killed process' /var/log/messages
egrep -i -r 'killed process' /var/log

或:
journalctl -xb | egrep -i 'killed process'


参数说明
total-vm:31354724kB, anon-rss:30636060kB, file-rss:476kB, shmem-rss:0kB
我这个报错信息 
RSS：指明了当前实际占用了多少内存 
内存是30的，anon-rss值为30636060kBkB.RSS代表“驻留集大小”，即当前在进程 中为RAM分配的内存量。file-rss是交换文件中对于该系统中所有进程为0KB的内存量。

## 明显的内存不够用了，接下来调代码啦

2、解决方法：
https://blog.csdn.net/herobacking/article/details/80371242   centos/linux 服务器的内存不够了怎么办？centos用虚拟内存扩展内存

3、参考链接：
https://blog.csdn.net/shuihupo/article/details/80905641    linux 程序被Killed，如何精准查看日志
https://www.cnblogs.com/xybaby/p/8098229.html 我的进程去哪儿了，谁杀了我的进程
