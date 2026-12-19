---
aliases:
  - "Linux命令速记"
  - "Linux 命令速记"
  - "命令查询"
tags:
  - 系统/Linux
---

# Linux 命令速查

先用 `pwd` 和 `id` 确认位置与身份。下面以 GNU/Linux 和 Bash 为例。`demo`、`alice`、`nginx.service` 都是示例名，要换成实际对象。

## 我想找一个东西

| 要找什么 | 直接查 | 说明 |
| --- | --- | --- |
| 当前路径和隐藏文件 | `pwd`、`ls -lah` | [[02 Linux 目录结构与路径\|常用目录]] |
| 命令从哪里来 | `type -a ls`、`command -v python3` | `which` 通常只查 PATH 中的外部命令 |
| 名为 .log 的文件 | `find . -type f -name '*.log'` | [[04 文件操作、查找与压缩#查名称、查内容、查命令\|按名称查]] |
| 哪一行出错 | `grep -in -- 'error' app.log` | 忽略大小写，显示行号 |
| 大文件末尾 | `tail -n 30 app.log`、`tail -F app.log` | 跟踪日志时用 `Ctrl + C` 退出 |
| 账号所属的组 | `whoami`、`id alice` | [[03 用户、用户组与 sudo\|主组与附加组]] |
| 文件为什么没权限 | `ls -ld . demo`、`namei -l ./demo` | [[05 文件权限与所有权\|逐级查看权限]] |
| 文件归哪个包 | `rpm -qf /usr/bin/ls` | 适用 RPM 系统，见 [[09 进程、服务与软件包#软件包与依赖\|软件包查询]] |

## 文件和存储

| 目的 | 示例 |
| --- | --- |
| 创建目录或空文件 | `mkdir -p demo/sub`、`touch demo/a.txt` |
| 复制、移动 | `cp -i demo/a.txt demo/b.txt`、`mv -i demo/b.txt demo/c.txt` |
| 可翻页阅读 | `less demo/a.txt`，按 `/` 搜索、`n` 向后、`q` 退出 |
| 看压缩包清单 | `tar -tzf archive.tar.gz`、`unzip -l archive.zip`，见 [[04 文件操作、查找与压缩#打包和压缩\|压缩与解压]] |
| 分区、挂载点 | `lsblk -f`、`findmnt -T .` |
| 剩余空间与目录占用 | `df -h .`、`du -sh .`，见 [[07 磁盘分区与文件系统挂载\|文件系统]] |

## 服务、网络和时间

| 目的 | 示例 |
| --- | --- |
| 看进程与父子关系 | `ps -ef`、`pstree -pu`、`top` |
| 运行状态与开机设置 | `systemctl is-active nginx`、`systemctl is-enabled nginx` |
| 对比单元和单元文件 | `systemctl list-units --all 'nginx*'`、`systemctl list-unit-files 'nginx*'` |
| 最近的服务日志 | `journalctl -u nginx -b -n 30 --no-pager`，见 [[11 系统日志与日志轮转\|日志]] |
| 网络与解析 | `ip -br address`、`ip route`、`getent hosts localhost`，见 [[08 IP 配置、域名解析与连通性\|连通性]] |
| 日期与定时计划 | `date '+%F %T'`、`crontab -l`、`atq`、`systemctl list-timers --all`，见 [[06 定时任务与一次性任务\|任务调度]] |

> [!tip] 只记一个查帮助的方法
> 外部工具用 `man 命令名`，Bash 内建命令用 `help 命令名`，配置格式可查 `man 5 crontab`。给管理员权限前先看 [[03 用户、用户组与 sudo#sudo 代表什么|sudo]]。

---

[[00 Linux 索引|Linux 索引]]
