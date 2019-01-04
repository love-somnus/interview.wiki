
![](https://github.com/love-somnus/interview/wiki/1068507269.png)

### 1、强引用

```java
public class Main {

    public static void main(String[] args) {

        //创建一个对象，new出来的对象都是分配在java堆中的
        Sample sample = new Sample();   //sample这个引用就是强引用

        sample = null;  //将这个引用指向空指针,
                        //那么上面那个刚new来的对象就没用任何其它有效的引用指向它了
                        //也就说该对象对于垃圾收集器是符合条件的
                        //因此在接下来某个时间点 GC进行收集动作的时候, 该对象将会被销毁，内存被释放
    }

}

class Sample {

}
```

>强引用这里不得不提一点，我们在我们的代码中经常去new各种对象，这肯定是强引用类型对象，但是否想过你从未去手动把某个引用指向空指针，似乎不用考虑堆中的对象回收问题（堆中的对象只要没引用指向它，就可能gc后会被回收掉），其实了解JVM后很简单的，那是因为**程序计数器、虚拟机栈、本地方法栈3个区域随线程而生、随线程而灭**。线程消亡了，虚拟机栈也没了，那么引用呢，当然也没了，堆中的对象回收迟早的事了。


### 2、软引用(Soft References)

软引用在java.lang.ref包中有与之对应的类java.lang.ref.SoftReference。
重点： **被软引用指向的对象不会被垃圾收集器收集(即使该对象没有强引用指向它)，除非jvm使用内存不够了，才会对这类对象进行销毁，释放内存**。

    软引用所指向的对象，jvm使用内存不够了才会被销毁。

### 3、弱引用(Weak References)

弱引用会被jvm忽略，也就说在GC进行垃圾收集的时候，**如果一个对象只有弱引用指向它，那么和没有引用指向它是一样的效果，jvm都会对它就行果断的销毁，释放内存**。其实这个特性是很有用的，jdk也提供了java.util.WeakHashMap这么一个key为弱引用的Map。

    弱引用所指向的对象，到了gc后就会被销毁。

### 4、虚幻引用(Phantom References)

虚幻应用和弱引用的回收机制差不多，都是可以被随时回收的。但是不同的地方是，它的构造方法必须强制传入ReferenceQueue，因为在jvm回收前(重点： 对，就是回收前，软引用和弱引用都是回收后)，会将PhantomReference对象加入ReferenceQueue中，
    
    还有一点就是PhantomReference.get()方法永远返回空，不管对象有没有被回收。