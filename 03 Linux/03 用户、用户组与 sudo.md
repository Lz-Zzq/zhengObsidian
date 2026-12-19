---
aliases:
  - "3 用户管理"
  - "usermod"
  - "passwd"
tags:
  - 系统/Linux
---

# 用户、用户组与 sudo

给一批用户共享访问权限，通常先建组，再把用户加入组，最后给目录分配合适的组权限。**先用 `id` 查现状，避免把原来的附加组覆盖掉。**

## 谁在执行命令

| 问题 | 命令 | 结果 |
| --- | --- | --- |
| 当前有效用户名 | `whoami` | 显示当前有效身份 |
| 登录终端记录 | `who am i` | 从登录记录查询当前终端，某些环境无记录 |
| 用户和组编号 | `id`、`id alice` | UID、主组 GID、附加组 |
| 系统能否解析该用户 | `getent passwd alice` | 也可反映系统配置的目录服务 |
| 查某个组 | `getent group dev` | 成员字段通常不含仅以此组作为主组的人 |

## 主组和附加组

主组由账户记录中的 GID 指定。附加组让一个账号同时参与多个协作组。下面是独立的管理示例，假定使用本地账号并有管理授权。

| 目的 | 示例 | 注意 |
| --- | --- | --- |
| 新增组 | `sudo groupadd dev` | `groupdel` 是删除组，名字相近，作用相反 |
| 新增账号并建家目录 | `sudo useradd -m -g dev alice` | `dev` 需要已存在。`-d 路径` 指定家目录，`-m` 请求创建目录 |
| 交互设置密码 | `sudo passwd alice` | 不在命令行或笔记里记录密码 |
| 把现有用户追加到组 | `sudo usermod -aG dev alice` | `-a` 追加。单独 `-G` 会重新指定附加组列表 |
| 更换主组 | `sudo usermod -g dev alice` | 和附加组不同，检查文件归属的影响 |
| 移出一个附加组 | `sudo gpasswd -d alice dev` | 不用于更换主组 |
| 更改家目录 | `usermod -d 新路径 用户名` | 仅改记录不等于移动已有文件。需要迁移时另核对 `-m` 和权限 |

`adduser` 在不同发行版可为交互工具或包装命令。`userdel` 和 `groupdel` 涉及账号或组删除，先确认进程、旧文件归属、主组依赖和备份。组成员变更后先用 `id alice` 看记录，再让目标用户重新登录，用 `id` 验证新会话。

## 三个账户文件

| 文件 | 字段顺序或含义 |
| --- | --- |
| `/etc/passwd` | 用户名、口令占位、UID、**GID**、描述、家目录、登录 Shell |
| `/etc/group` | 组名、口令占位、GID、成员列表 |
| `/etc/shadow` | 登录名、密码哈希或状态标记、上次修改、最小和最大间隔、警告期、不活跃期、到期日、保留字段。受限文件 |

## sudo 代表什么

`sudo` 按授权策略，以允许的目标用户运行指定命令，默认常是 root。用 `sudo -l` 检查本人获准的操作。管理员修改 sudoers 应使用带语法检查的 `visudo`。用户组记录与 sudo 授权规则分别管理。

> [!question]- 为什么加入 dev 后文件仍打不开
> 先看当前会话的 `id` 输出，再用 `ls -ld` 看每层父目录，确认有搜索权限。文件是否可读还受组权限位、ACL 及安全策略影响。见 [[05 文件权限与所有权#目录上的 x 是什么意思|目录权限]]。

条目参考 [groupadd](https://man7.org/linux/man-pages/man8/groupadd.8.html)、[usermod](https://man7.org/linux/man-pages/man8/usermod.8.html) 和 [passwd 文件格式](https://man7.org/linux/man-pages/man5/passwd.5.html)。

---

[[02 Linux 目录结构与路径|← Linux 目录结构与路径]] · [[00 Linux 索引|Linux 索引]] · [[04 文件操作、查找与压缩|文件操作、查找与压缩 →]]
