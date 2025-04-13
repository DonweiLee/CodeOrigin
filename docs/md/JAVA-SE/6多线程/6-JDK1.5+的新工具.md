# 六、JDK1.5+的新工具
## 1. 线程池调度器
- JDK5的异步框架基于Executor接口将任务提交和任务执行进行解耦，无需开发人员关注各类任务线程的实现，而是将后台异步执行的内容抽象为单个任务，ExecutorService和其各种功能强大的实现类提供了非常简便方式来提交任务并获取任务执行结果，封装了任务执行的全部过程

![](image/sp250315_224203.png)
- 引入的Executor框架的最大优点是把任务的提交和执行解耦，要执行任务的人只需把Task描述清楚，然后提交即可。这个Task是怎么被执行的，被谁执行的，什么时候执行的，提交的人就不用关心了。具体点讲，提交一个Callable对象给ExecutorService（如最常用的线程池ThreadPoolExecutor），将得到一个Future对象，调用Future对象的get方法等待执行结果就好了

- 经过这样的封装，对于使用者来说，提交任务获取结果的过程大大简化，调用者直接从提交的地方就可以等待获取执行结果。而封装最大的效果是使得真正执行任务的线程们变得不为人知。

- 有没有觉得这个场景似曾相识？我们工作中当老大的老大（且称作LD2）把一个任务交给我们老大（LD）的时候，到底是LD自己干，还是转过身来拉来一帮苦逼的兄弟加班加点干，那LD2是不管的。LD2只用把人描述清楚提及给LD，然后喝着咖啡等着收LD的report即可。等LD一封邮件非常优雅地报告LD2report结果时，实际操作中是码农A和码农B干了一个月，还是码农ABCDE加班干了一个礼拜，大多是不用体现的。这套机制的优点就是LD2找个合适的LD出来提交任务即可，接口友好有效，不用为具体怎么干费神费力

- Executor框架的重要核心接口和类：
![](image/sp250315_224245.png)
- Executor是一个可以提交可执行任务的工具，这个接口解耦了任务提交和执行细节（线程使用、调度等），Executor主要用来替代显示的创建和运行线程

- ExecutorService提供了异步的管理一个或多个线程终止、执行过程(Future)的方法

- Executors类提供了一系列工厂方法用于创建任务执行器，返回的任务执行器都实现了ExecutorService接口（绝大部分执行器完成了池化操作）

- 内置的常见工厂方法及生成的任务调度器特征：

![](image/sp250315_224344.png)

- 有几种不同的方式将任务委托给一个 ExecutorService：
	- execute(Runnable) 
	- submit(Runnable) 
	- submit(Callable) 
	- invokeAny(...) 
	- invokeAll(...)
- execute(Runnable)
	- 接收一个java.lang.Runnable对象作为参数，并且以异步的方式执行它，使用这种方式没有办法获取执行Runnable之后的结果，如果你希望获取运行之后的返回值，就必须使用 接收Callable参数的execute() 方法
	
![](image/sp250315_224452.png)
- submit(Runnable)
	- 同样接收一个Runnable的实现作为参数，但是会返回一个Future 对象。这个Future对象可以用于判断Runnable任务是否结束执行
	
![](image/sp250315_224512.png)
- submit(Callable)
	- 和方法submit(Runnable)比较类似，但是区别在于它们接收不同的参数类型。Callable的实例与Runnable的实例很类似，但是Callable的call()方法可以返回一个结果而方法Runnable.run()则不能返回结果
	- Callable的返回值可以从方法submit(Callable)返回的Future对象中获取
	
![](image/sp250315_224537.png)
- inVokeAny()
	- 接收一个包含Callable对象的集合作为参数。调用该方法不会返回Future对象，而是返回集合中某个Callable对象的结果，而且无法保证调用之后返回的结果是集合中的哪个Callable结果，只知道它是这些Callable中的一个
	- 如果一个任务运行完毕或者抛出异常，方法会取消其它的Callable的执行

![](image/sp250315_224602.png)

- invokeAll()
	- 会调用存在于参数集合中的所有 Callable 对象，并且返回一个包含Future对象的集合，可以通过这个返回的集合来管理每个Callable的执行结果
	- 需要注意的是，任务有可能因为异常而导致运行结束，所以它可能并不是真的成功运行了。但是我们没有办法通过 Future 对象来了解到这个差异

- 当使用 ExecutorService 完毕之后，我们应该关闭它，这样才能保证线程不会继续保持运行状态

- 举例来说，如果你的程序通过main() 方法启动，并且主线程退出了你的程序，如果你还有一个活动的 ExecutorService存在于程序中，那么程序将会继续保持运行状态。存在于ExecutorService中的活动线程会阻止Java虚拟机关闭

- 为了关闭在 ExecutorService 中的线程，需要调用 shutdown() 方法。ExecutorService 并不会马上关闭，而是不再接收新的任务，一旦所有的线程结束执行当前任务，ExecutorServie才会真的关闭。所有在调用shutdown()方法之前提交到ExecutorService的任务都会执行

- 如果希望立即关闭ExecutorService，可以调用shutdownNow()方法。它会尝试马上关闭所有正在执行的任务，并且跳过所有已经提交但是还没有运行的任务。但是对于正在执行的任务，是否能够成功关闭它是无法保证的，有可能他们真的被关闭掉了，也有可能它会壹直执行到任务结束

## 2. Runnable与Callable

- 正如前面所说，JDK1.5的任务调度框架将需要异步指定的代码抽象成一个独立的任务，而这些任务就由Runnable与Callable两个接口来确定
- Runnable与Callable两个接口的区别在于：
	- Runnable提供的任务方法为run，它不能返回任何的结果
	- Callable接口提供的任务方法为call，它可以返回任务执行后的结果
- 两个接口都符合函数式接口的标准
## 3. 锁对象

- 虽然我们现在已经可以理解同步代码块和同步方法的锁对象问题，但是我们并不能直接看到在哪里加了锁，在哪里释放了锁，为了更清晰的表达如何加锁和释放锁，JDK5中提供了一个新的锁对象Lock（接口），提供了更为清晰的语义

- JDK5中有一个Lock的默认实现：ReentrantLock：

	- 可重入的独占锁。该对象与synchronized关键字有着相同的表现和更清晰的语义，而且还具有一些扩展的功能。可重入锁被最近的一个成功lock的线程占有（unlock后释放）。该类有一个重要特性体现在构造器上，构造器接受一个可选参数，是否是公平锁，默认是非公平锁
	
	- 公平锁：
		- 先来一定先排队，一定先获取锁
	
	- 非公平锁：
		- 不保证上述条件。非公平锁的吞吐量更高

![](image/sp250315_224829.png)
## 4. ThreadLocal

- 如果我们需要在同一个线程中共享一个变量（即变量的取值在不同线程中是不同的），我们可以想到什么办法呢？一个最直接的办法就是创建一个共享的散列表，用线程对象作为键，需要线程中共享的变量作为值保存起来，每次使用散列表.get(Thread.currentThread())的方式获取共享变量的本线程版本

- JDK在上述结构上做出了优化并提供了性能更佳的线程内变量共享工具：ThreadLocal
- ThreadLocal的作用：
	- ThreadLocal用来解决多线程程序的并发问题
	- ThreadLocal并不是一个Thread,而是Thread的局部变量,当使用ThreadLocal维护变量时,ThreadLocal为每个使用该变量的线程提供独立的变量副本,所以每个线程都可以独立地改变自己的副本,而不会影响其它线程所对应的副本
	- 从线程的角度看，目标变量就象是线程的本地变量，这也是类名中“Local”所要表达的意思
- ThreadLocal类中的方法:
	- void set(T value)
		- 将此线程局部变量的当前线程副本中的值设置为指定值
	- void remove()
		- 移除此线程局部变量当前线程的值
	- protected T initialValue()
		- 返回此线程局部变量的当前线程的“初始值”
	- T get()
		- 返回此线程局部变量的当前线程副本中的值
## 5. 信号量对象

- JDK5之后也给我们提供了信号量的默认实现：java.util.concurrent.Semaphore
- 这个工具的用法和我们自己实现的信号量完全一致，大家可以将原来自己实现的信号量代码替换为JDK提供的默认实现
## 6. 原子操作类

- 从JDK5之后，Java提供了粒度更细、量级更轻，并且在多核处理器具有高性能的原子操作类。因为原子操作类把竞争的范围缩小到单个变量上，这可以算是粒度最细的情况了。
- 原子操作类相当于泛化的volatile变量，能够支持原子读取-修改-写操作。比如AtomicInteger表示一个int类型的数值，提供了get和set方法，这些volatile类型的变量在读取与写入上有着相同的内存语义。原子操作类在Java.util.concurrent.atomic包下，可以分为四种类型的原子更新类：
	- 原子更新基本类型
	- 原子更新数组类型
	- 原子更新引用
	- 原子更新属性

- 使用原子方式更新基本类型：
	- AtomicBoolean：原子更新布尔变量
	- AtomicInteger：原子更新整型变量
	- AtomicLong：原子更新长整型变量
- 具体到每个类，提供的方法基本相同

- 通过原子更新数组里的某个元素：
	- AtomicIntegerArray：原子更新整型数组的某个元素
	- AtomicLongArray：原子更新长整型数组的某个元素
	- AtomicReferenceArray：原子更新引用类型数组的某个元素

- AtomicIntegerArray常用的方法有：
	- int addAndSet(int i, int delta)：以原子方式将输入值与数组中索引为i的元素相加
	- boolean compareAndSet(int i, int expect, int update)：如果当前值等于预期值，则以原子方式更新数组中索引为i的值为update值

- 需要更新引用类型往往涉及多个变量：
	- AtomicReference：原子更新引用类型
	- AtomicReferenceFieldUpdater：原子更新引用类型里的字段
	- AtomicMarkableReference：原子更新带有标记位的引用类型

- 如果需要原子更新某个类的某个字段，就需要用到原子更新字段类，可以使用以下几个类：
	- AtomicIntegerFieldUpdater：原子更新整型字段
	- AtomicLongFieldUpdater：原子更新长整型字段
	- AtomicStampedReference：原子更新带有版本号的引用类型。

- 要想原子更新字段，需要两个步骤：
	- 每次必须使用newUpdater创建一个更新器，并且需要设置想要更新的类的字段
	- 更新类的字段（属性）必须为public volatile