
![](https://github.com/love-somnus/interview/wiki/20190101150459.png)

`ThreadLocal`如果单纯从名字上来看像是“本地线程”这么个意思，只能说这个名字起的确实不太好，很容易让人产生误解，`ThreadLocalVariable`（线程本地变量）应该是个更好的名字。我们先看一下官方对`ThreadLocal`的描述：

>该类提供了线程局部 (thread-local) 变量。这些变量不同于它们的普通对应物，因为访问某个变量（通过其 get 或 set 方法）的每个线程都有自己的局部变量，它独立于变量的初始化副本。`ThreadLocal` 实例通常是类中的`private static` 字段，它们希望将状态与某一个线程（例如，用户 ID 或事务 ID）相关联。


![](https://github.com/love-somnus/interview/wiki/20190101150758.png)


![](https://github.com/love-somnus/interview/wiki/20170321151629896.png)

`ThreadLocal`的实现是这样的：**每个Thread维护一个`ThreadLocalMap`映射表，它用`Entry`来保存K-V结构数据的，但是`Entry`中`key`只能是ThreadLocal对象，这点被`Entry`的构造方法已经限定死了，`value` 是真正需要存储的Object**。

```java
static class ThreadLocalMap {

    /**
     * The entries in this hash map extend WeakReference, using
     * its main ref field as the key (which is always a
     * ThreadLocal object).  Note that null keys (i.e. entry.get()
     * == null) mean that the key is no longer referenced, so the
     * entry can be expunged from table.  Such entries are referred to
     * as "stale entries" in the code that follows.
     */
    static class Entry extends WeakReference<ThreadLocal<?>> {
        /** The value associated with this ThreadLocal. */
        Object value;

        Entry(ThreadLocal<?> k, Object v) {
            super(k);
            value = v;
        }
    }
...
}
```

也就是说 `ThreadLocal`本身并不存储值，它只是作为一个 `key` 来让线程从`ThreadLocalMap` 获取`value`。值得注意的是图中的虚线，表示`ThreadLocalMap`是使用 `ThreadLocal`的弱引用作为 `Key`的，弱引用的对象在 GC 时会被回收。

![](https://github.com/love-somnus/interview/wiki/20190101151117.png)

> - **内存泄漏memory leak **：是指程序在申请内存后，无法释放已申请的内存空间，一次内存泄漏似乎不会有大的影响，但内存泄漏堆积后的后果就是**内存溢出**。 
> - **内存溢出 out of memory** ：没内存可以分配给新的对象了。 

`ThreadLocal`的内部是**ThreadLocalMap**。`ThreadLocalMap`内部是由一个**Entry数组**组成。`Entry`类的构造函数为 **Entry（弱引用的`ThreadLocal`对象， Object value对象）**。因为`Entry`的`key`是一个弱引用的`ThreadLocal`对象，所以在 垃圾回收 之前，将会**清除此`Entry`对象的key**。那么， `ThreadLocalMap` 中就会出现 `key` 为 `null` 的 `Entry`，就**没有办法访问这些 `key` 为 `null` 的 `Entry` 的 `value`。这些 `value` 被`Entry`对象引用**，所以`value`所占内存不会被释放。

下图虚线表示弱引用。`ThreadLocal`对象被GC回收了，那么`key`变成了`null`。`Map`又是通过`key`拿到的`value`的对象。所以，GC在回收了key所占内存后，没法访问到`value`的值，因为需要通过`key`才能访问到`value`对象。另外，如图所示的引用链：**CurrentThread --> Map --> Entry --> value** ，所以，**在当前线程没有被回收的情况下，`value`所占内存也不会被回收**。所以可能会造成了**内存溢出**。

![](https://github.com/love-somnus/interview/wiki/threadlocal.jpg)

虚线表示是**弱引用**。弱引用只要继承`WeakReference<T>`类即可。所以说，当`ThreadLocal`对象被GC回收了以后，`Entry`对象的`key`就变成`null`了。这个时候没法访问到 Object Value了。并且最致命的是：**Entry持有Object value。所以，`value`的内存将不会被释放**。

![](https://github.com/love-somnus/interview/wiki/20190101173204.png)

从表面上看内存泄漏的根源在于使用了弱引用。网上的文章大多着重分析`ThreadLocal`使用了弱引用会导致内存泄漏（其实并不是的，无论用哪种都可能发生内存泄漏），但是另一个问题也同样值得思考：**为什么使用弱引用而不是强引用？**

下面我们分两种情况讨论：

- **key 使用强引用**：引用的`ThreadLocal`的对象被回收了，但是`ThreadLocalMap`还持有`ThreadLocal`的强引用，如果没有手动删除，`ThreadLocal`不会被回收，导致`Entry`内存泄漏。
- **key 使用弱引用**：引用的`ThreadLocal`的对象被回收了，由于`ThreadLocalMap`持有`ThreadLocal`(key)的弱引用，即使没有手动删除，因为gc，`ThreadLocal`(key)也会被回收。但是`value`却不会，所以会发生内存泄漏，除非**调用`ThreadLocal`对象的`get()`,`set()`,`remove()`的时候都会清除线程`ThreadLocalMap`里所有`key`为`null`的`value`，可以避免出现内存泄露**。

比较两种情况，我们可以发现：**由于`ThreadLocalMap`的生命周期跟`Thread`一样长，都会导致内存泄漏**。

因此，可以理解到为什么JDK源码中要把`Entry`对象，用 **弱引用的`ThreadLocal`对象，设计为key**，那是因为要**手动编写代码释放`ThreadLocalMap`中 `key`为`null`的`Entry`对象**。

> 为什么要将`ThreadLocal`设计为弱引用？
>
> 答：因为弱引用的对象的生命周期直到下一次垃圾回收之前被回收。弱引用的对象将会被置为null。我们可以通过**判断弱引用对象是否已经为null，来进行相关的操作**。在`ThreadLocalMap`中，如果键`ThreadLocal`已经被回收，说明`ThreadLocal`对象已经为null，所以其对应的值已经无法被访问到。这个时候，**需要及时手动编写代码清理掉这个键值对，防止内存泄露导致的内存溢出**。

![](https://github.com/love-somnus/interview/wiki/20190101173847.png)

综合上面的分析，我们可以理解`ThreadLocal`内存泄漏的前因后果，那么怎么避免内存泄漏呢？

**每次使用完`ThreadLocal`，都调用它的`remove()`方法，清除数据。**

在使用线程池的情况下，没有及时清理`ThreadLocal`，不仅是内存泄漏的问题，更严重的是可能导致业务逻辑出现问题。所以，使用`ThreadLocal`就跟加锁完要解锁一样，用完就清理。