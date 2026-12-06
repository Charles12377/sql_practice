# sql_practice

跟着《SQL 必知必会（第 5 版）》逐章敲下来的 SQL 练习仓库：**21 个章节脚本**，从单表查询一路做到子查询、多表连接、视图、存储过程、事务和游标，覆盖了 MySQL 日常开发所需的主要语法。

## 练习清单

| 阶段 | 文件 | 知识点 |
| --- | --- | --- |
| 单表查询 | `ch2_select.sql` | `SELECT`、`DISTINCT`、限制列与去重 |
| | `ch3_select_order.sql` | `ORDER BY` 多列排序、`DESC` |
| | `ch4_select_where.sql` | `WHERE` 等值/范围过滤 |
| | `ch5_select_where_not_in.sql` | `NOT`、`IN`、`BETWEEN`、空值判断 |
| | `ch6_select_where_like.sql` | `LIKE` 通配符与模糊匹配 |
| | `ch7_select_calculate.sql` | 计算字段、拼接、`AS` 别名、算术运算 |
| | `ch8_select_function.sql` | 文本、数值、日期函数 |
| | `ch9_select_aggregate.sql` | `COUNT` / `SUM` / `AVG` / `MAX` / `MIN` |
| 复杂查询 | `ch10_select_groupby_having.sql` | 分组聚合与 `HAVING` 过滤分组 |
| | `ch11_select_subquery.sql` | 子查询、关联子查询、`EXISTS` |
| | `ch12_select_join.sql` | 内连接、自连接、外连接 |
| | `ch13_select_join_senior.sql` | 多表连接、连接 + 聚合组合 |
| | `ch14_select_union.sql` | `UNION` / `UNION ALL` 结果合并 |
| 数据操作 | `ch15_insert.sql` | 单行/多行插入、`INSERT SELECT` |
| | `ch16_update_delete.sql` | 更新与删除、带条件的危险操作 |
| 数据库对象 | `ch17_create_operate.sql` | 建表、修改表结构、约束、主外键 |
| | `ch18_view.sql` | 视图的创建、使用与删除 |
| | `ch19_stored_procedure.sql` | 存储过程、参数、流程控制 |
| 高级特性 | `ch20_transaction.sql` | 事务、`COMMIT` / `ROLLBACK`、隔离性 |
| | `ch21_cursor.sql` | 游标遍历结果集 |

## 样例数据

脚本基于《SQL 必知必会》配套的 `crashcourse` 示例库（`Products`、`Vendors`、`Customers`、`Orders`、`OrderItems` 等表）。建库与造数脚本可从同目录下的姊妹仓库 `sql_senior` 取用：

```sql
-- 先建表，再灌数据
SOURCE create.sql;
SOURCE populate.sql;
```

## 运行方式

脚本按 MySQL 语法编写，任选一种方式执行：

- 命令行：`mysql -u root -p crashcourse < ch4_select_where.sql`
- 图形化客户端（VSCode 数据库插件 / Navicat / DataGrip）：打开文件后整段或按语句选中执行

## 仓库说明

- 文件按书的章节编号命名（`chX_主题.sql`），一个文件对应一章的示例与课后练习，方便按顺序复盘。
- 每章内容以"可逐条执行、看到结果"为原则编写，注释较少，重点在把语法敲熟。
- 根目录附《SQL 必知必会（第 5 版）》PDF，作为对照教材。

## 配套仓库

| 仓库 | 内容 |
| --- | --- |
| [sql_practice](https://github.com/Charles12377/sql_practice) | 本仓库，SQL 基础到进阶语法 |
| [sql_senior](https://github.com/Charles12377/sql_senior) | 索引、执行计划、查询优化、锁与事务等 MySQL 高级主题 |

## 参考

《SQL 必知必会（第 5 版）》，Ben Forta 著。