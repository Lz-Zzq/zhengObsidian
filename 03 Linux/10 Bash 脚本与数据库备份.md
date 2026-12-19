---
aliases:
  - "10 Shell"
  - "Shell 脚本"
  - "mysqldump"
tags:
  - 系统/Linux
---

# Bash 脚本与数据库备份

Shell 负责解释命令、展开参数、连接输入输出并启动程序。这里用 **Bash**。直接执行 `./demo.sh` 需要正确的首行和执行权限，用 `bash demo.sh` 则由指定的解释器读文件。`sh demo.sh` 可能换成不支持 Bash 扩展的解释器。

## 变量与传参

```bash
#!/usr/bin/env bash
course="Linux"
stamp=$(date '+%F')
readonly label="study"
printf '%s %s %s\n' "$course" "$stamp" "$label"
printf 'argc=%s\n' "$#"
for arg in "$@"; do
    printf '<%s>\n' "$arg"
done
```

执行 `bash demo.sh "a b" c`，参数个数为 2，循环依次得到 `<a b>` 与 `<c>`。变量名由字母、数字和下划线组成且不能以数字开头，赋值等号两边没有空格。变量展开通常加双引号，防止按空白分词和通配符展开。

| 写法 | 含义 |
| --- | --- |
| `$HOME`、`$PWD`、`$USER`、`$SHELL` | 家目录、当前目录、用户名、通常为登录 Shell。实际有效身份用 `id` 核实 |
| `set`、`env`、`export name=value` | 查看 Shell 变量等、查看导出的环境、让子进程继承变量。输出可能含隐私，不要直接分享 |
| `unset name`、`readonly name=value` | 撤销普通变量、标记只读 |
| `source 文件` | 在当前 Shell 执行可信文件，可能改变环境。编辑系统级 `/etc/profile` 会影响其他用户 |
| `$0`、`$1`…`$9`、`${10}`、`$#` | 脚本或调用名、位置参数、参数个数 |
| `"$@"`、`"$*"` | 前者分别保留参数边界，后者按 IFS 首字符连成一个词 |
| `$$`、`$!`、`$?` | Shell 的进程标识、最近后台作业的 PID、上一条命令的退出状态 |
| `$(命令)`、`$((算式))` | 命令替换取标准输出并移除末尾换行，算术展开做整数计算 |

`#` 开头可写注释。多行说明建议每行加 `#`。课上 `: <<'END'` 到单独一行 `END` 的写法实质是给空命令输入 here-document。

## 判断、循环和函数

`[` 是命令，内部比较符前后要留空格。退出状态 0 表示成功，非零可能表示条件不成立或执行出错。`test` 的字符串比较用 `=`，整数比较用 `-eq -ne -lt -le -gt -ge`。`-e -f -d` 分别判断存在、普通文件、目录，`-r -w -x` 测试访问权限。

```bash
#!/usr/bin/env bash
add_two() {
    if (( $# != 2 )); then
        printf 'usage: add_two N M\n' >&2
        return 2
    fi
    local n
    for n in "$@"; do
        if [[ ! $n =~ ^[0-9]{1,8}$ ]]; then
            printf 'need 1-8 decimal digits\n' >&2
            return 2
        fi
    done
    printf '%d\n' "$((10#$1 + 10#$2))"
}
add_two "$@"
```

输入 `08 12` 时输出 20。先约束为两组不超过八位的十进制非负数字，`10#` 明确指定十进制。原来 `(2+3)×4` 的示例可写作 `echo "$(((2+3)*4))"`。旧式 `expr 3 + 3` 的运算符要与操作数分开，乘号需防止被 Shell 展开。

```bash
case "${1:-help}" in
    list) printf 'list\n' ;;
    help) printf 'help\n' ;;
    *)    printf 'unknown\n' >&2 ;;
esac

for ((i=1; i<=3; i++)); do printf '%d\n' "$i"; done
while IFS= read -r line; do
    printf '%s\n' "$line"
done
```

`if / elif / else / fi` 做多条件分支，`case / esac` 做模式匹配。`read -r -p "名称 " -t 10 name` 在交互终端提示并最多等待 10 秒。`basename /tmp/a.txt .txt` 得 `a`，`dirname /tmp/a.txt` 得 `/tmp`。

## 重定向和管道

| 写法 | 效果 |
| --- | --- |
| `cmd < in.txt` | 从文件读取标准输入 |
| `cmd > out.txt`、`cmd >> out.txt` | 覆盖或追加标准输出 |
| `cmd > out.txt 2>&1` | 先改标准输出，再把标准错误指向相同位置。先后顺序有影响 |
| `cmd1 \| cmd2` | 把前一个命令的标准输出送给后一个命令。Bash 下 `set -o pipefail` 可反映上游失败 |

## 备份案例

目标是把练习库导出为一个带时间的 gzip 文件，**导出与压缩都成功，才标记为完成**。前提是已配置具备所需最小权限的 MySQL 客户端登录路径 `study_backup`，并能由实际执行脚本的账号使用。示例默认库名 `hspedu` 可换成自己的实验库。

```bash
#!/usr/bin/env bash
set -eu
set -o pipefail
umask 077
dest="$HOME/db-backups"
db=hspedu
mkdir -p -- "$dest"
tmp=$(mktemp "$dest/.partial.XXXXXXXX")
trap 'rm -f -- "$tmp"' EXIT
stamp=$(date '+%Y-%m-%d_%H%M%S')
out="$dest/${db}_${stamp}_${tmp##*.}.sql.gz"
mysqldump --login-path=study_backup --single-transaction \
    --no-tablespaces "$db" | gzip -c > "$tmp"
gzip -t -- "$tmp"
mv -- "$tmp" "$out"
trap - EXIT
printf 'saved %s\n' "$out"
```

1. 用 `bash -n 脚本名` 检查语法。登录路径只降低口令直接暴露的风险，登录文件仍应限制访问。不要把密码放入脚本或命令行。
2. `--single-transaction` 适合 InnoDB 等事务表的一致性读取，备份期间避免并发修改表结构。按恢复需求核对是否还要例程、事件、权限等。
3. `gzip -t` 只验证压缩流。仍要在隔离的空测试库里恢复并比对表结构、行数和代表性查询。参见 [[13 内核源码导读与备份恢复#怎样验证备份能恢复|恢复验证]]。
4. 原例的清理逻辑应按修改时间筛选，先用 `find "$HOME/db-backups" -type f -name 'hspedu_*.sql.gz' -mtime +10 -print` **预览**。GNU find 按完整 24 小时段取整，`+10` 意味着至少过去 11 个完整时段。`-atime` 看的是访问时间，不适合推断生成时间。
5. 确认手动备份和恢复都可靠之后，才考虑 [[06 定时任务与一次性任务|定时任务]]、异地副本和保留数量。上面脚本不会按天批量删除已有备份。

参考 [Bash 手册](https://man7.org/linux/man-pages/man1/bash.1.html)、[mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html) 和 [mysql_config_editor](https://dev.mysql.com/doc/refman/8.0/en/mysql-config-editor.html)。

---

[[09 进程、服务与软件包|← 进程、服务与软件包]] · [[00 Linux 索引|Linux 索引]] · [[11 系统日志与日志轮转|系统日志与日志轮转 →]]
