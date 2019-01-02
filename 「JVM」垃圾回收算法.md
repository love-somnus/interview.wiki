
![](https://raw.githubusercontent.com/wiki/love-somnus/interview/32372f313134323732332e6a7067.jpg)

![](https://raw.githubusercontent.com/wiki/love-somnus/interview/20190102154714.png)

标记清除算法分为两个步骤，标记和清除。 首先将需要回收的对象标记起来，然后统一清除。但是存在两个主要的问题:

>- 标记和清除的效率都不高。
>- 清除之后容易出现不连续内存，当需要分配一个较大内存时就不得不需要进行一次垃圾回收。

标记清除过程如下:


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/1201699-20170728182902571-530629694.png)


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/20190102154505.png)


复制算法是将内存划分为两块大小相等的区域，每次使用时都只用其中一块区域，当发生垃圾回收时会将存活的对象全部复制到未使用的区域，然后对之前的区域进行全部回收。

这样简单高效，而且还不存在标记清除算法中的内存碎片问题，但就是有点浪费内存。

       在新生代会使用该算法。

新生代中分为一个 Eden 区和两个 Survivor 区。通常两个区域的比例是 8:1:1 ，使用时会用到 Eden 区和其中一个 Survivor 区。当发生回收时则会将还存活的对象从 Eden ，Survivor 区拷贝到另一个 Survivor 区，当该区域内存也不足时则会使用分配担保利用老年代来存放内存。

复制算法过程：


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/1201699-20170728183605946-402965209.png)


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/20190102154621.png)

复制算法如果在存活对象较多时效率明显会降低，特别是在老年代中并没有多余的内存区域可以提供内存担保。

所以老年代中使用的时候标记整理算法，它的原理和标记-清除算法类似，只是最后一步的清除改为了将存活对象全部移动到一端，然后再将边界之外的内存全部回收。


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/1201699-20170728185106180-1986627371.png)


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/20190102154241.png)


现代多数的商用 JVM 的垃圾收集器都是采用的分代回收算法，和之前所提到的算法并没有新的内容。

只是将 Java 堆分为了新生代和老年代。由于新生代中存活对象较少，所以采用复制算法，简单高效。

而老年代中对象较多，并且没有可以担保的内存区域，所以一般采用标记-清除或者是标记-整理算法。