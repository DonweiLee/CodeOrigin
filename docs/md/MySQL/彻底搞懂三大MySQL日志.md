# 彻底搞懂三大MySQL日志，Redo Log、Undo Log、Bin Log

## 1. 背景

MySQL实现事务、崩溃恢复、集群的主从复制，底层都离不开日志，所以日志是MySQL的精华所在。只有了解MySQL日志，才算是彻底搞懂MySQL。

今天一灯就带你深入浅出的学习MySQL的三大日志系统，**Redo Log（重做日志）**、**Undo Log（恢复日志）**、**Bin Log（备份日志）**。

## 2. Redo Log（重做日志）

### 2.1 Redo Log的内容与作用

Redo Log 记录的是物理日志，也就是磁盘数据页的修改。

**作用：** 用来保证服务崩溃后，仍能把事务中变更的数据持久化到磁盘上。

MySQL事务中持久性就是使用**Redo Log**实现的。

### 2.2 什么时候写入Redo Log？

![](image/sp230223_233406.png)

1.  从磁盘加载数据到内存
2.  在内存中修改数据
3.  把新数据写到**Redo Log Buffer**中
4.  把**Redo Log Buffer**中数据持久化到**Redo Log**文件中
5.  把**Redo Log**文件中数据持久化到数据库磁盘中

你可能会问，为什么需要写**Redo Log Buffer**和**Redo Log FIle**？直接持久化到磁盘不好吗？

直接写磁盘会有产生严重的性能问题：

1.  InnoDB在磁盘中存储的基本单元是页，可能本次修改只变更一页中几个字节，但是需要刷新整页的数据，就很浪费资源。
    
2.  一个事务可能修改了多页中的数据，页之间又是不连续的，就会产生随机IO，性能更差。
    

这种方案叫做WAL（Write-Ahead Logging），预写日志，就是先写日志，再写磁盘。

### 2.3 Redo Log刷盘规则

写入**Redo Log Buffer**之后，并不会立即持久化到**Redo Log FIle**，需要等待操作系统调用fsync()操作，才会刷到磁盘上。

![](image/sp230223_233507.png)

具体什么时候可以把**Redo Log Buffer**刷到**Redo Log FIle**中，可以通过**innodb_flush_log_at_trx_commit**参数配置决定。

![](image/sp230223_233606.png)

InnoDB 的**Redo Log File**是固定大小的。可以配置为每组4个文件，每个文件的大小是 1GB，那么**Redo Log File**可以记录4GB的操作。

采用循环写入覆盖的方式，write pos记录开始写的位置，向后移动。check point记录将要擦除的位置，也是向后移动。write pos到check point之间的位置，是可写区域，check point到write pos之间的位置是已写区域。当write pos追上check point时，会先推动check point向前移动，空出位置再记录新的日志。

启动innodb的时候，不管上次是正常关闭还是异常关闭，总是会进行恢复操作。因为redo log记录的是数据页的物理变化，因此恢复的时候速度比逻辑日志(如binlog)要快很多。重启innodb时，首先会检查磁盘中数据页的LSN（逻辑序列号）位置，如果数据页的LSN小于日志中的LSN，则会从check point开始恢复。还有一种情况，在宕机前正处于check point的刷盘过程，且数据页的刷盘进度超过了日志页的刷盘进度，此时会出现数据页中记录的LSN大于日志中的LSN，这时超出日志进度的部分将不会重做，因为这本身就表示已经做过的事情，无需再重做。

![](image/sp230223_233640.png)

## 3. Undo Log（回滚日志）

### 3.1 Undo Log的内容与作用

Undo Log记录的是逻辑日志，也就是SQL语句。

比如：当我们执行一条insert语句时，Undo Log就记录一条相反的delete语句。

**作用：**

1.  回滚事务时，恢复到修改前的数据。
    
2.  实现 **MVCC（多版本并发控制，Multi-Version Concurrency Control）** 。
    

MySQL事务中原子性就是使用**Undo Log**实现的。

### Undo Log生命周期

**事务开始之前**，将当前事务版本生成 undo log，undo log 也会产生 redo log 来保证 undo log 的可靠性。

当**事务提交之后**，undo log 并不能立马被删除，而是**放入待清理的链表。**

由**purge 线程**判断是否有其它事务在使用 undo 段中表的上一个事务之前的版本信息，从而决定是否可以清理 undo log 的日志空间。

### 3.2 Undo Log如何回滚到上一个版本

实现方式通过两个隐藏列trx_id（最近一次提交事务的ID）和roll_pointer（上个版本的地址），建立一个版本链。并在事务中读取的时候生成一个ReadView（读视图），在Read Committed隔离级别下，每次读取都会生成一个读视图，而在Repeatable Read隔离级别下，只会在第一次读取时生成一个读视图。

![](image/sp230223_233709.png)

## 4. Bin Log（备份日志）

### 4.1 Bin Log的内容与作用

**Bin Log**记录的是逻辑日志，即原始的SQL语句，是MySQL自带的。

**作用：** 数据备份和主从同步。

**Bin Log**共有三种日志格式，可以**binlog_format**配置参数指定。

![](image/sp230223_233735.png)

### 4.2 什么时候写入Bin Log？

**Bin Log**采用追加写入的模式，并不会覆盖原有日志，所以可以用来恢复到之前某个时刻的数据。

**Bin Log**也是采用WAL模式，先写日志，再写磁盘。

至于什么时候刷新到磁盘，可以**sync_binlog**配置参数指定。

![](image/sp230223_233808.png)

加入写**Bin Log**之后的事务流程：

![](image/sp230223_234350.png)

这就是二阶段提交的概念，先写处于prepare状态的Redo Log，事务提交后，再写处于commit状态的Redo Log。

那么为什么需要两个段提交呢？redo log和binlog是两种不同的日志，就类似于分布式中的多节点提交请求，需要保证事务的一致性。redo log和binlog有一个公共字段XID，代表事务ID。当参数innodb_support_xa打开时，在执行事务的第一条SQL时候会去注册XA，根据第一条SQL的query id拼凑XID数据，然后存储在事务对象中。

如果两个日志单纯的分开提交，则可能会引发一些问题，如果简单分开提交，那么对于一条更新语句执行，有两种情况：

先写binlog，后写redo log：如果binlog写入了，在写redo log之前数据库宕机。那么在重启恢复的时候，通过binlog恢复了数据没问题。但是由于redo log没有写入，这个事务应该无效，也就是原库中就不应该有这条语句对应的更新。但是通过binlog恢复数据后，数据库中就多了这条更新

先写redo log，后写binlog：如果redo log写入了，在写binlog之前数据库宕机。那么在重启恢复的时候，通过binlog恢复从库，那么相对于主库来说，从库就少了这条更新

采取了两段提交之后，怎么做crash恢复呢？如果在写入binlog之前宕机了，那么事务需要回滚；如果事务commit之前宕机了，那么此时binlog cache中的数据可能还没有刷盘，那么验证binlog的完整性：到redo log中找到最近事务的XID，根据这个XID到binlog中去找（XID Event），如果找到了，说明在binlog中对应事务已经提交，那么提交redo log中事务即可；否则需要回滚事务。