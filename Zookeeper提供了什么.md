

![](https://github.com/love-somnus/interview/wiki/363338353635342e6a7067.jpg)

![](https://github.com/love-somnus/interview/wiki/QQ图片20190102170018.png)


zookeeper维护一个如下图的文件结构

![](https://github.com/love-somnus/interview/wiki/2018123113.png)

1、每个子目录项如 NameService 都被称作为znode，和文件系统一样，我们能够自由的增加、删除znode，在一个znode下增加、删除子znode，唯一的不同在于znode是可以存储数据的。

有四种类型的znode：

>- **PERSISTENT（持久化目录节点 ）**：客户端与ZooKeeper断开连接后，该节点依旧存在
>- **PERSISTENT_SEQUENTIAL（持久化顺序编号目录节点）** ：客户端与ZooKeeper断开连接后，该节点依旧存在，只是ZooKeeper给该节点名称进行顺序编号
>- E**PHEMERAL（临时目录节点）** ：客户端与ZooKeeper断开连接后，该节点被删除
>- **EPHEMERAL_SEQUENTIAL（临时顺序编号目录节点）** ：客户端与ZooKeeper断开连接后，该节点被删除，只是ZooKeeper给该节点名称进行顺序编号

2、znode可以有子节点目录 (临时节点除外)，并且每个znode可以存储数据zookeeper 的客户端和服务器通信采用长连接方式，每个客户端和服务器通过心跳来保持连接，这个连接状态称为 session，如果 znode是临时节点，这个 session 失效时，znode 也就删除了znode可以被监控，实现上述通知机制

![](https://github.com/love-somnus/interview/wiki/QQ图片20190102170111.png)

客户端注册监听它关心的目录节点，当目录节点发生变化（数据改变、被删除、子目录节点增加删除）时，ZooKeeper会通知客户端。