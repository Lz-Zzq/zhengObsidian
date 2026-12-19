---
aliases:
  - "2 目录结构"
  - "FHS"
  - "根目录"
tags:
  - 系统/Linux
---

# Linux 目录结构与路径

Linux 把文件系统组织成一棵以 **`/`** 为根的目录树。不同磁盘可以挂在这棵树的不同位置。`/root` 通常是 root 账号的家目录，两者含义不同。

## 根据目的找目录

| 想找什么 | 去哪里看 | 例子或注意事项 |
| --- | --- | --- |
| 当前用户自己的文件 | `~`、`/home/用户名` | 普通用户常在 `/home` 下，实际位置看 `$HOME` |
| 系统配置 | `/etc` | `/etc/hosts`、`/etc/fstab`、`/etc/passwd` |
| 可执行工具 | `/bin`、`/sbin`、`/usr/bin`、`/usr/sbin` | 许多发行版已将前两个链接至 `/usr` 下相应位置 |
| 本机自行安装的软件 | `/usr/local`、`/opt` | `/usr/local/bin` 常放本机安装的命令。`/opt` 常放独立软件包 |
| 库和文档 | `/lib`、`/usr/lib`、`/usr/share` | 库路径依架构而异，手册常在 `/usr/share/man` |
| 可变的持久数据 | `/var` | `/var/log` 存日志，`/var/lib` 常存应用状态，`/var/spool` 常存队列 |
| 临时和运行时文件 | `/tmp`、`/run` | 不要把唯一副本放在这里。`/run` 常随启动重新建立 |
| 引导相关文件 | `/boot` | 内核映像、initramfs、引导配置，见 [[12 最小 Linux 系统与启动流程\|启动流程]] |
| 设备与内核视图 | `/dev`、`/proc`、`/sys` | 设备节点、进程及内核信息、设备模型。许多条目由内核动态提供 |
| 挂载点 | `/mnt`、`/media` | 临时挂载和可移动介质。也可能使用 `/run/media` |

> [!example]- 原图 · 根目录和下级目录的树状关系
> ![[Pasted image 20230703220424.png|680]]

## 绝对路径、相对路径与软链接

- `/etc/hosts` 从根目录开始。`./hosts` 从当前目录开始。`..` 表示上一级。`~` 由 Shell 展开为家目录。
- `ln -s target shortcut` 创建符号链接。如果目标是相对路径，解释它的起点是**链接所在目录**。`pwd -L` 看逻辑路径，`pwd -P` 看解析符号链接后的物理路径。
- “一切皆文件”便于理解统一的读写接口。目录、设备节点和普通文件的行为各有区别，例如读 `/proc` 不等于访问磁盘文件。

## 小实验

```bash
pwd
ls -ld / /root /bin /usr/bin
readlink -f /bin
findmnt -T /home
```

`findmnt -T /home` 显示包含该路径的文件系统。若目标列是 `/`，说明在这个视图里 `/home` 没有独立挂载。继续看 [[07 磁盘分区与文件系统挂载#从设备到目录|分区与挂载]]。

依据 [Linux 目录层次说明](https://man7.org/linux/man-pages/man7/hier.7.html)。

---

[[01 虚拟机的三种网络模式|← 虚拟机的三种网络模式]] · [[00 Linux 索引|Linux 索引]] · [[03 用户、用户组与 sudo|用户、用户组与 sudo →]]
