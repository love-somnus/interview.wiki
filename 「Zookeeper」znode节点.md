
![](https://github.com/love-somnus/interview/wiki/Lusifer201810170011.png)


>- **data**：Znode 存储的数据信息。
>- **ACL**：记录 Znode 的访问权限，即哪些人或哪些 IP 可以访问本节点。
>- **stat**：包含 Znode 的各种元数据，比如事务 ID、版本号、时间戳、大小等等。
>- **child**：当前节点的子节点引用

这里需要注意一点，Zookeeper 是为读多写少的场景所设计。Znode 并不是用来存储大规模业务数据，而是用于存储少量的状态和配置信息，每个节点的数据最大不能超过 1MB。

### ACL（Access Control Lists）
ZooKeeper中定义了5中控制权限：

>- **CREATE**：创建子节点的权限
>- **READ**：获取节点数据和子节点列表的权限
>- **WRITE**：跟新节点数据的权限
>- **DELETE**：删除子节点的权限
>- **ADMIN**：设置节点ACL的权限。

其中CREATE和DELETE这两种权限都是针对子节点的权限控制。