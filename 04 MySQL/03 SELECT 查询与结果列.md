---
aliases:
  - "3 基本的SELECT语句"
  - "SQL 分类"
  - "DISTINCT"
  - "WHERE"
tags:
  - 数据库/MySQL
---

# SELECT 查询与结果列

写查询前先用一句话说清楚**从哪张表，选哪些行，显示哪些列**。例如，查 90 号部门员工的编号、姓和年基本工资。

## 从一句话翻译成 SQL

```sql
SELECT employee_id, last_name, salary * 12 AS annual_salary
FROM employees
WHERE department_id = 90
ORDER BY employee_id;
```

`FROM` 给出数据来源，`WHERE` 过滤明细行，`SELECT` 指定要展示的列或计算结果。原始样本有 3 行。这里把 `salary` 视作月薪，未计佣金。`SELECT 1;` 或 `SELECT 9 / 2;` 也可以在 MySQL 中直接计算，无需表。

## 列、常量、别名和标识符

```sql
SELECT '尚硅谷' AS corporation, last_name AS employee_name,
       salary * 12 * (1 + COALESCE(commission_pct, 0)) AS `ANNUAL SALARY`
FROM employees
WHERE employee_id IN (100, 176)
ORDER BY employee_id;

SELECT department_id, location_id FROM departments ORDER BY department_id;
SELECT * FROM `order`;
```

- 字符串用单引号。反引号用于引用标识符，如保留字表名 `order` 和有空格的别名。`AS` 常可省略，显式写更容易读。
- 固定列 `corporation` 在每行相同，合并数据源时可以作为来源标记。`SELECT *` 适合临时看表，固定报表最好列出字段。
- 佣金比例未知时，这道练习约定按 0 计算，故乘数为 `1 + 0`。空值不同于空字符串或数值 0。并非所有含空值的表达式都返回空，详见 [[04 运算符、空值与模式匹配#空值参与比较|NULL 规则]]。

## 为什么 74 和 73 都对

```sql
SELECT DISTINCT department_id FROM employees ORDER BY department_id;
SELECT COUNT(DISTINCT department_id) AS assigned_depts FROM employees;
SELECT COUNT(*) AS pairs_with_null
FROM (SELECT DISTINCT salary, department_id FROM employees) AS pairs;
SELECT COUNT(DISTINCT salary, department_id) AS pairs_without_null
FROM employees;
```

| 表达式 | 原始样本结果 | 怎么理解 |
| --- | --- | --- |
| `SELECT DISTINCT department_id` | 12 行 | 11 个非空部门编号和一行 `NULL` |
| `COUNT(DISTINCT department_id)` | 11 | 只数非空的不同编号 |
| 先对工资和部门号去重，再 `COUNT(*)` | 74 | 组合中包含未分配部门的员工 |
| `COUNT(DISTINCT salary, department_id)` | 73 | 在 MySQL 中，含任意空值的组合不计入 |

`DISTINCT` 放在列表前，对**整组投影列**去重。要数所有部门，查 `departments`，从员工表只能看见已有员工的部门。继续看 [[08 聚合函数、分组与筛选#三种 COUNT|分组计数]]。

## 查看表结构

```sql
DESC employees;
DESCRIBE departments;
```

`Field` 是列名，`Type` 是类型，`Null` 指示是否允许空值，`Default` 给出默认值，`Extra` 显示自增等附加属性。`Key` 里的 `PRI`、`UNI`、`MUL` 是索引提示。遇到复合索引或要确认外键时用 `SHOW CREATE TABLE employees;`。

> [!example]- 原图 · employees 字段、类型和索引
> ![[Pasted image 20241103174926.png|680]]

## SQL 的常见分类

| 类别 | 常见语句 | 用途 |
| --- | --- | --- |
| DDL | `CREATE`、`ALTER`、`DROP` | 定义或修改表、视图等对象 |
| DML | `INSERT`、`UPDATE`、`DELETE` | 增删改数据。有些教材把查询也划入 DML |
| DQL | `SELECT` | 单列出来讲查询时使用 |
| DCL | `GRANT`、`REVOKE` | 权限管理 |
| TCL | `COMMIT`、`ROLLBACK`、`SAVEPOINT` | 事务控制 |

本库约定关键字和常见函数名大写，表名与列名按实际定义拼写。库、表等名称的大小写行为受平台和 `lower_case_table_names` 等影响。**字符串比较**另看排序规则。MySQL 注释可用 `-- 注释`（第二个短横后留空格）、`# 注释` 和 `/* 多行注释 */`。

动手做 [[练习1 · 查询、筛选与排序#第三章 · 查询结果|SELECT 练习]]。参考 [SELECT 语法](https://dev.mysql.com/doc/refman/8.0/en/select.html) 和 [标识符大小写](https://dev.mysql.com/doc/refman/8.0/en/identifier-case-sensitivity.html)。

---

[[02 MySQL 环境与练习数据|← MySQL 环境与练习数据]] · [[00 MySQL 索引|MySQL 索引]] · [[04 运算符、空值与模式匹配|运算符、空值与模式匹配 →]]
