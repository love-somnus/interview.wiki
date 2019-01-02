最典型集群模式： **Master/Slave** 模式（主备模式）。在这种模式中，通常 **Master**服务器作为主服务器提供写服务，其他的 **Slave** 服务器从服务器通过异步复制的方式获取 **Master** 服务器最新的数据提供读服务。

但是，在 ZooKeeper 中没有选择传统的 **Master/Slave** 概念，而是引入了**Leader**、**Follower** 和 **Observer** 三种角色。如下图所示


![](https://github.com/love-somnus/interview/wiki/393630323736322e6a7067.jpg)

ZooKeeper 集群中的所有机器通过一个 **Leader** 选举过程来选定一台称为 “**Leader**” 的机器，**Leader** 既可以为客户端提供写服务又能提供读服务。除了 **Leader** 外，**Follower** 和 **Observer** 都只能提供读服务。**Follower** 和 **Observer** 唯一的区别在于 **Observer** 机器不参与 **Leader** 的选举过程，也不参与写操作的“过半写成功”策略，因此 **Observer** 机器可以在不影响写性能的情况下提升集群的读性能。

![](https://github.com/love-somnus/interview/wiki/687474703a2f2f6d792.jpg)

当 **Leader** 服务器出现网络中断、崩溃退出与重启等异常情况时，ZAB 协议就会进人恢复模式并选举产生新的**Leader**服务器。这个过程大致是这样的：

>1. **Leader election**（选举阶段）：节点在一开始都处于选举阶段，只要有一个节点得到超半数节点的票数，它就可以当选准 **leader**。
>2. **Discovery**（发现阶段）：在这个阶段，**followers** 跟准 **leader** 进行通信，同步 **followers** 最近接收的事务提议。
>3. **Synchronization**（同步阶段）:同步阶段主要是利用 leader 前一阶段获得的最新提议历史，同步集群中所有的副本。同步完成之后 准 **leader** 才会成为真正的 **leader**。
>4. **Broadcast**（广播阶段） 到了这个阶段，Zookeeper 集群才能正式对外提供事务服务，并且 **leader** 可以进行消息广播。同时如果有新的节点加入，还需要对新节点进行同步。