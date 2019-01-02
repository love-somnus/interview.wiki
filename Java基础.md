1、HashMap和ConcurrentHashMap的区别 
>①`HashMap`不是线程安全的，而`ConcurrentHashMap`是线程安全的。 
>
>②`ConcurrentHashMap`采用锁分段技术，将整个`Hash`桶进行了分段`segment`，也就是将这个大的数组分成了几个小的片段`segment`，而且每个小的片段`segment`上面都有锁存在，那么在插入元素的时候就需要先找到应该插入到哪一个片段`segment`，然后再在这个片段上面进行插入，而且这里还需要获取`segment`锁。 
>
>③`ConcurrentHashMap`让锁的粒度更精细一些，并发性能更好。

2、HashTable和ConcurrentHashMap的区别

>它们都可以用于多线程的环境，但是当`Hashtable`的大小增加到一定的时候，性能会急剧下降，因为迭代时需要被锁定很长的时间。因为`ConcurrentHashMap`引入了分割(`segmentation`)，不论它变得多么大，仅仅需要锁定map的某个部分，而其它的线程不需要等到迭代完成才能访问`map`。简而言之，在迭代的过程中，`ConcurrentHashMap`仅仅锁定`map`的某个部分，而`Hashtable`则会锁定整个`map`。

3、String,StringBuffer和StringBuilder的区别 
>1、运行速度，或者说是执行速度，在这方面运行速度快慢为：`StringBuilder > StringBuffer > String`。 
>2、线程安全上，`StringBuilder`是线程不安全的，而`StringBuffer`是线程安全的。

>适用场景分析： 
>>  - `String`：适用于少量的字符串操作的情况 
>>  - `StringBuilder`：适用于单线程下在字符缓冲区进行大量操作的情况 
>>  - `StringBuffer`：适用多线程下在字符缓冲区进行大量操作的情况

--------------------
6、**JDK和CGLIB生成动态代理类的区别：**

>`JDK动态代理`只能针对实现了接口的类生成代理（实例化一个类）。此时代理对象和目标对象实现了相同的接口，目标>对象作为代理对象的一个属性，具体接口实现中，可以在调用目标对象相应方法前后加上其他业务处理逻辑。
>`CGLIB`是针对类实现代理，主要是对指定的类生成一个子类（没有实例化一个类），覆盖其中的方法 。
>>Spring AOP应用场景
>>`性能检测，访问控制，日志管理，事务`等。
>>默认的策略是如果目标类实现接口，则使用`JDK动态代理技术`，如果目标对象没有实现接口，则默认会采用CGLIB代理。

7、**强引用，软引用和弱引用的区别**



