# Redis分布式锁
## 为什么使用分布式锁？

使用分布式锁的目的，无外乎就是保证同一时间只有一个客户端可以对共享资源进行操作。  
但是Martin指出，根据锁的用途还可以细分为以下两类

**(1)允许多个客户端操作共享资源**  
这种情况下，对共享资源的操作**一定是**幂等性操作，无论你操作多少次都不会出现不同结果。在这里使用锁，无外乎就是为了避免重复操作共享资源从而提高效率。  
**(2)只允许一个客户端操作共享资源**  
这种情况下，对共享资源的操作**一般是**非幂等性操作。在这种情况下，如果出现多个客户端操作共享资源，就可能意味着数据不一致，数据丢失。

## 一、单机情形

先说加锁，根据redis官网文档的描述，使用下面的命令加锁

```sql
SET resource_name my_random_value NX PX 30000
```

-   my_random_value是由客户端生成的一个随机字符串，相当于是客户端持有锁的标志
-   NX表示只有当resource_name对应的key值不存在的时候才能SET成功，相当于只有第一个请求的客户端才能获得锁
-   PX 30000表示这个锁有一个30秒的自动过期时间。

至于解锁，为了防止客户端1获得的锁，被客户端2给释放,采用下面的Lua脚本来释放锁

```VBNET
if redis.call("get",KEYS[1]) == ARGV[1] then
    return redis.call("del",KEYS[1])
else
    return 0
end
```

在执行这段LUA脚本的时候，KEYS\[1\]的值为resource_name，ARGV\[1\]的值为my_random_value。原理就是先获取锁对应的value值，保证和客户端穿进去的my_random_value值相等，这样就能避免自己的锁被其他人释放。另外，采取Lua脚本操作保证了原子性.如果不是原子性操作，则有了下述情况出现

![](images/o_lock7.png)

**分析:** 这套redis加解锁机制看起来很完美，然而有一个无法避免的硬伤，就是**过期时间如何设置**。如果客户端在操作共享资源的过程中，因为长期阻塞的原因，导致锁过期，那么接下来访问共享资源就不安全。  
可是，有的人会说

>`那可以在客户端操作完共享资源后，判断锁是否依然归该客户端所有，如果依然归客户端所有，则提交资源，释放锁。若不归客户端所有，则不提交资源啊`

OK,这么做，只能降低多个客户端操作共享资源发生的概率，并不能解决问题。  
为了方便理解，如下业务场景。

**业务场景:** 我们有一个内容修改页面，为了避免出现多个客户端修改同一个页面的请求，采用分布式锁。只有获得锁的客户端，才能修改页面。那么正常修改一次页面的流程如下图所示

![](images/o_lock2.png)

注意看，上面的`步骤(3)-->步骤(4.1)`并不是原子性操作。也就说，你可能出现在`步骤(3)`的时候返回的是`有效`这个标志位，但是在传输过程中，因为延时等原因，在`步骤(4.1)`的时候，锁已经超时失效了。那么，这个时候锁就会被另一个客户端锁获得。就出现了两个客户端共同操作共享资源的情况。  
大家可以思考一下，无论你如何采用任何补偿手段，你都只能降低多个客户端操作共享资源的概率，而无法避免。例如，你在`步骤(4.1)`的时候也可能发生长时间GC停顿，然后在停顿的时候，锁超时失效，从而锁也有可能被其他客户端获得。这些大家可以自行思考推敲。

`为了避免这个问题，Redis分布式锁不要用于较长时间的任务。如果真的偶尔出现了问题，造成的数据小错乱可能需要人工介入解决。`

## 二、集群情形

为了redis的高可用，一般都会给redis的节点挂一个slave,然后采用哨兵模式进行主备切换。但由于Redis的主从复制（replication）是异步的，这可能会出现在数据同步过程中，**master宕机，slave来不及同步数据就被选为master，从而数据丢失**。具体流程如下所示:

-   (1)客户端1从Master获取了锁。
-   (2)Master宕机了，存储锁的key还没有来得及同步到Slave上。
-   (3)Slave升级为Master。
-   (4)客户端2从新的Master获取到了对应同一个资源的锁。

为了应对这个情形， redis的作者antirez提出了**RedLock算法**，步骤如下(该流程出自官方文档)，假设我们有N个master节点(官方文档里将N设置成5，其实大等于3就行)

-   (1)获取当前时间（单位是毫秒）。
-   (2)轮流用相同的key和随机值在N个节点上请求锁，在这一步里，客户端在每个master上请求锁时，会有一个和总的锁释放时间相比小的多的超时时间。比如如果锁自动释放时间是10秒钟，那每个节点锁请求的超时时间可能是5-50毫秒的范围，这个可以防止一个客户端在某个宕掉的master节点上阻塞过长时间，如果一个master节点不可用了，我们应该尽快尝试下一个master节点。
-   (3)客户端计算第二步中获取锁所花的时间，只有当客户端在大多数master节点上成功获取了锁（在这里是3个），而且总共消耗的时间不超过锁释放时间，这个锁就认为是获取成功了。
-   (4)如果锁获取成功了，那现在锁自动释放时间就是最初的锁释放时间减去之前获取锁所消耗的时间。
-   (5)如果锁获取失败了，不管是因为获取成功的锁不超过一半（N/2+1)还是因为总消耗时间超过了锁释放时间，客户端都会到每个master节点上释放锁，即便是那些他认为没有获取成功的锁。

**分析:** RedLock算法细想一下还存在下面的问题  
**问题一：节点崩溃重启，会出现多个客户端持有锁**  
假设一共有5个Redis节点：A, B, C, D, E。设想发生了如下的事件序列：  
(1)客户端1成功锁住了A, B, C，获取锁成功（但D和E没有锁住）。  
(2)节点C崩溃重启了，但客户端1在C上加的锁没有持久化下来，丢失了。  
(3)节点C重启后，客户端2锁住了C, D, E，获取锁成功。  
这样，客户端1和客户端2同时获得了锁（针对同一资源）。

为了应对节点重启引发的锁失效问题，redis的作者antirez提出了**延迟重启**的概念，即一个节点崩溃后，先不立即重启它，而是等待一段时间再重启，等待的时间大于锁的有效时间。采用这种方式，这个节点在重启前所参与的锁都会过期，它在重启后就不会对现有的锁造成影响。这其实也是通过人为补偿措施，降低不一致发生的概率。  
**问题二：时间跳跃问题**  
(1)假设一共有5个Redis节点：A, B, C, D, E。设想发生了如下的事件序列：  
(2)客户端1从Redis节点A, B, C成功获取了锁（多数节点）。由于网络问题，与D和E通信失败。  
(3)节点C上的时钟发生了向前跳跃，导致它上面维护的锁快速过期。  
客户端2从Redis节点C, D, E成功获取了同一个资源的锁（多数节点）。  
客户端1和客户端2现在都认为自己持有了锁。

为了应对始终跳跃引发的锁失效问题，redis的作者antirez提出了应该禁止人为修改系统时间，使用一个不会进行“跳跃”式调整系统时钟的ntpd程序。这也是通过人为补偿措施，降低不一致发生的概率。  
**问题三：超时导致锁失效问题**  
RedLock算法并没有解决，操作共享资源超时，导致锁失效的问题。回忆一下RedLock算法的过程，如下图所示

![](images/o_lock5.png)

如图所示，我们将其分为上下两个部分。对于上半部分框图里的步骤来说，无论因为什么原因发生了延迟，RedLock算法都能处理，客户端不会拿到一个它认为有效，实际却失效的锁。然而，对于下半部分框图里的步骤来说，如果发生了延迟导致锁失效，都有可能使得客户端2拿到锁。因此，RedLock算法并没有解决该问题。

### Redisson 实现方式（红锁 RedLock）

github Redisson [https://github.com/redisson/redisson](https://github.com/redisson/redisson)

**Maven**
```XML
<!-- JDK 1.8+ compatible --> 
<dependency> 
	<groupId>org.redisson</groupId> 
	<artifactId>redisson</artifactId> 
	<version>3.9.0</version> 
</dependency>
```

**集群模式配置**

集群模式除了适用于Redis集群环境，也适用于任何云计算服务商提供的集群模式，例如[AWS ElastiCache集群版](http://docs.aws.amazon.com/AmazonElastiCache/latest/UserGuide/Clusters.html)、[Azure Redis Cache](https://azure.microsoft.com/en-us/services/cache/)和[阿里云（Aliyun）的云数据库Redis版](https://cn.aliyun.com/product/kvstore)。

程序化配置集群的用法:
```java
@Bean 
public RedissonClient redissonClient() { 
	Config config = new Config(); 
	config.useClusterServers() 
		.setScanInterval(2000) // 集群状态扫描间隔时间，单位是毫秒 
		//可以用"rediss://"来启用SSL连接 
		.addNodeAddress("redis://127.0.0.1:7000", "redis://127.0.0.1:7001") 
		.addNodeAddress("redis://127.0.0.1:7002");
	return Redisson.create(config); 
}
```

基于Redis的Redisson红锁`RedissonRedLock`对象实现了[Redlock](http://redis.cn/topics/distlock.html)介绍的加锁算法。该对象也可以用来将多个`RLock`对象关联为一个红锁，每个`RLock`对象实例可以来自于不同的Redisson实例。

```java
RLock lock1 = redissonClient1.getLock("lock1");
RLock lock2 = redissonClient2.getLock("lock2");
RLock lock3 = redissonClient3.getLock("lock3"); 
RedissonRedLock lock = new RedissonRedLock(lock1, lock2, lock3); 
// 同时加锁：lock1 lock2 lock3 
// 红锁在大部分节点上加锁成功就算成功。 
lock.lock(); 
... 
lock.unlock();
```

**Redisson 监控锁**

大家都知道，如果负责储存某些分布式锁的某些Redis节点宕机以后，而且这些锁正好处于锁住的状态时，这些锁会出现锁死的状态。为了避免这种情况的发生，Redisson内部提供了一个监控锁的看门狗，它的作用是在Redisson实例被关闭前，不断的延长锁的有效期。默认情况下，看门狗的检查锁的超时时间是30秒钟，也可以通过修改[Config.lockWatchdogTimeout](https://github.com/redisson/redisson/wiki/2.-%E9%85%8D%E7%BD%AE%E6%96%B9%E6%B3%95#lockwatchdogtimeout%E7%9B%91%E6%8E%A7%E9%94%81%E7%9A%84%E7%9C%8B%E9%97%A8%E7%8B%97%E8%B6%85%E6%97%B6%E5%8D%95%E4%BD%8D%E6%AF%AB%E7%A7%92)来另行指定。

另外Redisson还通过加锁的方法提供了`leaseTime`的参数来指定加锁的时间。超过这个时间后锁便自动解开了。

```java
RedissonRedLock lock = new RedissonRedLock(lock1, lock2, lock3); 
// 给lock1，lock2，lock3加锁，如果没有手动解开的话，10秒钟后将会自动解开 
lock.lock(10, TimeUnit.SECONDS); 
// 为加锁等待100秒时间，并在加锁成功10秒钟后自动解开 
boolean res = lock.tryLock(100, 10, TimeUnit.SECONDS); 
... 
lock.unlock();
```