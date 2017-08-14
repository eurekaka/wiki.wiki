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
[gpadmin@~/workspace/install/data]$ mysqlbinlog master-bin.000002 | grep last_committed
#170814 11:48:16 server id 1  end_log_pos 259 CRC32 0xb7cf2899 	GTID	last_committed=0	sequence_number=1
#170814 11:48:22 server id 1  end_log_pos 513 CRC32 0x8bfdd3a0 	GTID	last_committed=0	sequence_number=2
#170814 11:48:35 server id 1  end_log_pos 767 CRC32 0x56e7f3f7 	GTID	last_committed=2	sequence_number=3
#170814 11:48:49 server id 1  end_log_pos 1021 CRC32 0xb601ea8f 	GTID	last_committed=3	sequence_number=4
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
5.7同时支持基于schema和基于binlog组提交的并行复制，由参数slave_parallel_type控制，当为DATABASE时，启用基于schema的机制，当为LOGICAL_CLOCK时启用基于binlog组提交的机制。

当调用START SLAVE命令时，slave实例上会启动IO线程和SQL线程(coordinator线程)，coordinator线程入口函数及顶层调用关系为：

```
handle_slave_sql --> slave_start_workers //fork worker线程，数量由参数slave_parallel_workers决定
                 |__ exec_relay_log_event //while循环调用，每次调用处理一个日志event
                 |__ slave_stop_workers //STOP SLAVE
```

整体的逻辑为，coordinator线程通过调用next_event从relay log读取一个日志event，再调用apply_event确定当前event应当下发到workers做并行重放，还是必须由coordinator自己做串行重放，如果确定应当下发到workers，则调用append_item_to_jobs将当前event添加到相应worker的工作队列中。相关函数调用关系为：

```
exec_relay_log_event --> next_event --> read_log_event
                     |              |__ mts_checkpoint_routine //检查是否需要做checkpoint，后面介绍
                     |__ apply_event_and_update_pos --> apply_event
                                                    |__ append_item_to_jobs (pass the job to worker, da first)

apply_event --> wait_for_workers_to_finish --> mts_checkpoint_routine //等待之前的并行workers执行结束
            |__ apply_gtid_event --> do_apply_event(Incident_log_event) --> gtid_pre_statement_checks
            |__ do_apply_event
            |....................(上下不同分支，下为可下发到worker，上为需coordinator做重放)
            |__ get_slave_worker --> schedule_next_event
                                 |__ get_lease_occupied_worker
```

一个事务的所有日志event(在slave上称为一个group)会被下发到同一个worker执行，一个组提交里的所有事务可以在多条worker线程上并行回放。

slave线程的调用关系为：

```
slave_worker_exec_job_group --> slave_worker_exec_event(while loop to pop job) --> update vars like CGEP
                            |                                                  |__ do_apply_event_worker --> do_apply_event
                            |__ slave_worker_ends_group(after breaking loop) --> commit_positions(update Slave_job_group in gaq)
                                                                             |__ update CGEP related

```

调用关系中有提到gaq等，这是coordinator和workers之间通信的变量，主要相关的一些类包括：

```
class Relay_log_info: public Rpl_info //记录coordinator线程状态
{
    Slave_worker_array workers; //workers线程数组
    Slave_committed_queue gaq; //G(lobal)A(ssigned)Q(queue)，记录各事务在各worker上的分发状态，每个事务一个entry，entry类型为Slave_job_group
    Preallocated_array<Slave_job_item, 8, true> curr_group_da; //d(efferred) a(rray)，当前事务的一些日志event不能确定是否能下发到worker时，放进这个数组里，比如Gtid_log_event, Begin Query event
}

class Slave_worker: public Relay_log_info //记录每条worker线程状态
{
    Slave_jobs_queue jobs; //工作队列，每个元素类型为Slave_job_item
    Relay_log_info *c_rli; //coordinator指针
    ulong id;
    ulong gaq_index; //当前执行事务在coordinator线程gaq中的下标
}

typedef struct Slave_job_item //每条日志封装成一个job
{
    Log_event *data; //日志event
    uint relay_number;
    my_off_it relay_pos;
} Slave_job_item;

typedef struct st_slave_job_group //每个事务一个group，记录当前事务状态
{
    ulong worker_id;
    Slave_worker *worker; //被下发到的worker
    int32 done; //当前事务是否回放完成
} Slave_job_group;
```

coordinator和worker的交互流程为：
* 对一个事务开始的日志event，包括BEGIN和Gtid_log_event，函数get_slave_worker会构建一个Slave_job_group用来表示当前事务，并加入到Relay_log_info的gaq中；
* 同样在get_slave_worker中，对于暂时不能确定能否下发到worker的事务，如上所述的刚读取到BEGIN或Gtid_log_event，将它们加入到Relay_log_info.curr_group_da中；
* 当后续的日志event在get_slave_worker中判断可以下发，并且返回相应的worker指针后（从apply_event返回后），coordinator会调用append_job_items先将之前存放在Relay_log_info.curr_group_da中的Slave_job_item添加到相应的worker的Slave_worker.jobs队列中，然后再将当前日志event添加到该jobs队列中，worker线程会从jobs队列读取并回放日志；
* 当worker执行完当前事务后，会把Relay_log_info.gaq中该事务对应的Slave_job_group里的done标记为真；
* coordinator会调用函数mts_checkpoint_routune定期做“checkpoint”操作，将Relay_log_info.gaq中已经执行结束的事务移出队列，移出方式为从队列头开始检查，如果done为真则移出，否则停止扫描，并标记Low Water Mark为移出的最大编号事务；函数调用为：

```
mts_checkpoint_routine --> check if needed //检查距离上次checkpoint是否足够时间和执行了足够多事务
                       |__ gaq->move_queue_head(remove done Slave_job_group and update lwm)
                       |__ flush_info
```

基于schema的并行复制和上述介绍的代码实现时耦合在一起的，不过在get_slave_worker中是通过日志event涉及的schema对象获取worker（函数实现为map_db_to_worker），并将db到worker的映射关系保存在coordinator的一个hash表中(Relay_log_info.mapping_db_to_worker)，hash entry的结构为：

```
typedef struct st_db_worker_hash_entry
{
    const char *db;
    Slave_worker *worker;
    long usage; //使用这个分发映射关系的事务数量
} db_worker_hash_entry
```

## 5. 总结
5.7实现了基于主机binlog组提交分组信息的并行复制，去除了对于schema的限制，简化了coordinator线程分组逻辑。实际上，slave端的分组也并不完全由master组提交决定，这点从代码中binlog_prepare时获取last_committed而不是ordered_commit时可以看出。