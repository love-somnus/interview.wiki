- 可见性：一个线程对共享变量值的修改，能够及时的被其它线程看到。
- 共享变量：如果一个变量在多个线程的工作内存中都存在副本，那么这个变量就是这几个线程的共享变量。

所有的变量都存储在主内存中

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/93.png)

所有的变量都存储在主内存中，每个线程都有自己独立的工作内存，里面保存该线程使用到的变量的副本（主内存中该变量的一份拷贝）

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/94.png)


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/95.png)

- 线程对共享变量的所有操作都必须在自己的工作内存中进行，不能直接从主内存中读写。
- 不同线程之间无法直接访问其他线程工作内存中的变量，线程间变量值的传递需要通过主内存来完成。

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/96.png)

线程1对共享变量的修改要想被线程2及时看到，必须要经过如下2个步骤：

- 把工作内存1中更新过的共享变量刷新到主内存中
- 将主内存中最新的共享变量的值更新到工作内存2中

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/97.png)


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/98.png)

- 线程修改后的共享变量值能够及时从工作内存刷新到主内存中
- 其它线程能够及时把共享变量的最新值从主内存更新到自己的工作内存中

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/99.png)

Java语言层面支持的可见性实现方式：

- synchronized
- volatile

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/100.png)

### `synchronized`能够实现：

- 原子性（同步）
- 可见性

### JVM关于`synchronized`的两条规定：

- 线程解锁前，必须把共享变量的最新值刷新到主内存中
- 线程加锁时，将清空工作内存中共享变量的值，从而使用共享变量时需要从主内存中重新读取最新的值（注意：加锁与解锁需要是同一把锁）

### 线程执行互斥代码的过程：

- 获得互斥锁
- 清空工作内存
- 从主内存拷贝变量的最新副本到工作内存
- 执行代码
- 将更改后的共享变量的值刷新到主内存中
- 释放互斥锁

### 导致共享变量在线程间不可见的原因：

- 线程的交叉执行
- 重排序结合线程交叉执行
- 共享变量更新后的值没有再工作内存与主内存间及时更新

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/101.png)

### `volatile`关键字：

- 能够保证`volatile`变量的可见性
- 不能保证`volatile`变量复合操作的原子性

**`volatile`如何实现内存可见性：**
深入来说：通过假如内存屏障和禁止重排序优化来实现的。

- 对`volatile`变量执行写操作时，会在写操作后加入一条store屏障指令
- 对`volatile`变量执行读操作时，会在读操作前加入一条load屏障指令

通俗的讲：`volatile`变量在每次被线程访问时，都强迫从主内存中重读该变量的值，
而当该变量发生变化时，又会强迫线程将最新的值刷新到主内存中。
这样任何时刻，不同的线程总能看到该变量的最新值。

### 线程写`volatile`变量的过程：

- 改变线程工作内存中`volatile`变量副本的值
- 将改变后的副本的值从工作内存刷新到主内存

### 线程读`volatile`变量的过程：

- 从主内存中读取`volatile`变量的最新值到线程的工作内存中
- 从工作内存中读取`volatile`变量的副本

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/102.png)

### 要在多线程中安全的使用`volatile`变量，必须同时满足：

①对变量的写入操作不依赖当前值

- 不满足：number+、count=count*5 等
- 满足： boolean变量、记录温度变化的变量等

②该变量没有包含在具有其它变量的不变式中

- 不满足：不变式low<up

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/103.png)

- `volatile`不需要加锁，比`synchronized`更轻量级，不会阻塞线程

- 从内存可见性角度讲，`volatile`读相当于加锁，`volatile`写相当于解锁

- `synchronized`既能保证可见性，又能保证原子性，而`volatile`只能保证可见性，无法保证原子性