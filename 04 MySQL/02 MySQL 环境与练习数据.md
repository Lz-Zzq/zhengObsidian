---
aliases:
  - "2 数据库环境搭建"
  - "MySQL 安装"
  - "atguigudb"
tags:
  - 数据库/MySQL
---

# MySQL 环境与练习数据

把环境拆成**客户端、服务器、当前数据库、字符集**四项。客户端能启动只说明命令可用，真正查询成功还要有运行中的服务器、正确的连接目标和访问权限。

## Windows 从哪里看

| 位置 | 怎么确认 | 易混点 |
| --- | --- | --- |
| 客户端程序 | PowerShell 中 `Get-Command mysql`、`mysql --version` | 本机检查到的客户端在 `D:\Program Files\MySQL\MySQL Server 8.0\bin`，版本 8.0.40。服务器版本要连接后查询 |
| 服务 | `Get-Service -Name '*mysql*'` | 服务名可自定义。多实例时要核对端口、服务参数和实际路径 |
| 服务端安装目录与数据目录 | 连接后查 `@@basedir`、`@@datadir` | `C:\ProgramData\MySQL\MySQL Server 8.0\Data` 是可能的位置，不能靠示例猜本机路径 |
| 配置和 PATH | 检查服务启动参数中的 `--defaults-file`，可能使用 `my.ini` | PATH 决定终端优先找到哪个程序，和数据库文件的位置是两回事 |

已有服务器时，先确认要连接的实例和凭据。仅在需要新环境时才安装与系统匹配的 MySQL Server 和客户端，记录服务名、端口、字符集及数据目录。命令行连接示意为 `mysql -h 127.0.0.1 -P 3306 -u 你的账号 -p`，小写 `-p` 会提示输入密码，大写 `-P` 指端口。

```sql
SELECT VERSION() AS server_version, DATABASE() AS current_db,
       @@port AS server_port, @@sql_mode AS sql_mode;
SELECT @@basedir, @@datadir, @@character_set_server,
       @@character_set_connection, @@collation_server;
SHOW DATABASES;
```

## 导入练习库之前

> [!warning] 配套脚本含有 DROP TABLE
> [本机 atguigudb.sql](file:///C:/Users/26600/Desktop/MySQL/%E8%B5%84%E6%96%99/atguigudb.sql) 在脚本内部选择 `atguigudb` 并重建表。使用独立的练习实例，先检查同名库并保留可恢复备份。只在客户端先 `USE` 一个别的库，挡不住脚本自己的 `USE`。

1. 在隔离练习环境确认数据库清单。已有课程数据时直接从下一节核对，无需重复导入。
2. 首次导入可在 `mysql` 客户端中使用 `source C:/Users/26600/Desktop/MySQL/资料/atguigudb.sql`。`source` 是客户端命令。图形客户端可用“打开 SQL 脚本”，先阅读再执行。
3. 确认没有执行错误后切换到练习库，查看表和行数，避免把导入到一半的状态当成正确答案。

## 核对数据版本

```sql
USE atguigudb;
SHOW TABLES;
SELECT COUNT(*) AS employees_n,
       COUNT(DISTINCT job_id) AS jobs_n,
       COUNT(commission_pct) AS commission_n
FROM employees;
SELECT COUNT(*) AS departments_n FROM departments;
SELECT employee_id, first_name, last_name
FROM employees WHERE department_id IS NULL;
```

| 检查项 | 本机配套原始数据 |
| --- | --- |
| 员工、部门 | 107、27 |
| 工种数、佣金比例非空的员工数 | 19、35 |
| 没分配部门的员工 | 178，Kimberely Grant |

数据变动后，答案行数可能变化。优先比较查询语义，必要时用 [[06 多表连接与集合运算#七种连接结果|连接行数]] 继续检查。

## 字符集与版本

旧版 5.7 教程常见 `latin1` 和 `utf8`。如果要存完整 UTF-8 字符，优先明确选择 **`utf8mb4`**。MySQL 8.0 中的 `utf8` 是旧的三字节字符集别名。字符集决定可表示哪些字符，排序规则决定字符串比较和排序的规则。

```ini
[mysql]
default-character-set=utf8mb4

[mysqld]
character-set-server=utf8mb4
collation-server=utf8mb4_unicode_ci
```

这是配置含义示意。先确认实际读取的配置文件和版本支持，备份配置，按需要安排服务重启并复查。改变默认值不会自动转换既有表。旧课员工表使用三字节字符集，做中文长度示例时还要确认客户端连接编码。

## 旧版 Linux 课程的安装思路

CentOS 7 旧例把 MySQL 5.7 RPM 拆成 common、libs、client、server，并用 `systemctl status mysqld` 查看服务。当前操作要以发行版和可用软件源为准，先检查已有 MariaDB/MySQL 包、依赖、数据和服务，再采用相容的安装方式。不要跳过依赖卸载库或把示例弱口令写进脚本。参见 [[09 进程、服务与软件包#软件包与依赖|RPM、yum 与 dnf]]。

卸载前先备份并在隔离环境验证恢复，清点服务、配置和数据目录。常规卸载使用系统或厂商卸载工具，之后核对残留的 PATH 与服务。数据库目录和注册表不要当作普通缓存清理。

本机资料为[第 2 章环境搭建](file:///C:/Users/26600/Desktop/MySQL/%E7%AC%AC02%E7%AB%A0_MySQL%E7%8E%AF%E5%A2%83%E6%90%AD%E5%BB%BA.pdf)。版本核对见 [MySQL Windows 安装文档](https://dev.mysql.com/doc/refman/8.0/en/windows-installation.html) 和 [utf8mb4](https://dev.mysql.com/doc/refman/8.0/en/charset-unicode-utf8mb4.html)。

---

[[01 关系数据库与表的关联|← 关系数据库与表的关联]] · [[00 MySQL 索引|MySQL 索引]] · [[03 SELECT 查询与结果列|SELECT 查询与结果列 →]]
