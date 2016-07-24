## 分布式系统
分布在不同的节点上，通过网络协同工作的系统叫做分布式系统。

## CAP 解释
* Consistency（一致性） all nodes see the same data at the same time.

> 更新操作成功并返回客户端完成后，分布式的所有节点在同一时间的数据完全一致。

* Availability（可用性） reads and writes always succeed.

> 读和写操作都能成功。

* Partition tolerance（分区容错性） the system continues to operate despite arbitrary message loss or failure of part of the system.

> 在出现网络故障导致分布式系统节点间不能通信时，系统能够继续服务。

## 引用
* [分布式系统设计权衡之 CAP](http://blog.jobbole.com/103754/)