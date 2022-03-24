## 背景
数据处理时，更新(upsert) RDBMS 表是比较普遍的场景。目前，Byzer-lang 能够更新 MySQL 表。代码`save append result_set as jdbc.`db.table_1` where idCol="c1"`。
`result_set` 有如下数据
|c1|c2|
|---|---|
|1 |"a_updated"|
|2 | "b" |


`table_1` 有如下记录
|c1|c2|
|---|---|
|1 |"a"|

执行时，比较 c1 字段，若值已经存在，则更新其他字段；否则插入一条新记录。完成后，`table_1` 变为

|c1|c2|
|---|---|
|1 |"a_updated"|
|2 | "b" |

我们希望 Byzer-lang 具备更新(upsert) Oracle 表的能力。

## 设计
各家 RDBMS 提供了不同 `sql` 实现 `upsert` 语义。Oracle 提供了 [merge into](https://docs.oracle.com/database/121/SQLRF/statements_9017.htm#SQLRF01606) 语句。
因而，byzer-lang 将结果集转化为 n 条 `merge into` 语句，通过 JDBC 协议提交至Oracle，提交或者回滚事务。


## 使用方式
这里有几点要注意:
1) 事务控制
2) 更新时，结果集和表 schema 对齐

### 事务控制
目前， byzer-lang `batchSize` 条数据 提交一次事务，若有异常，则回滚。为了避免脏数据，`batchSize` 需要大于等于结果集条数。
### schema 对齐
byzer-lang 默认结果集字段名称和数据类型与目标表一致，否则更新失败。例如以下语句执行报错，因为 `concat(c2, "upd") ` 没有显式声明字段名。
```sql
select c1, concat(c2,"upd") as updated;

save append updated as jdbc.`db1.table1`;
```
