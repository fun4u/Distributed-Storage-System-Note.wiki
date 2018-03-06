`Expect`：   
* 对分布式存储与计算的基本理论有比较正确的理解
* 学会Go语言
* 看完相关的Paper
        
           
`MIT6.824`
 * Lesson1: Introduction<br>
        几个关键字: Performance / Fault Tolerance / Consistency / Scalabilty<br>
        以Map-Reduce论文为例，需要从上面几个角度考虑一些基本问题<br>
        Scales Well， 基本是线性扩展<br>
        Performance，瓶颈在哪里? Swithch Bandwith？ 可以将计算local / local disk instead of GFS<br>
        Fault Tolerance, Master出错？ 做一些HA的策略    Worker出错? 断点Rerun，或者网络出错？ 超时重做。还有一些细节问题， 比如负载如何均衡？<br>
        培养一下分布式设计思考问题的习惯， 课后扔了一个用Go来设计MR库的Project。 MIT牛逼。<br>
        有一点非常重要， 对系统的大部分参数要有了解。 cpu，memory, disk, network常见参数，比如SATA/SAS, SSD的read/write性能。然后就能得到整个系统的瓶颈。<br>          

* Lesson3: GFS<br>
    
   
`大规模分布式存储系统`



`开源相关`
  * Leveldb
   
  * Brpc
  

`其他`:
*  `一些关于SSD的理解`<br>
    看了吴忠杰老师关于SSD的pdf，对SSD的特性以及从更底层的层次理解<br>
    SSD的出现带来的最大优势在于规避了传统HDD的随机读带来的IO开销过大问题，然而SSD本身由于在写page之前，需要擦除block的内容，带来所谓的写放大问题。<br>
    其实现在的存储层经常采用的策略是混合存储，同时尽量避免随机写，也就是可以将随机写转换为顺序写，比如将操作日志顺序append到HDD上，或者采用LSM策略，将随机写Merge之后顺序写入到磁盘中去，所以其实这部分操作采用HDD就可以搞定。 同时可以利用SSD来负载读请求频繁的业务。充分利用SSD的随机读的性能优势。<br>

    FAST‘17上有一篇关于 LSM用在SSD上采用的策略， https://zhuanlan.zhihu.com/p/30953751<br>
    这里也考虑到SSD的读写带来的放大问题(与上述的写放大不一致)，导致基于SSD的k-v存储用LSM带来的收益并不好。<br>
    所以这里采用了将Key和Value分开存储的方式。 Key放在LSM中，因为Key的数据量相对来说比较小，所以放在LSM中查询速度会相对比较快(sstable相对分级也会少)。<br>
    而Value这部分数据比较多，可以采用log的形式(这里摒弃了log与data双写的策略)顺序写到SSD中去。可以看到其实也是做了个trade-off，将减小的数据放到LSM中去。<br>
    这样可以获得LSM对key在随机写时带来的良好收益。<br>

*  ` 何登成老师的文章`<br>
    http://hedengcheng.com/?p=892#_Toc415239471<br>
    理论上来说，这篇文章只能算一个入门。 但是感觉现在脑子里有多个分布式系统的基本理论，然而还没有完全落地。 所以争取多总结早点内化沉淀这些知识。<br>
    何老师本身是研究数据库内核的，所以考虑这些问题基本上还是以分布式数据库作为出发点。<br>
    
    还是传统的几个问题 -- CAP<br>
    Consistency : <br>
        将传统的RDBMS扩展到分布式环境，如何保证主备服务器上数据的一致性? <br>
        一般有三种做法， 同步复制/异步复制/半同步，同步带来的问题是在同步的这段时间需要牺牲系统的可用性。异步的问题在于系统的一致性不够。所以其实现在采用半同步会比较多。也就是比如采用一主两备，同时将master上的log同步到两台slave上，只要有一台slave返回了ACK，就可以返回yes给client。 这样做有个好处就是说可以比较好的解决网络抖动带来的同步复制延时过大的问题。<br>
        同时，需要考虑在Master出错之后，谁来做切换主备的问题？ 现有的分布式系统对于这种HA的服务，其实都基本外挂了一个HA集群。这个HA集群用来选举，一般都是基于Paxos协议或者ZAB来做，当然其实ZAB也是multi-paxos的变种。 那HA设备如何来发现原来的Master不可用了呢？ 第一直觉是heartbea，然而在分布式环境下，尤其是异步网络中，采用心跳来做状态检测是极其不靠谱的，因为会有很多网络出错的可能，包括数据丢包，或者延时到达等等。这种网络错误可能会掩盖机器本身宕机的事实。所以很难对一个节点是否真的出错了达成一致。 正确做法其实是采用Lease，也就是租约机制。 这是一个非常重要的策略。<br>
        
    Partition：<br>
        因为本身Paxos是可以解决分区容错的，是否可以说，如果上面问题解决了，这个基于Paxos+Lease的RSM(Replicated State Machine)的分布式数据库就能实现分区可用了呢？但是这边我觉得，因为只是HA本身做了Paxos，所以只是选主的集群有分区容错的功能，但是如果想要对日志同步的Master和Slave也能做到分区容错的话，是否必须采用基于Paxos的日志复制才能做到呢？ 也就是说两个Paxos集群同时run，一个是HA，一个是日志复制。<br>
        
     Availability ：<br>
         性能基本也提到了，延时是必须的。但是采用了半同步复制，可以消除瞬时网络抖动问题。<br>
         当然还有一些其他的优化办法： 同步转异步？ 使用CAS等。<br>
         
    附加问题：<br>
        这个问题其实比较明显， 也就是说Master在向Slave同步log之后，自己可能直接宕机了，没有将log在本地持久化。 <br>
        那么在HA切换Master以及原Master复活之后该怎么做？ <br>
        正常做法，就是让原Master来从原Slave做数据新的同步呀。<br>
        这种叫做日志对齐， 任何做数据同步的集群都要做的。<br>
      
* 关于page Cache与BufferCache<br>
       我的理解是BufferCache是针对于磁盘块数据缓存而言<br>
       补充说一点Linux内核的基础知识， 对于read/write等系统调用， 首先数据会从磁盘块调用到内核缓冲区， 这里我理解的是bufferCache,之后再从BufferCache调到用户空间。<br> 
       Direct-IO其实可以理解为不需要这个Cache了, 很多系统会这样做，因为这个Cache是有好处(文件预读利用局部性)，但是掉电之后反而会带来一致性的问题。（没有能及时flush到磁盘上。<br>


* 论文: Oceanbase内存事务引擎<br>

* 对NVMe的理解<br>
       首先： SATA与PCIE是两种不同的总线标准，
       SATA(Serial ATA)是从IDE/ATA发展而来， SAS是Serial SCSI
       SATA其实有两种模式， 一种是传统的模式，另外一种叫AHCI模式。
       出现ssd之后， 最早期是用AHCI比较多。
       后来出现PCIe之后， 开始大力发展基于PCIe的NVMe接口模式来连接ssd.
       NVMe的一大优势就是低延迟。这主要是因为流线型的存储堆栈，NVMe无需读取寄存器就可以发出命令。AHCI的每个命令都需要读取4个不可缓存寄存器，从而导致大约2.5μs的额外延迟。
       参考： https://forum.51nb.com/thread-1670848-1-1.html     <br>
       NVM跟NVMe完全是两个东西, NVM是not voltile memory, 是一种基于PCM/RRAM等介质的非易失性存储。
       SSD基于nand flash比较多。NVM(PCM等)特点就是非易失性， 速度介于DRAM与SSD之间。 但是读写不均衡，写latency很大，比DRAM大很多。 功耗比较低。
       而且NVM主要作为内存这样的字节设，与DRAM做混合存储(平行或者二级)。 ssd是块设备，DRAM是字节设备（按字节地址寻址).
    

* 强同步刷盘<br>
这是工业界正常的做法，考虑到数据在内存中的一致性。 (万一丢失就gg)
等到操作系统的buff cache写满再flush到磁盘，可能要跪。。
这里有个自己的理解：Direct IO与LSM的关系
LSM是对数据合并提交，将随机写转化为顺序写，提高写性能。 但是LSM之前还是会采用WAL策略的。
Direct IO的本质是废掉 buffer cache，做到我上层应用想持久化数据的时候， OS必须要第一时间给我做到。
所以两种技术看起来是对立的关系，但实际上是两层的关系，一个站在应用层看，一个站在OS层看。
LSM提交的log也好，或者是合并的写操作也好，当我需要写入磁盘的时候，可能都会需要使用Direct IO技术保证快速写入。


* 保证数据一致性的策略：原子操作 Vs 锁<br>
两者都能做多线程的互斥操作，原子操作的性能要好于锁。但是支持的范围不如锁。
简单变量操作用atomic 代替 mutex.

* Linux Storage Stack <br>
对于做存储的人而言，无论是做哪一层，对Linux的存储协议栈要有一定了解。
深入Linux内核 这本书讲的很清晰。
Linux Storage，主要从上层到下层走，从VFS ->  File System  ->  Page Cache  -> Generic Block -> I/O Schedule -> Block Device Driver -> Block, 这个是对Linux传统的SAS接口而言的，驱动这一层分成SCSI三层，参考： http://blog.51cto.com/alanwu/1689131 <br>
驱动层(I/O控制器) <-HBA-> (SAS, PCIE) -> 磁盘控制器。 如果下层接的是SSD，那么还需要FTL和SSD控制器， 当然这些属于SSD设备内部的东西。
VFS，用来屏蔽下层的FS的差异，向应用层提供统一的接口，这里有四个概念， super block,  Inode, Dentry, File, 这些概念与FS层对应。<br>
File System，说白了就是给你一些磁盘硬件，需要用软件来对这些磁盘管理，如何分区啊， 每一块是干啥用的啊等等，所以这一层其实是管理层， 是逻辑上对物理磁盘的管理，这一层不是硬件的概念。这一层有几个重要概念： 
参考： https://tech.meituan.com/about-desk-io.html?hmsr=toutiao.io&utm_medium=toutiao.io&utm_source=toutiao.io?hmsr=toutiao.io&utm_medium=toutiao.io&utm_source=toutiao.io
