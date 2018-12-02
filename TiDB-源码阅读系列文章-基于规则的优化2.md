在 [基于规则的优化](https://pingcap.com/blog-cn/tidb-source-code-reading-7/) 一文中，我们介绍了几种 TiDB 中的逻辑优化规则，包括：列剪裁，最大最小消除，投影消除，谓词下推和构建节点属性，本篇将继续介绍更多的优化规则。

## 聚合消除
聚合消除会检查 SQL 查询中 `Group By` 语句所使用的列是否具有 `unique` 的属性，如果满足，则会将 `LogicalAggregation` 算子替换为 `LogicalProjection` 。这里的逻辑是当聚合函数按照具有 `unique` 属性的一列或多列分组时，下层算子输出的每一行都是一个单独的分组，这时就可以将聚合函数展开成具体的列或者内置的普通函数表达式。一个可以将聚合函数展开成列的查询：
```
select max(a) from t group by t.pk;
```
会被改写成：
```
select a from t;
```
一个可以将聚合函数展开为内置函数的查询：
```
select count(a) from t group by t.pk;
```
会被改写成：
```
select if(isnull(a), 0, 1) from t;
```
这里其实还可以做进一步的优化：如果列 `a` 上具有 `Not Null` 的 flag ，那么可以将 `if(isnull(a), 0, 1)` 直接替换为常量 `1` （目前代码中还没这个优化）。

对于大部分聚合函数，参数的类型和返回结果的类型一般是不同的，所以在展开聚合函数的时候会在参数列上构造 `cast` 函数，展开后的表达式会放在作为替换聚合算子的 `LogicalAggregation` 中。

如何知道 `Group By` 使用的列是否满足 `unique` 属性呢？尤其是当聚合算子的下层算子不是 `DataSource` 的时候。在 [基于规则的优化](https://pingcap.com/blog-cn/tidb-source-code-reading-7/) 一文中的“构建节点属性”章节提到，每个算子节点会维护这样一个信息：当前算子的输出会按照哪一列或者哪几列满足 `unique` 属性，所以在聚合消除中，可以通过查看下层算子的这个信息，再结合 `Group By` 用到的列判断当前聚合算子是否可以消除。

## 外连接消除
不同于 [基于规则的优化](https://pingcap.com/blog-cn/tidb-source-code-reading-7/) 一文中“谓词下推”章节提到的将外连接转换为内连接，这里外连接消除指的是将整个连接从查询中移除。

外连接消除需要满足一定条件：
* 条件 1 : `LogicalJoin` 算子的父亲算子只会用到 `LogicalJoin` 的 `outer child` 的列；
* 条件 2 :
  * 条件 2.1 : `LogicalJoin` 中的 `join key` 在 `inner child` 上满足 `unique` 属性；
  * 条件 2.2 : `LogicalJoin` 算子的父亲算子只会用到 `LogicalJoin` 的 `outer child` 的 `distinct` 列；

条件 1 和条件 2 必须同时满足，但条件 2.1 和条件 2.2 只需满足一条即可。
满足条件 1 和 条件 2.1 的一个例子是：
```
select t1.a from t1 left join t2 on t1.pk = t2.pk;
```
可以被改写成：
```
select t1.a from t1;
```
满足条件 1 和条件 2.2 的一个例子是：
```
select distinct(t1.a) from t1 left join t2 on t2.b = t2.b;
```
可以被改写成：
```
select distinct(t1.a) from t1;
```

这里的逻辑是：对于外连接， outer 表的每一行肯定会在连接的结果集里出现一次或多次，当 outer 表的行不能找到匹配时，或者只能找到一行匹配时，这行 outer 表记录在连接结果中只出现一次；当 outer 表的行找到多行匹配时，它在连接结果中出现多次；那么如果 inner 表按照 `join key` 满足 `unique` 属性，就不可能存在 outer 表的行能够找到多行匹配，所以这时 outer 表的每一行都会且仅会在连接结果中出现一次，而且上层算子只需要 outer 表的数据，那么外连接可以直接从查询中被去除掉。同理就可以很容易理解当上层算子只需要 outer 表的 `distinct` 数据时，外连接也可以被消除。

## 去关联
去关联这个优化规则稍微复杂一点。首先介绍下 TiDB 对于子查询的处理。

子查询分为非相关子查询和相关子查询，比如：
```
-- 非相关子查询
select * from t1 where t1.a > (select t2.a from t2 limit 1);
-- 相关子查询
select * from t1 where t1.a > (select t2.a from t2 where t2.b > t1.b limit 1);
```
对于非相关子查询， TiDB 会在 `expressionRewriter` 的逻辑中做两类操作：
* 将子查询展开，即直接执行子查询并获得结果，再改写原本的包含子查询的表达式；比如上述的非相关子查询，如果其返回的结果为 `1` ，那么整个查询会被改写为：
  ```
  select * from t1 where t1.a > 1;
  ```
  详细的代码可以参考 `expression_rewriter.go` 中的 `handleScalarSubquery` 和 `handleExistSubquery` 函数。
* 对于 `IN (subquery)` 这种查询，比如：
  ```
  select * from t1 where t1.a in (select t2.a from t2);
  ```
  会被改写成：
  ```
  select t1.* from t1 inner join (select distinct(t2.a) as a from t2) as sub on t1.a = sub.a;
  ```
  如果 `t2.a` 满足 `unique` 属性，根据上面介绍的聚合消除，查询会被进一步改写成：
  ```
  select t1.* from t1 inner join t2 on t1.a = t2.a;
  ```
  这里选择转化为 inner join 而不是展开子查询的原因是：子查询的结果集可能会很大，展开子查询需要将结果从 TiKV 都拉取到 TiDB 中，如果转化为上述的 inner join ，在选择 join 实现方式的时候可以考虑 `IndexLookUpJoin` ，那么对于 `t1` 表的每行数据，只需要根据 `t2.a` 的索引从 `TiKV` 返回一条数据到 `TiDB`。注意这个转化的结果不一定会比展开子查询更好，具体情况会受 `t2` 数据的影响，所以现在有参数控制这个转化是否打开，详细的代码可以参考 `expression_rewriter.go` 中的 `handleInSubquery` 函数。

对于相关子查询，TiDB 会在 `expressionRewriter` 中将整个包含相关子查询的表达式转化为 `LogicalApply` 算子。 `LogicalApply` 算子是一类特殊的 `LogicalJoin` ，特殊之处体现在执行逻辑上：对于 outer plan 返回的每一行记录，取出相关列的具体值传递给子查询，再执行根据相关子查询生成的 inner plan ，即 `LogicalApply` 在执行时只能选择类似 `Nested-Loop Join` 的方式，而普通的 `LogicalJoin` 则可以根据物理优化的代价模型选择最合适的执行方式，包括 `HashJoin` ， `MergeJoin` 和 `IndexLookUpJoin` ，后者生成的物理执行计划理论上一定会比前者更优。

去关联这一步就是试图将 `LogicalApply` 转化为等价的 `LogicalJoin` ，其核心思想是将 `LogicalApply` 的 inner plan 中包含相关列的那些逻辑提升到 `LogicalApply` 之中或之上，在提升后如果 inner plan 中不再包含任何的相关列，即不再引用任何 outer plan 中的列，那么 `LogicalApply` 就会被转换为普通的 `LogicalJoin` 。

具体的算子提升方式是：
* 如果 inner plan 的根节点是 `LogicalSelection` ，将其 filter 条件添加到 `LogicalApply` 的 join condition 中，然后将 `LogicalSelection` 从子树中删除，再递归地对子树提升相关列；一个例子是：
  ```
  select * from t1 where t1.a in (select t2.a from t2 where t2.b = t1.b);
  ```
  会被改写成类似下面这个查询：
  ```
  select * from t1 semi join t2 on t1.a = t2.a and t2.b = t1.b;
  ```
* 如果 inner plan 的根节点是 `LogicalMaxOneRow` ，即要求子查询最多输出一行记录，比如这个例子：
  ```
  select *, (select t2.a from t2 where t2.pk = t1.a) from t1;
  ```
  因为子查询出现在 projection field 里，所以在处理子查询时会对其生成的 plan tree 在根节点上加一个 `LogicalMaxOneRow` 限制最多产生一行记录，如果在执行时发现下层输出多于一行记录，则会报错。在这个例子中，子查询的 filter 条件是  `t2` 表主键上的等值条件，所以子查询肯定最多只会输出一行记录，而这个信息在“构建节点属性”这一步时会被发掘出来并记录在算子节点的 `MaxOneRow` 属性中，所以这里的 `LogicalMaxOneRow` 节点实际上是冗余的，于是可以从子树中移除，然后再递归地对子树提升相关列；
* 如果 inner plan 的根节点是 `LogicalProjection` ，则首先将这个投影算子从子树中移除，再根据 `LogicalApply` 的 join 类型判断是否需要在 `LogicalApply` 之上再加上一个 `LogicalProjection` ，具体来说是：对于非 semi-join 这一类的连接，inner plan 的输出列会保留在 `LogicalApply` 的结果中，所以这个投影操作需要保留，反之则不需要。最后，再递归地对删除投影算子后的子树提升相关列。
* 如果 inner plan 的根节点是 `LogicalAggregation` ：
  * 首先会检查这个聚合算子是否可以被提升到 `LogicalApply` 之上再执行。比如对于查询：
    ```
    select *, (select sum(t2.b) from t2 where t2.a = t1.pk) from t1;
    ```
    最初生成的 logical plan tree 片段会如下：
	
	![avatar](./pics/1.png)

    将聚合提升到 `LogicalApply` 后的 plan tree 片段会是：

	![avatar](./pics/2.png)

    去关联后最终生成的 plan tree 片段会是：

	![avatar](./pics/3.png)

    聚合提升有很多限定条件：
    * `LogicalApply` 的 join 类型必须是 inner join 或者 left outer join 。 `LogicalApply` 是根据相关子查询生成的，只可能有 3 种 join 类型，第三种是 semi join ，具体可以参考 `expression_rewriter.go` ，限于篇幅在此就不对此做展开了。对于 semi join 类型的 `LogicalApply` ，因为 inner plan 的输出列不会出现在连接的结果中，所以无法将聚合提升到 `LogicalApply` 之上。
    * `LogicalApply` 本身不能包含 join condition 。以上面给出的查询为例，可以看到聚合提升后会将子查询中包含相关列的 filter 条件添加到 `LogicalApply` 的 join condition 中，如果 `LogicalApply` 本身存在 join condition ，那么聚合提升后聚合算子的输入（连接算子的输出）就会和在子查询中时聚合算子的输入不同，导致聚合算子结果不正确。
    * 子查询中用到的相关列在 outer plan 输出里具有 `unique` 属性。以上面查询为例，如果 `t1.pk` 不满足唯一性，假设 `t1` 有两条记录满足 `t1.pk = 1` ， `t2` 表只有一条记录 `t2.a = 1, t2.b = 2` ，那么该查询会输出两行相同的 `sum(t2.b)= 2` ，但对于聚合提升后的 plan tree ，则会生成错误的一行 `sum(t2.b) = 4` 。当 `t1.pk` 满足唯一性后，每一行 outer plan 的记录都对应连接结果中的一个分组，所以其聚合结果会和在子查询中的聚合结果一致。
    * 聚合函数必须满足当输入为 `null` 时输出结果也一定是 `null` 。这是为了在子查询中没有匹配结果的特殊情况下维持正确性，以上面查询为例，当 `t2` 表没有任何记录满足 `t2.a = t1.pk` 时，子查询中不管是什么聚合函数都会返回 `null` 结果，为了保留这种特殊情况，在聚合提升的同时， `LogicalApply` 的 join 类型会被强制改为 left outer join ，所以在这种没有匹配的情况下， `LogicalApply` 输出结果中 inner plan 部分会是 `null` ，而这个 `null` 会作为新添加的聚合算子的输入，为了提升前结果一致，其结果也必须是 `null` 。

    将聚合提升后会再递归地对子树提升相关列。
    
  * 对于根据上述条件判定不能提升的聚合算子，再检查 `LogicalAggregation` 的子节点是否为 `LogicalSelection` 算子，并将其 filter 条件添加到 `LogicalApply` 的 join condition 中，这种情况下 `LogicalAggregation` 依然会被保留，但会将 filter 条件中涉及的 inner 表的列添加到聚合算子的 `Group By` 中。比如对于查询：
    ```
    select *, (select count(*) from t2 where t2.a = t1.a) from t1;
    ```
    其生成的最初的 plan tree 片段会是：

	![avatar](./pics/4.png)

    因为聚合函数是 `count(*)` ，不满足当输入为 `null` 时输出也为 `null` 的条件，所以它不能被提升到 `LogicalApply` 之上，但它可以被改写成：

	![avatar](./pics/5.png)

    注意 `LogicalAggregation` 的 `Group By` 新加了 `t2.a` 。

    进而在去关联后会变为：

	![avatar](./pics/6.png)

## 总结
这是基于规则优化的第二篇，后续还将介绍更多逻辑优化规则：聚合下推， `TopN` 下推和 `join reorder` 。
