# Java线程池
## 1. Executors
Executors提供的常用线程池：  
线程池的构造方法具体如下：
```java
    /**
     * Creates a new {@code ThreadPoolExecutor} with the given initial
     * parameters.
     *
     * @param corePoolSize the number of threads to keep in the pool, even
     *        if they are idle, unless {@code allowCoreThreadTimeOut} is set
     * @param maximumPoolSize the maximum number of threads to allow in the
     *        pool
     * @param keepAliveTime when the number of threads is greater than
     *        the core, this is the maximum time that excess idle threads
     *        will wait for new tasks before terminating.
     * @param unit the time unit for the {@code keepAliveTime} argument
     * @param workQueue the queue to use for holding tasks before they are
     *        executed.  This queue will hold only the {@code Runnable}
     *        tasks submitted by the {@code execute} method.
     * @param threadFactory the factory to use when the executor
     *        creates a new thread
     * @param handler the handler to use when execution is blocked
     *        because the thread bounds and queue capacities are reached
     * @throws IllegalArgumentException if one of the following holds:<br>
     *         {@code corePoolSize < 0}<br>
     *         {@code keepAliveTime < 0}<br>
     *         {@code maximumPoolSize <= 0}<br>
     *         {@code maximumPoolSize < corePoolSize}
     * @throws NullPointerException if {@code workQueue}
     *         or {@code threadFactory} or {@code handler} is null
     */
    public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue,
                              ThreadFactory threadFactory,
                              RejectedExecutionHandler handler) {
        if (corePoolSize < 0 ||
            maximumPoolSize <= 0 ||
            maximumPoolSize < corePoolSize ||
            keepAliveTime < 0)
            throw new IllegalArgumentException();
        if (workQueue == null || threadFactory == null || handler == null)
            throw new NullPointerException();
        this.corePoolSize = corePoolSize;
        this.maximumPoolSize = maximumPoolSize;
        this.workQueue = workQueue;
        this.keepAliveTime = unit.toNanos(keepAliveTime);
        this.threadFactory = threadFactory;
        this.handler = handler;
    }
    
    public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue) {
        this(corePoolSize, maximumPoolSize, keepAliveTime, unit, workQueue,
             Executors.defaultThreadFactory(), defaultHandler);
    }
    
    public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue,
                              ThreadFactory threadFactory) {
        this(corePoolSize, maximumPoolSize, keepAliveTime, unit, workQueue,
             threadFactory, defaultHandler);
    }
    
    public ThreadPoolExecutor(int corePoolSize,
                              int maximumPoolSize,
                              long keepAliveTime,
                              TimeUnit unit,
                              BlockingQueue<Runnable> workQueue,
                              RejectedExecutionHandler handler) {
        this(corePoolSize, maximumPoolSize, keepAliveTime, unit, workQueue,
             Executors.defaultThreadFactory(), handler);
    }
```
### 1.1 newFixedThreadPool线程池
```java
public static ExecutorService newFixedThreadPool(int nThreads) {
    return new ThreadPoolExecutor(nThreads, nThreads, 0L, TimeUnit.MILLISECONDS, new LinkedBlockingQueue<Runnable>());
}
```
newFixedThreadPool指定常驻线程数，线程池中的线程数是固定的，但是由于使用了阻塞`new LinkedBlockingQueue<Runnable>()`，默认最大值长度为Integer.MAX_VALUE（即2 147 483 647），现实业务场景中几乎不会用到这么大的容量，因此如果LinkedBlockingQueue没有设置大小，可以将其视为无界队列。newFixedThreadPool使用无界队列，没有拒绝策略，如果线程等待太多会导致LinkedBlockingQueue队列长度十分长，会导致JVM的OOM。

### 1.2 newSingleThreadExecutor线程池
```java
public static ExecutorService newSingleThreadExecutor() {
    return new FinalizableDelegatedExecutorService(new ThreadPoolExecutor(1, 1, 0L, TimeUnit.MILLISECONDS, new LinkedBlockingQueue<Runnable>()));
}
```
newSingleThreadExecutor指定常驻线程数为1，线程池中的线程数是固定的1，但是由于使用了`new LinkedBlockingQueue<Runnable>()`，默认最大值长度为Integer.MAX_VALUE（即2 147 483 647），现实业务场景中几乎不会用到这么大的容量，因此如果LinkedBlockingQueue没有设置大小，可以将其视为无界队列。newSingleThreadExecutor使用无界队列，没有拒绝策略，如果线程等待太多会导致LinkedBlockingQueue队列长度十分长，会导致JVM的OOM。

### 1.3 newCachedThreadPool线程池
```java
public static ExecutorService newCachedThreadPool() {
    return new ThreadPoolExecutor(0, Integer.MAX_VALUE, 60L, TimeUnit.SECONDS, new SynchronousQueue<Runnable>());
}
```
newCachedThreadPool可以动态的调整线程池线程数，核心线程数被设置为0，最大线程数设置为Integer.MAX_VALUE，使用有界阻塞队列SynchronousQueue。由于最大线程数几乎无上限，当主线程提交的速度高于线程池处理的速度的时候，newCachedThreadPool会不断的创建新的线程，极端情况下会导致CPU和内存资源耗尽。

### 1.4 newScheduledThreadPool周期性线程池
```java
/**
 * Creates a thread pool that can schedule commands to run after a
 * given delay, or to execute periodically.
 * @param corePoolSize the number of threads to keep in the pool,
 * even if they are idle
 * @return a newly created scheduled thread pool
 * @throws IllegalArgumentException if {@code corePoolSize < 0}
*/
public static ScheduledExecutorService newScheduledThreadPool(int corePoolSize) {
    return new ScheduledThreadPoolExecutor(corePoolSize);
}
```
newScheduledThreadPool可以指定延迟时长和周期性执行，使用无界队列DelayQueue。

### 1.5 newWorkStealingPool(jdk8新增,ForkJoinPool的扩展)
```java
/**
 * Creates a work-stealing thread pool using all
 * {@link Runtime#availableProcessors available processors}
 * as its target parallelism level.
 * @return the newly created thread pool
 * @see #newWorkStealingPool(int)
 * @since 1.8
*/
public static ExecutorService newWorkStealingPool() {
    return new ForkJoinPool(Runtime.getRuntime().availableProcessors(), ForkJoinPool.defaultForkJoinWorkerThreadFactory, null, true);
}
```
**ForkJoinPool**线程池最大的特点就是分叉(fork)合并(join)，将一个大任务拆分成多个小任务，并行执行，再结合工作窃取模式(`worksteal`)提高整体的执行效率，充分利用CPU资源。大概的意思就是将任务按照工作线程均分。然后先工作完的线程去帮助没处理完的线程工作。以实现最快完成工作。所以它适合处理很耗时的线程。

## 2. 正确使用Java线程池
下面是最常见的线程池的使用和声明方式：
````java
public class TheadTest {
	ExecutorService fixedThreadPool = Executors.newFixedThreadPool(50);
	public void dothing() {
		for(int i=0; i<50; i++) {
			fixedThreadPool.execute(new Runnable(){
				@Override
				public void run() {
					//do something
				}
			});
		}
		fixedThreadPool.shutdown(); // 关闭线程池
		// 此处不可以删除或注释，需要线程执行结束后再执行别的内容,即只有线程结束后才会继续向下执行
		while(!fixedThreadPool.isTerminated()) {
		}
	}
}
````
上面的声明方式存在下面几个问题：
1. fixedThreadPool为对象变量，每个对象都会产生新的线程池，这就意味着虽然声明的是fixedThreadPool，但实际上线程的数量是不可控的，因为可能同时产生多个对象，每个对象分别有一个线程池，所以就有可能出现多个线程池，虽然每个线程自身占用的内存有限，但是每个线程执行过程中产生的对象所占用的内存却是不可控的，可能多达几十甚至上百兆。此时则会消耗大量内存，报内存溢出错误
2. 另外，建立线程池的目的之一就是因为线程的重建和销毁会消耗时间和空间，线程池可以实现线程的重复利用，节约线程的销毁和重建成本，但是上面的最后两行代码，会在任务执行完后就关闭线程池，并销毁线程，并没能充分利用线程池的优势。
3. 使用executors创建线程池有四个，single、fixed、cached、secheduled，这四种线程池都存在可能导致OOM问题，single和fixed虽然限制了线程个数，但是允许线程等待的队列最大个数却是Integer.MAX_VALUE，可能会堆积大量的请求，导致OOM；cached和secheduled方式，直接线程个数就是Integer.MAX_VALUE，可能会创建大量的线程，从而导致 OOM。
4. 上面run方法里面的内容没有进行try catch捕获异常，那么如果run方法中出现了异常，就会直接导致线程终止，每次都需要重建线程，等于线程池没有发挥作用，高并发下，可能会导致CPU和内存占用飙升，甚至jvm挂掉。解决方案就是run方法内部try catch

`如果确定你的并发量有限，并且每个线程占用的内存大小有限，你可以使用Executors来建立线程池，所以使用Executors建立线程池的正确使用方式，针对问题1和2`，应该将线程池声明为静态变量，如下：
````java
public static ExecutorService fixedThreadPool = Executors.newFixedThreadPool(50);
````
此时，fixedThreadPool是类变量，由所有的ThreadTest类的对象共享，注意此时不可以再有如下代码：
````java
	fixedThreadPool.shutdown(); // 关闭线程池
	// 此处不可以删除或注释，需要线程执行结束后再执行别的内容,即只有线程结束后才会继续向下执行
	while(!fixedThreadPool.isTerminated()) {
	}
````
即线程池不能关闭，如果关闭了会报如下异常： `java.util.concurrent.RejectedExecutionException`

不能shutdown，在实际场景遇到了一个问题：
上面的线程池实际是向数据库中插入数据，执行完后需要在页面展示数据坤插入的数据，因为无法使用shutdown和isTerminated方法，导致查的时候数据还没有插入。解决的方案很简单，让主线程睡眠两秒，即`Thread.currentThread().sleep(2000);`。两秒足够线程池中的任务执行完毕。

## 3. 线程池参数分析
如果你的并发量没有办法控制，并且每个线程占用的内存大小无法确定较小，那么你需要使用ThreadPoolExecutor的方式来创建线程。
线程池的构造方法具体如下：
````java
public ThreadPoolExecutor(int corePoolSize,int maximumPoolSize,long keepAliveTime,TimeUnit unit,BlockingQueue<Runnable> workQueue, ThreadFactory threadFactory, RejectedExecutionHandler handler);  
````
**参数说明：**
>**corePoolSize**：核心线程数，指保留的线程池大小（不超过maximumPoolSize值时，线程池中最多有corePoolSize 个线程工作）
>   
>**maximumPoolSize**：线程池能够容纳的最大线程数，当等待队列满了，才增大存活线程，最大为maximumPoolSize；  
> 
>**keepAliveTime**：多余空闲线程存活的时间，如果当线程池中线程数量超过corePoolSize时，当有空闲线程的时间超过keepAliveTime时间时，就会将多余的空闲线程销毁，只保留corePoolSize线程; 
> 
>**unit**：keepAliveTime的单位;  
> 
>**workQueue**：任务队列，被提交但尚未被执行的任务；它一般分为直接提交队列、有界任务队列、无界任务队列、优先任务队列几种；  
> 
>**threadFactory**：线程工厂，用于创建线程，一般用默认即可；  
> 
>**handler**：拒绝策略，当任务太多来不及处理时，如何拒绝任务，主要有AbortPolicy，CallerRunsPolicy，DiscardOldestPolicy，DiscardPolicy，NewThreadRunsPolicy等.

**参数之间关系如下：**
- corePoolSize，maximumPoolSize，workQueue会决定你的线程处理顺序，首先进来线程会将该线程池的实际线程数变为corePoolSize，达到corePoolsize后，再进来的线程就会进入workQueue来排队；如果workQueue满了，再进来的线程就会继续创建线程，直到实际个数达到maximumPoolSize；
- 无论是对列里面的排队线程，还是实际正在处理的线程，都会占用内存，所以需要根据实际每个执行线程占用内存的大小合理corePoolSIze，maximumPoolSize，和workQueue。

### 3.1 池中线程数大小的选择策略
1. 计算密集型任务
如果纯计算的任务,多线程并不能带来性能提升，因为CPU处理能力是稀缺的资源，相反导致较多的线程切换的花销，此时建议
>线程数= CPU数量 + 1

加1的原因是，不会因为某个线程异常或者暂停而导致CPU在执行周期内轮空；

3. 对于IO型或者阻塞类型
>线程数 = CPU个数 * 2  
> 
>或者  
> 
>线程数 = CPU个数 * CPU利用率 （0~1之间）* （1 + （等待时间 / 计算时间））

对于这种情况比较麻烦，需要考虑的因素很多，如线程要链接数据库时，那么数据库连接池可用的连接数限制了线程的个数大小。

### 3.2 关于workQueue有下面三种方式
1. **直接提交**：工作队列的默认选项是 SynchronousQueue，它将任务直接提交给线程而不保持它们。在此，如果不存在可用于立即运行任务的线程，则试图把任务加入队列将失败，因此会构造一个新的线程。此策略可以避免在处理可能具有内部依赖性的请求集时出现锁。直接提交通常要求无界 maximumPoolSizes， 以避免拒绝新提交的任务。当命令以超过队列所能处理的平均数连续到达时，此策略允许无界线程具有增长的可能性。
2. **无界队列**：使用无界队列（例如，不具有预定义容量的 LinkedBlockingQueue）将导致在所有 corePoolSize 线程都忙时新任务在队列中等待。这样，创建的线程就不会超过 corePoolSize。（因此，maximumPoolSize的值也就无效了。）当每个任务完全独立于其他任务，即任务执行互不影响时，适合于使用无界队列；例如，在 Web页服务器中。这种排队可用于处理瞬态突发请求，当命令以超过队列所能处理的平均数连续到达时，此策略允许无界线程具有增长的可能性。
3. **有界队列**：当使用有限的 maximumPoolSizes时，有界队列（如 ArrayBlockingQueue）有助于防止资源耗尽，但是可能较难调整和控制。队列大小和最大池大小可能需要相互折衷：使用大型队列和小型池可以最大限度地降低 CPU 使用率、操作系统资源和上下文切换开 销，但是可能导致人工降低吞吐量。如果任务频繁阻塞（例如，如果它们是 I/O边界），则系统可能为超过您许可的更多线程安排时间。使用小型队列通常要求较大的池大小，CPU使用率较高，但是可能遇到不可接受的调度开销，这样也会降低吞吐量。

### 3.3 线程池的拒绝策略
**RejectedExecutionHandler**：无法处理线程的handler
RejectedExecutionHandler接口提供了对于拒绝任务的处理的自定方法的机会。在ThreadPoolExecutor中已经默认包含了4种策略：

**CallerRunsPolicy（直接运行run方法）**
线程调用运行该任务的 execute 本身。此策略提供简单的反馈控制机制，能够减缓新任务的提交速度。
````java
public void rejectedExecution(Runnable r, THreadPoolExecutor e) {
	if(!e.isShutdown()) {
		r.run();
	}
}
````
这个策略显然不想放弃执行任务。但是由于池中已经没有任何资源了，那么就直接使用调用线程本身run方法来执行。

**AbortPolicy（抛异常）**
处理程序遭到拒绝将抛出运行时RejectedExecutionException
````java
public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
	throw new RejectedExecutionException();
}
````
这种策略直接抛出异常，丢弃任务。

**DiscardPolicy（直接丢弃）**
不能执行的任务将被删除
````java
public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
}
````
这种策略和AbortPolicy几乎一样，也是丢弃任务，只不过他不抛出异常。

**DiscardOldestPolicy（抛弃最老的线程）**
如果执行程序尚未关闭，则位于工作队列头部的任务将被删除，然后重试执行程序（如果再次失败，则重复此过程）
````java
public void rejectedExecution(Runnable r, ThreadPoolExecutor e) {
	if(!e.isShutdown()) {
		e.getQueue().poll();
		e.execute(r);
	}
}
````
该策略就稍微复杂一些，在pool没有关闭的前提下首先丢掉缓存在队列中的最早的任务，然后重新尝试运行该任务。这个策略需要适当小心。
设想:如果其他线程都还在运行，那么新来任务踢掉旧任务，缓存在queue中，再来一个任务又会踢掉queue中最老任务

### 3.4 ThreadFactory的使用
当一个线程由于未捕获异常而退出时，JVM会把这个事件报告给应用程序提供的UncaughtExceptionHandler异常处理器（这是Thread类中的接口）。所以我们可以在创建线程的时候声明异常处理器。实例如下：
````java
public class MyUncheckedExceptionhandler implements UncaughtExceptionHandler {
	@Override
	public void uncaughtException(Thread t, Throwable e) {
		System.out.println("捕获异常处理方法：" + e);
	}
}
````
````java
ExecutorService exec = Executors.newCachedThreadPool(new ThreadFactory() {
	@Override
	public Thread newThread(Runnable r) {
		Thread thread = new Thread(r);
		thread.setUncaughtExceptoinHandler(new MyUncheckedExceptionhandler());
		return thread;
	}
});
````
