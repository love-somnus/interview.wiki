### 引用计数算法

给对象中添加一个引用计数器，每当有一个地方引用它，计数器就加1；当引用失效，计数器就减1；任何时候计数器为0的对象就是不可能再被使用的。

这个方法实现简单，效率高，但是目前主流的虚拟机中并没有选择这个算法来管理内存，其最主要的原因是**它很难解决对象之间相互循环引用的问题。 所谓对象之间的相互引用问题**，如下面代码所示：除了对象objA 和 objB 相互引用着对方之外，这两个对象之间再无任何引用。但是他们因为互相引用对方，导致它们的引用计数器都不为0，于是引用计数算法无法通知 GC 回收器回收他们。

```java
public class ReferenceCountingGc {
    private Object instance = null;
    private static final int _1MB = 1024 * 1024;
    /** 这个成员属性唯一的作用就是占用一点内存 */
    private byte[] bigSize = new byte[2 * _1MB];
    
    public static void main(String[] args) {
        ReferenceCountingGc objA = new ReferenceCountingGc();
	ReferenceCountingGc objB = new ReferenceCountingGc();
	objA.instance = objB;
	objB.instance = objA;
	objA = null;
	objB = null;
    }
}
```

添加的参数：`-XX:+PrintGCDetails`看下运行结果：
```
[GC 4417K->288K(61440K), 0.0013498 secs]
[Full GC 288K->194K(61440K), 0.0094790 secs]
```
看到，两个对象相互引用着，但是虚拟机还是把这两个对象回收掉了，这也说明虚拟机并不是通过引用计数法来判定对象是否存活的。

### 可达性分析算法

这个算法的基本思想就是通过一系列的称为 **“GC Roots” 的对象作为起点，从这些节点开始向下搜索，节点所走过的路径称为引用链**，当一个对象到 GC Roots 没有任何引用链相连的话，则证明此对象是不可用的。


![](https://raw.githubusercontent.com/wiki/love-somnus/interview/20190104002.png)

**由图可知，obj8、obj9、obj10都没有到GCRoots对象的引用链，即便obj9和obj10之间有引用链，他们还是会被当成垃圾处理，可以进行回收。**

在Java语言中，可作为GC Roots的对象包括下面几种：
> - 虚拟机栈中引用的对象（栈帧中的本地变量表）； 
> - 方法区中类静态属性或常量引用的对象； 
> - 本地方法栈中JNI（Native方法）引用的对象。

即使在可达性分析算法中不可达的对象，也并非是“非死不可”，这时候它们暂时处于“缓刑”阶段，**要真正宣告一个对象死亡，至少要经历两次标记过程**。

> - 第一次标记：如果对象在进行可达性分析后发现没有与GC Roots相连接的引用链，那它将会被第一次标记；
> - 第二次标记：第一次标记后接着会进行一次筛选，筛选的条件是此对象是否有必要执行finalize()方法。在finalize()方法中没有重新与引用链建立关联关系的，将被进行第二次标记。

  **第二次标记成功的对象将真的会被回收，如果对象在finalize()方法中重新与引用链建立了关联关系，那么将会逃离本次回收，继续存活。**