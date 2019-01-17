![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122905.png)

之前写过一篇文章（[Redis分布式锁的实现原理](https://github.com/love-somnus/interview/wiki/Redis%E5%88%86%E5%B8%83%E5%BC%8F%E9%94%81%E7%9A%84%E5%AE%9E%E7%8E%B0%E5%8E%9F%E7%90%86)），给大家说了一下Redisson这个开源框架是如何实现Redis分布式锁原理的，这篇文章再给大家聊一下ZooKeeper实现分布式锁的原理。

同理，我是直接基于比较常用的Curator这个开源框架，聊一下这个框架对ZooKeeper（以下简称zk）分布式锁的实现。

一般除了大公司是自行封装分布式锁框架之外，建议大家用这些开源框架封装好的分布式锁实现，这是一个比较快捷省事儿的方式。

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122906.png)

接下来我们一起来看看，多客户端获取及释放zk分布式锁的整个流程及背后的原理。

首先大家看看下面的图，如果现在有两个客户端一起要争抢zk上的一把分布式锁，会是个什么场景？

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122907.png)

如果大家对zk还不太了解的话，建议先自行百度一下，简单了解点基本概念，比如zk有哪些节点类型等等。

参见上图。zk里有一把锁，这个锁就是zk上的一个节点。然后呢，两个客户端都要来获取这个锁，具体是怎么来获取呢？

咱们就假设**客户端A**抢先一步，对zk发起了加分布式锁的请求，这个加锁请求是用到了zk中的一个特殊的概念，叫做“**临时顺序节点**”。

简单来说，就是直接在"my_lock"这个锁节点下，创建一个顺序节点，这个顺序节点有zk内部自行维护的一个节点序号。

比如说，第一个客户端来搞一个顺序节点，zk内部会给起个名字叫做：xxx-000001。然后第二个客户端来搞一个顺序节点，zk可能会起个名字叫做：xxx-000002。大家注意一下，最后一个数字都是依次递增的，从1开始逐次递增。zk会维护这个顺序。

所以这个时候，假如说**客户端**A先发起请求，就会搞出来一个顺序节点，大家看下面的图，Curator框架大概会弄成如下的样子：

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122908.png)

大家看，**客户端A**发起一个加锁请求，先会在你要加锁的node下搞一个临时顺序节点，这一大坨长长的名字都是Curator框架自己生成出来的。

然后，那个最后一个数字是"1"。大家注意一下，因为**客户端A**是第一个发起请求的，所以给他搞出来的顺序节点的序号是"1"。

接着**客户端A**创建完一个顺序节点。还没完，他会查一下"my_lock"这个锁节点下的所有子节点，并且这些子节点是按照序号排序的，这个时候他大概会拿到这么一个集合：

```
[
 "_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000001"
]
```

接着**客户端A**会走一个关键性的判断，就是说：唉！兄弟，这个集合里，我创建的那个顺序节点，是不是排在第一个啊？

如果是的话，那我就可以加锁了啊！因为明明我就是第一个来创建顺序节点的人，所以我就是第一个尝试加分布式锁的人啊！

bingo！加锁成功！大家看下面的图，再来直观的感受一下整个过程。

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122909.png)

接着假如说，**客户端A**都加完锁了，**客户端B**过来想要加锁了，这个时候他会干一样的事儿：先是在"my_lock"这个锁节点下创建一个临时顺序节点，此时名字会变成类似于：

```
[
 "_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000002"
]
```

大家看看下面的图：

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122910.png)

**客户端B**因为是第二个来创建顺序节点的，所以zk内部会维护序号为"2"。

接着**客户端B**会走加锁判断逻辑，查询"my_lock"锁节点下的所有子节点，按序号顺序排列，此时他看到的类似于：

```
[
 "_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000001"
 "_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000002"
]
```

同时检查自己创建的顺序节点，是不是集合中的第一个？

明显不是啊，此时第一个是**客户端A**创建的那个顺序节点，序号为"01"的那个。所以加锁失败！

加锁失败了以后，**客户端B**就会通过ZK的API对他的顺序节点的上**一个顺序节点加一个监听器**。zk天然就可以实现对某个节点的监听。

如果大家还不知道zk的基本用法，可以百度查阅，非常的简单。**客户端B**的顺序节点是：

```
"_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000002"
```

他的上一个顺序节点，不就是下面这个吗？

```
"_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000001"
```

即**客户端A**创建的那个顺序节点！

所以，**客户端B**会对：

```
"_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000001"
```

这个节点**加一个监听器，监听这个节点是否被删除等变化**！大家看下面的图。

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122911.png)

接着，**客户端A**加锁之后，可能处理了一些代码逻辑，然后就会释放锁。那么，释放锁是个什么过程呢？

其实很简单，就是把自己在zk里创建的那个顺序节点，也就是：

```
"_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000001"
```

这个节点给删除。

**删除了那个节点之后，zk会负责通知监听这个节点的监听器**，也就是**客户端B**之前加的那个监听器，说：兄弟，你监听的那个节点被删除了，有人释放了锁。


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122912.png)


此时**客户端B**的监听器感知到了上一个顺序节点被删除，也就是排在他之前的某个客户端释放了锁。

此时，就会通知**客户端B**重新尝试去获取锁，也就是获取"my_lock"节点下的子节点集合，此时为：

```
[
 "_c_0abad917-53a6-4ed9-ac96-bfac3327be0d-lock-0000000002"
]
```

集合里此时只有**客户端B**创建的唯一的一个顺序节点了！

然后呢，**客户端B**判断自己居然是集合中的第一个顺序节点，bingo！可以加锁了！直接完成加锁，运行后续的业务代码即可，运行完了之后再次释放锁。

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122913.png)


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/2018122914.png)

其实如果有**客户端C**、**客户端D**等N个客户端争抢一个zk分布式锁，原理都是类似的。

大家都是上来直接创建一个锁节点下的一个接一个的临时顺序节点，如果自己不是第一个节点，就对自己上一个节点加监听器，只要上一个节点释放锁，自己就排到前面去了，相当于是一个排队机制。

而且用临时顺序节点的另外一个用意就是，如果**某个客户端创建临时顺序节点之后，不小心自己宕机了也没关系，zk感知到那个客户端宕机，会自动删除对应的临时顺序节点，相当于自动释放锁，或者是自动取消自己的排队**。

最后，咱们来看下用Curator框架进行加锁和释放锁的一个过程：

```java
//定义锁节点名称
InterProcessMutex lock = InterProcessMutex(clinet, "/lock/my_lock");

lock.acquire();

//业务代码逻辑

lock.release();

```

其实用开源框架就是这点好，方便。这个Curator框架的zk分布式锁的加锁和释放锁的实现原理，其实就是上面我们说的那样子。

但是如果你要手动实现一套那个代码的话。还是有点麻烦的，要考虑到各种细节，异常处理等等。所以大家如果考虑用zk分布式锁，可以参考下本文的思路。

### 补充（curator可重入锁机制）

- **加锁**
```java
// 代码进入：InterProcessMutex.java
private boolean internalLock(long time, TimeUnit unit) throws Exception {
        /*
           Note on concurrency: a given lockData instance
           can be only acted on by a single thread so locking isn't necessary
        */
        Thread currentThread = Thread.currentThread();

        LockData lockData = threadData.get(currentThread);
        if ( lockData != null ){
            // re-entering
            lockData.lockCount.incrementAndGet();
            return true;
        }
        String lockPath = internals.attemptLock(time, unit, getLockNodeBytes());
        if ( lockPath != null ){
            LockData newLockData = new LockData(currentThread, lockPath);
            threadData.put(currentThread, newLockData);
            return true;
        }
        return false;
    }
```

每个InterProcessMutex实例，都会**持有一个ConcurrentMap类型的threadData对象，以线程对象作为Key，以LockData作为Value值**。通过判断当前线程threadData是否有值，如果有，则表示线程可以重入该锁，于是将**lockData的lockCount进行累加**；如果没有，则进行锁的抢夺。
**internals.attemptLock方法返回lockPath!=null时**，表明了该线程已经成功持有了这把锁，于是乎LockData对象被new了出来，并存放到threadData中。

- **释放锁**

```java
// 代码进入：InterProcessMutex.java
    public void release() throws Exception{
        Thread currentThread = Thread.currentThread();
        LockData lockData = threadData.get(currentThread);
        if ( lockData == null ){
            throw new IllegalMonitorStateException("You do not own the lock: " + basePath);
        }

        int newLockCount = lockData.lockCount.decrementAndGet();
        if ( newLockCount > 0 ){
            return;
        }
        if ( newLockCount < 0 ){
            throw new IllegalMonitorStateException("Lock count has gone negative for lock: " + basePath);
        }
        try{
            internals.releaseLock(lockData.lockPath);
        }
        finally{
            threadData.remove(currentThread);
        }
    }
```

>- 减少重入锁的计数`int newLockCount = lockData.lockCount.decrementAndGet();`，直到变成0。
>- 释放锁，即移除移除Watchers & 删除创建的节点
>- 从threadData中，删除自己线程的缓存