什么是ABA呢？假设内存中有一个值为A的变量，存储在地址V当中。

![](https://github.com/love-somnus/interview/20190121112638.png)

此时有三个线程想使用CAS的方式更新这个变量值，每个线程的执行时间有略微的偏差。**线程1和线程2已经获得当前值，线程3还未获得当前值**。

![](https://github.com/love-somnus/interview/20190121112752.png)

接下来，**线程1先一步执行成功，把当前值成功从A更新为B；同时线程2因为某种原因被阻塞住，没有做更新操作；线程3在线程1更新之后，获得了当前值B**。

![](https://github.com/love-somnus/interview/20190121112850.png)

再之后，线程2仍然处于阻塞状态，线程3继续执行，**成功把当前值从B更新成了A**。

![](https://github.com/love-somnus/interview/20190121112939.png)

最后，线程2终于恢复了运行状态，由于阻塞之前已经获得了“当前值”A，并且经过compare检测，**内存地址V中的实际值也是A，所以成功把变量值A更新成了B**。

![](https://github.com/love-somnus/interview/20190121113032.png)

这个过程中，线程2获取到的变量值A是一个旧值，尽管和当前的实际值相同，但**内存地址V中的变量已经经历了A->B->A的改变**。

