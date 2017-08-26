## 1. 简介
Metadata Lock，顾名思义，是对元数据的保护。MDL是在5.5中引入的，之前版本对于元数据也有保护，但实现为语句级别的，当语句结束后元数据相关的锁就会被释放掉。这种实现会导致两个主要的问题：

  * 无法实现RR隔离级别，比如以下场景：

```
tx1: BEGIN;
tx1: SELECT * FROM tbl; -- 获取元数据锁，返回(c1,c2)，释放元数据锁
tx2: ALTER TABLE tbl DROP COLUMN c2; -- 获取元数据锁，成功，释放元数据锁
tx1: SELECT * FROM tbl; -- 返回(c1)，不可重复读
tx1: END;
```

  * 备库重放经常出错然后停止，比如以下场景：

```
tx1: BEGIN;
tx1: INSERT INTO tbl(c1, c2) VALUES(v1, v2);
tx2: ALTER TABLE tbl DROP COLUMN c2; -- commit并写入binlog 1
tx1: END; -- commit，写入binlog 2，备库先重放binlog 1，重放binlog 2时出错
```

于是5.5版本引入了MDL，实现为事务级别，事务中获取的MDL锁在事务提交或回滚时释放，并在后续版本中针对最初实现做了很多优化，包括：
  * MDL lock hash函数的修改;
  * 把保存MDL lock的hash表分区提升并发性能
  * Lock-free MDL hash table (5.7)
  * 对常用锁模式的Lock-free加锁 (5.7)

本文将介绍5.7中的实现。

## 2. MDL使用
内核开发过程中有时候需要使用MDL子系统，关于MDL使用有几个重要的概念：
  * MDL_key, 用来标识要加锁的目标对象，是一个三元组，namespace:db_name:table_name；db_name和table_name很好理解，namespace是一个枚举，表示目标对象的分类，根据namespace判定后续的db_name和table_name是否有效。目标对象分为两大类，范围锁(scoped lock)和目标锁(object lock)，常见的范围锁类型包括GLOBAL, SCHEMA, TABLESPACE和COMMIT，常见的目标锁类型主要为TABLE。MDL_key在代码中的定义为：

       ```
       struct MDL_key
       {
           enum enum_mdl_namespace
          ｛
               GLOBAL = 0,         // global范围锁
               TABLESPACE,         // 表空间范围锁
               SCHEMA,             // 数据库范围锁
               TABLE,              // 表目标锁
               ...
               COMMIT,             // commit范围锁
           ｝;
           char m_ptr[];
       }
       ```

       三元组以字符串的方式连续存储在m_ptr中。
  * enum_mdl_type，加锁的模式，包括：

    ```
    MDL_INTENTION_EXCLUSIVE           IX         // 只用于范围锁
    MDL_SHARED                        S          // 只能读metadata，不能读写表数据，如检查表是否存在时用这个锁
    MDL_SHARED_HIGH_PRIO              SH         // 只能读metadata，不能读写表数据，用于填充INFORMATION_SCHEMA，或者show create table时，和S区别在于若其他线程持有S锁，且等待队列中有X锁时，可以直接获取锁(S锁需要等待X模式先被授予)
    MDL_SHARED_READ                   SR         // 可以读表数据，select语句，lock table xxx read用这个
    MDL_SHARED_WRITE                  SW         // 可以写表数据，DML语句和select for update使用
    MDL_SHARED_UPGRADABLE             SU         // 可升级锁，可以升级为SNW或者X锁，ALTER TABLE用
    MDL_SHARED_NO_WRITE               SNW        // 其它线程能读metadata和表数据，但不能写表数据，持锁者可以读写表数据，可以升级成X锁，ALTER TABLE用
    MDL_SHARED_NO_READ_WRITE          SNRW       // 其它线程能读metadata，但不能读写表数据，持锁者可以读写表数据，可以升级成X锁，LOCK TABLES xxx WRITE用
    MDL_EXCLUSIVE                     X          // 排它锁，可以写元数据，禁止其它线程读元数据，CREATE/DROP/RENAME/ALTER TABLE用
    ```

元数据读写和表数据读写；ix和su；范围锁用ix s x；核心是冲突矩阵，包括两个；

  * enum_mdl_duration，锁获得后持续的时间范围
  * MDL_request，一次锁请求的封装

## MDL实现

### 实现锁的基本要素
基本原子操作
等待队列，睡眠和唤醒
PG实现
mutex rwlock cond spin

### 具体实现
数据结构
调用栈

### Deadlock detector

### Lock-free Hash Table