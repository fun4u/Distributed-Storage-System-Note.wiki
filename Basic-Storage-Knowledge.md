# 磁盘：
IOPS，IO per second
 
# 磁盘读写速度：
*             SATA         SSD
* Read       250MB/s     750MB/s
* Write      200MB/s     750MB/s
各种类型的传输接口协议：SATA/NAS/PCIE/NVMe

# Latency与throughoutput:
延时与吞吐， 并非严格的倒数关系， 延时除了与网络传输传输的时间有关，还与端的处理时间有关。同步异步的延时就不一样。 这两个指标是对一个系统而言。

# SSD的写放大的问题：
SSD随机读性能比较好，但是写的时候有一个非常严重的问题。
写入是以一个page为单位写的，一般也就4kb, 然而SSD在写之前需要擦除已有内容（当然也是有GC的)，而擦除是以Block为单位，一般在1M左右，所以SSD存在写入放大的问题。有些方案就是对于顺序写，使用SATA盘就行了，利用SSD来做随机读(混合存储)

