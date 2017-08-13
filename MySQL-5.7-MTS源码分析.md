## 1. 简介
MySQL 5.6引入了基于schema的并行复制，即如果binlog events操作的是不同schema的对象，不是DDL，且操作的对象没有对其他schema的foreign key关联，则这些binlog events在slave上做重放的时候可以并行。slave上依然还是有一条IO线程负责从master拉取binlog并写入relay log，之前负责重放relay log的SQL线程现在作为coordinator线程，根据读取到的relay log里的binlog event，决定是否需要下发到worker线程做并行重放。worker线程的数量由slave_parallel_workers决定，对于不能下发到worker的events，coordinator会等到所有worker线程执行结束后自己重放当前日志。

基于schema的并行复制MTS(Multi-Threaded Slave)能一定程度上解决之前由于单线程重放relay log造成的备机延迟问题，但当用户的事例只有一个schema时备机延迟的问题还是不能解决，而单库多表是比较常见的情形。

MySQL 5.7实现了基于master节点binlog组提交的并行复制，打破了之前schema的限制，很大程度提升了从机重放日志效率。

## 2. binlog组提交
5.7 MTS实现的原理很简单，对于能够在master节点同一个group里commit的事务，他们同时prepare成功说明之间不存在冲突，那么可以在slave节点按事务为单位做并行重放。

先介绍下主库的组提交。主库包括InnoDB redo log组提交和binlog组提交。为了提供事务的D(Durability)属性，对于涉及数据写的事务，在返回commit成功之前需要先将redo log fsync到磁盘。如果每个事务提交都执行一次fsync会导致性能不高，所以InnoDB实现在fsync时将多个事务的redo log同时写到磁盘上，即redo log组提交。同理，server层对binlog fsync实现了类似的组提交。

对于单个事务提交，为了保证redo log和binlog的一致性，MySQL实现了2PC，流程如下(图片来源：http://mysqlmusings.blogspot.com/2012/06/binary-log-group-commit-in-mysql-56.html)：

![](http://www.ywnds.com/wp-content/uploads/2016/08/2016082210501810.png)

recovery的逻辑是，先读取redo log，对于redo log里prepare成功但是没有提交或回滚的事务，检查它是否在binlog中，如果binlog中有记录，则根据记录做提交或回滚；如果没有记录，则回滚该事务。在早版本MySQL中，prepare和commit会分别将redo log落盘，binlog提交也需要落盘，所以一次事务提交包括三次fsync调用。在5.7中，这部分代码做了优化，后面会介绍。

对于多个事务的组提交，一个关键是保证事务在redo log和binlog中的顺序一致。这个顺序一致要求来源于xtrabackup和ibbackup这类物理备份工具的实现，他们依赖这个假设来保证主备数据的一致。

上述的2PC并不能保证这一点，所以在5.6之前，为了保证事务顺序一致引入了一个prepare_commit_mutex，事务在prepare阶段获取它，在commit成功后释放。这样做的坏处是限制了吞吐，同一时间只能有一个事务在提交，所以group commit变得没有意义，不能做到真正批量fsync。

5.6真正解决了这个问题，去掉了prepare_commit_mutex，通过如下机制保证顺序的一致：
* 整个commit分为三个阶段：flush阶段，sync阶段和commit阶段，入口函数为MYSQL_BIN_LOG::ordered_commit;
* flush阶段将binlog从thd的cache中写到binlog文件，sync阶段对文件调用fsync，commit阶段做引擎层的按序提交；
* 每个阶段有一个队列，第一个进入队列的事务(即队列为空时)会作为当前阶段的leader，其他的作为follower，leader确认自己身份后把当前队列中的followers摘出来，并代表他们和自己做当前阶段需要做的工作，再进入到下一个阶段的队列中，如果下一个队列为空，它会继续作为leader，如果不为空，则它和它的followers会变为新阶段的follower，一旦成为follower，就只需要等待别的线程通知事务提交完成；函数实现在MYSQL_BIN_LOG::change_stage，返回值为true时表示是follower，调用DBUG_RETURN(finish_commit())等待结束，否则做当前阶段工作；
* 顺序的一致通过队列顺序得到保证；

前面提到5.7中的2pc实现做了一些优化，主要在两点：
* commit阶段redo log不落盘。根据recovery逻辑，事务的提交成功与否由binlog决定，只要将binlog落盘了commit阶段是不需要fsync的，所以一次事务提交只需要两次fsync调用；
* prepare日志只需要保证在写入binlog之前fsync到磁盘即可，所以可以在binlog组提交里flush阶段开始时将prepare日志落盘。这样做的好处是虽然redo log已经提供了组提交的机制，但利用binlog组提交的分组显式地保证redo log组提交会有更好的性能。这部分代码实现在：

```
MYSQL_BIN_LOG::ordered_commit --> process_flush_stage_queue --> ha_flush_logs // fscyn prepare redo log
                                                            |__ flush_thread_caches // write binlog caches
```

和binlog组提交相关的几个参数：
* binlog_max_flush_queue_time:这个参数只在5.7.9之前生效，当事务发现自己是flush阶段leader之后，并不马上进入下一阶段，而是等待binlog_max_flush_queue_time再继续。这样做好处是一次可以fsync更多事务，坏处是可能导致单个事务相应变慢；
* binlog_group_commit_sync_delay和binlog_group_commit_sync_no_delay_count：等待binlog_group_commit_sync_delay毫秒直到收集到binlog_group_commit_sync_no_delay_count个事务时，进行一次组提交；

## 3. Master端MTS支持
slave端需要binlog组提交的分组信息做并行重放，所以master需要将分组信息存在binlog中，以便slave coordinator线程读取。在binlog中，分组信息通过两个值表征，last_committed值和sequence_number，每一条Gtid_event包含这两个值，在日志中体现为：

```
xxx
```

在代码中有三个类包含这两个数值信息：

```
class Gtid_event: public Binary_log_event
{
  long long int last_committed; //当前binlog文件中，事务组的编号
  long long int sequence_number; //当前binlog文件中，事务在该组中的编号
}

class Transaction_ctx
{
    int64 last_committed;
    int64 sequence_number;
}

class MYSQL_BIN_LOG: public TC_LOG
{
   Logical_clock max_committed_transaction; //最后一次组提交的事务中最大sequence_number
   Logical_clock transaction_counter; //全局递增数值，表征每一个事务
}

class Logical_clock
{
   int64 state; //“绝对”组编号
   int64 offset; //每次rotate时记录当前state值，即上一个binlog文件中的最大“绝对”组编号
}
```

数值的产生以及流动如下：
* 所有数值都来源于MYSQL_BIN_LOG，每个事务在prepare时获取MYSQL_BIN_LOG.max_committed_transactions.state，记录在Transaction_ctx.last_committed中，表示当前事务所属的“绝对”组编号，代码实现为：`binlog_prepare --> store_commit_parent`；每个事务在组提交的flush阶段获取MYSQL_BIN_LOG.transaction_counter，记录在Transaction_ctx.sequence_number中，表示当前事务的“绝对”编号；
* 在组提交的flush阶段，获取Transaction_ctx.last_committed和Transaction_ctx.sequence_number后，计算该事务日志在当前binlog文件中的“相对”数值，计算方式为`Transaction_ctx.last_committed - MYSQL_BIN_LOG.max_committed_transactions.offset`，记录在Gtid_event的last_committed中；`Transaction_ctx.sequence_number - MYSQL_BIN_LOG.max_committed_transactions.offset`，记录在Gtid_event的sequence_number中；Gtid_event会被写入到binlog中；代码实现在`binlog_cache_data::flush`中；
* 当一次组提交结束时，在commit阶段中，找出这一组事务中的最大Transaction_ctx.sequence_number，写入到MYSQL_BIN_LOG.max_committed_transactions.state中；每次binlog rotate时将当前MYSQL_BIN_LOG.max_committed_transactions.state记录到MYSQL_BIN_LOG.max_committed_transactions.offset中；代码实现在`ordered_commit --> process_commit_stage_queue --> update_max_committed`中；

整个过程代码调用关系如下：

```
ordered_commit --> process_flush_stage_queue --> ha_flush_logs(fsync innodb prepare logs)
               |                             |__ assign_automatic_gtids_to_flush_group
               |                             |__ flush_thread_caches --> binlog_cache_mngr::flush --> stmt_cache->flush
               |                                                                                  |__ trx_cache->flush
               |__ flush_cache_to_file --> flush_io_cache
               |__ sync and commit stages

binlog_cache_data::flush --> set Transaction_ctx->sequence_number
                         |__ MYSQL_BIN_LOG::write_gtid, generate Gtid_log_event, relative sequence_number/last_committed
                         |__ MYSQL_BIN_LOG::write_cache --> do_write_cache
                                                        |__ write_incident

```

## 4. Slave端MTS实现