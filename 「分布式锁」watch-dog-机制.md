### 背景

据[Redisson官网](https://www.bookstack.cn/read/redisson-doc-cn/overview.md)的介绍，Redisson是一个Java Redis客户端，与Spring 提供给我们的 `RedisTemplate `工具没有本质的区别，可以把它看做是一个功能更强大的客户端（虽然官网上声称`Redisson`不只是一个Java Redis客户端）

我想我们用到 `Redisson` 最多的场景一定是分布式锁，一个基础的分布式锁具有三个特性：

1. 互斥：在分布式高并发的条件下，需要保证，同一时刻只能有一个线程获得锁，这是最最基本的一点。
2. 防止死锁：在分布式高并发的条件下，比如有个线程获得锁的同时，还没有来得及去释放锁，就因为系统故障或者其它原因使它无法执行释放锁的命令,导致其它线程都无法获得锁，造成死锁。
3. 可重入：我们知道`ReentrantLock`是可重入锁，那它的特点就是同一个线程可以重复拿到同一个资源的锁。

实现的方案有很多，这里，就以我们平时在网上常看到的redis分布式锁方案为例，来对比看看 `Redisson` 提供的分布式锁有什么高级的地方。

### 普通的 Redis 分布式锁的缺陷

我们在网上看到的redis分布式锁的工具方法，大都满足互斥、防止死锁的特性，有些工具方法会满足可重入特性。

如果只满足上述3种特性会有哪些隐患呢？redis分布式锁无法自动续期，比如，一个锁设置了1分钟超时释放，如果拿到这个锁的线程在一分钟内没有执行完毕，那么这个锁就会被其他线程拿到，可能会导致严重的线上问题，我已经在秒杀系统故障排查文章中，看到好多因为这个缺陷导致的超卖了。

### Redisson 提供的分布式锁

[![QQ-20211215173815.jpg](https://i.postimg.cc/0Np51gzf/QQ-20211215173815.jpg)](https://postimg.cc/McpJ1FbM)

`Redisson `锁的加锁机制如上图所示，线程去获取锁，获取成功则执行lua脚本，保存数据到redis数据库。

如果获取失败: 一直通过while循环尝试获取锁(可自定义等待时间，超时后返回失败)，获取成功后，执行lua脚本，保存数据到redis数据库。

`Redisson`提供的分布式锁是支持锁自动续期的，也就是说，如果线程仍旧没有执行完，那么`Redisson`会自动给redis中的目标key延长超时时间，这在`Redisson`中称之为 `Watch Dog 机制`。

同时 `Redisson` 还有`公平锁`、`读写锁`的实现。

使用样例如下，附有方法的详细机制释义

- 普通的可重入锁

```java
RLock lock = redissonClient.getLock("generalLock");
// 拿锁失败时会不停的重试
// 具有Watch Dog 自动延期机制 默认续30s 每隔30/3=10 秒续到30s
lock.lock();
```

[![QQ-20211215185455.png](https://i.postimg.cc/4nCkPgtt/QQ-20211215185455.png)](https://postimg.cc/XBgzNts7)

```java
// 拿锁失败时会不停的重试
// 没有Watch Dog ，10s后自动释放
lock.lock(10, TimeUnit.SECONDS);
```

[![QQ-20211215190155.png](https://i.postimg.cc/cJTvbDF6/QQ-20211215190155.png)](https://postimg.cc/p9hV9Bbt)

```java
// 尝试拿锁10s后停止重试,返回false
// 具有Watch Dog 自动延期机制 默认续30s
boolean locked = lock.tryLock(10, TimeUnit.SECONDS);
```

[![QQ-20211215190708.png](https://i.postimg.cc/ZnN7HyJY/QQ-20211215190708.png)](https://postimg.cc/ctsB4CKP)

```java
// 尝试拿锁10s后停止重试,返回false
// 没有Watch Dog ，20s后自动释放
boolean locked = lock.tryLock(10, 20, TimeUnit.SECONDS);
```

[![QQ-20211215190524.png](https://i.postimg.cc/gkwBcQRF/QQ-20211215190524.png)](https://postimg.cc/xc2Ptstt)



- 公平锁

```java
//保证 Redisson 客户端线程将以其请求的顺序获得锁
RLock fairLock = redissonClient.getFairLock("fairLock");
```

- 读写锁

```java
//没错与JDK中ReentrantLock的读写锁效果一样
RReadWriteLock readWriteLock = redissonClient.getReadWriteLock("readWriteLock");
readWriteLock.readLock().lock();
readWriteLock.writeLock().lock();
```

### watch dog 的自动延期机制

如果拿到分布式锁的节点宕机，且这个锁正好处于锁住的状态时，会出现锁死的状态，为了避免这种情况的发生，锁都会设置一个过期时间。这样也存在一个问题，加入一个线程拿到了锁设置了`30s`超时，在`30s`后这个线程还没有执行完毕，锁超时释放了，就会导致问题，Redisson给出了自己的答案，就是 `watch dog 自动延期机制`。

> `Redisson`提供了一个监控锁的`看门狗`，它的作用是在`Redisson`实例被关闭前，不断的延长锁的有效期，也就是说，如果一个拿到锁的线程一直没有完成逻辑，那么看门狗会帮助线程不断的延长锁超时时间，锁不会因为超时而被释放。

默认情况下，看门狗的续期时间是`30s`，也可以通过修改`Config.lockWatchdogTimeout`来另行指定。

另外`Redisson` 还提供了可以指定`leaseTime`参数的加锁方法来指定加锁的时间。超过这个时间后锁便自动解开了，不会延长锁的有效期。

#### watch dog 核心源码解读

[![QQ-20211215191410.png](https://i.postimg.cc/FzjtR6dx/QQ-20211215191410.png)](https://postimg.cc/K3vppJ5K)

`scheduleExpirationRenewal` 方法开启监控：

```java
private void scheduleExpirationRenewal(long threadId) {
    ExpirationEntry entry = new ExpirationEntry();
    //将线程放入缓存中
    ExpirationEntry oldEntry = EXPIRATION_RENEWAL_MAP.putIfAbsent(getEntryName(), entry);
    //第二次获得锁后 不会进行延期操作
    if (oldEntry != null) {
        oldEntry.addThreadId(threadId);
    } else {
        entry.addThreadId(threadId);
        
        // 第一次获得锁 延期操作
        renewExpiration();
    }
}

// 进入 renewExpiration()
private void renewExpiration() {
    ExpirationEntry ee = EXPIRATION_RENEWAL_MAP.get(getEntryName());
    //如果缓存不存在，那不再锁续期
    if (ee == null) {
        return;
    }
    
    Timeout task = commandExecutor.getConnectionManager().newTimeout(new TimerTask() {
        @Override
        public void run(Timeout timeout) throws Exception {
            ExpirationEntry ent = EXPIRATION_RENEWAL_MAP.get(getEntryName());
            if (ent == null) {
                return;
            }
            Long threadId = ent.getFirstThreadId();
            if (threadId == null) {
                return;
            }
            
            //执行lua 进行续期
            RFuture<Boolean> future = renewExpirationAsync(threadId);
            future.onComplete((res, e) -> {
                if (e != null) {
                    log.error("Can't update lock " + getName() + " expiration", e);
                    return;
                }
                
                if (res) {
                    //延期成功，继续循环操作
                    renewExpiration();
                }
            });
        }
        //每隔internalLockLeaseTime/3=10秒检查一次
    }, internalLockLeaseTime / 3, TimeUnit.MILLISECONDS);
    
    ee.setTimeout(task);
}

//lua脚本 执行包装好的lua脚本进行key续期
protected RFuture<Boolean> renewExpirationAsync(long threadId) {
    return evalWriteAsync(getName(), LongCodec.INSTANCE, RedisCommands.EVAL_BOOLEAN,
            "if (redis.call('hexists', KEYS[1], ARGV[2]) == 1) then " +
                    "redis.call('pexpire', KEYS[1], ARGV[1]); " +
                    "return 1; " +
                    "end; " +
                    "return 0;",
            Collections.singletonList(getName()),
            internalLockLeaseTime, getLockName(threadId));
}
```

### 关键结论

上述源码读过来我们可以记住几个关键情报：

1. watch dog 在当前节点存活时每`10s`给分布式锁的key续期 `30s`；
2. watch dog 机制启动，且代码中没有释放锁操作时，watch dog 会不断的给锁续期；
3. 从可2得出，如果程序释放锁操作时因为异常没有被执行，那么锁无法被释放，所以释放锁操作一定要放到 `finally {} `中；

看到3的时候，可能会有人有疑问，如果释放锁操作本身异常了，watch dog 还会不停的续期吗？下面看一下释放锁的源码，找找答案。

```java
// 锁释放
public void unlock() {
    try {
        get(unlockAsync(Thread.currentThread().getId()));
    } catch (RedisException e) {
        if (e.getCause() instanceof IllegalMonitorStateException) {
            throw (IllegalMonitorStateException) e.getCause();
        } else {
            throw e;
        }
    }
}

// 进入 unlockAsync(Thread.currentThread().getId()) 方法 入参是当前线程的id
public RFuture<Void> unlockAsync(long threadId) {
    RPromise<Void> result = new RedissonPromise<Void>();
    //执行lua脚本 删除key
    RFuture<Boolean> future = unlockInnerAsync(threadId);

    future.onComplete((opStatus, e) -> {
        // 无论执行lua脚本是否成功 执行cancelExpirationRenewal(threadId) 方法来删除EXPIRATION_RENEWAL_MAP中的缓存
        cancelExpirationRenewal(threadId);

        if (e != null) {
            result.tryFailure(e);
            return;
        }

        if (opStatus == null) {
            IllegalMonitorStateException cause = new IllegalMonitorStateException("attempt to unlock lock, not locked by current thread by node id: "
                    + id + " thread-id: " + threadId);
            result.tryFailure(cause);
            return;
        }

        result.trySuccess(null);
    });

    return result;
}

// 此方法会停止 watch dog 机制
void cancelExpirationRenewal(Long threadId) {
    ExpirationEntry task = EXPIRATION_RENEWAL_MAP.get(getEntryName());
    if (task == null) {
        return;
    }
    
    if (threadId != null) {
        task.removeThreadId(threadId);
    }

    if (threadId == null || task.hasNoThreads()) {
        Timeout timeout = task.getTimeout();
        if (timeout != null) {
            timeout.cancel();
        }
        EXPIRATION_RENEWAL_MAP.remove(getEntryName());
    }
}
```

释放锁的操作中 有一步操作是从 `EXPIRATION_RENEWAL_MAP` 中获取 `ExpirationEntry `对象，然后将其`remove`，结合watch dog中的续期前的判断：

[![QQ-20211215192139.png](https://i.postimg.cc/zfc3Sydc/QQ-20211215192139.png)](https://postimg.cc/HJbpTk1w)

可以得出结论：

> 如果释放锁操作本身异常了，watch dog 还会不停的续期吗？不会，因为无论释放锁操作是否成功，`EXPIRATION_RENEWAL_MAP`中的目标 `ExpirationEntry `对象已经被移除了，watch dog 通过判断后就不会继续给锁续期了。
