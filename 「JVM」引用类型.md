
![](https://github.com/love-somnus/interview/wiki/1068507269.png)

### 强引用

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

### 软引用(Soft References)

软引用在java.lang.ref包中有与之对应的类java.lang.ref.SoftReference。
重点： **被弱引用指向的对象不会被垃圾收集器收集(即使该对象没有强引用指向它)，除非jvm使用内存不够了，才会对这类对象进行销毁，释放内存**。


### 弱引用(Weak References)

弱引用会被jvm忽略，也就说在GC进行垃圾收集的时候，**如果一个对象只有弱引用指向它，那么和没有引用指向它是一样的效果，jvm都会对它就行果断的销毁，释放内存**。其实这个特性是很有用的，jdk也提供了java.util.WeakHashMap这么一个key为弱引用的Map。

### 虚幻引用(Phantom References)

虚幻应用和弱引用的回收机制差不多，都是可以被随时回收的。但是不同的地方是，它的构造方法必须强制传入ReferenceQueue，因为在jvm回收前(重点： 对，就是回收前，软引用和弱引用都是回收后)，会将PhantomReference对象加入ReferenceQueue中; 还有一点就是PhantomReference.get()方法永远返回空，不管对象有没有被回收。