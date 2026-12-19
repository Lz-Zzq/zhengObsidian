---
aliases:
  - "Unix第一章"
  - "UNIX 简史"
tags:
  - 系统/Linux
---

# Unix 与 Linux 的起源

Unix 是一段操作系统发展史，也是一套常见的工具使用方式。Linux 内核和许多配套工具延续了这种设计。理解“每个工具做一件事”最直接的方法是试一次管道。

## Unix 从哪里来

| 时间 | 事件 | 和今天的联系 |
| --- | --- | --- |
| 1969 年前后 | Ken Thompson 等人在贝尔实验室的 PDP-7 上开发早期 Unix，Dennis Ritchie 等人参与发展 | 分时、文件、进程和小工具成为重要抽象 |
| 1970 年代 | Unix 的大部分系统代码逐步改用 C 编写 | 更方便移植到不同处理器，可对照 [[01 从 C 源文件到可执行程序\|C 编译过程]] |
| 1991 年 | Linus Torvalds 开始发布 Linux 内核 | 发行版将内核和用户空间工具、安装及包管理组合起来 |
| 2001 年 | Mac OS X 正式发行，底层 Darwin 结合了 Mach、BSD 等技术 | 图形应用和 Unix 命令行工具可以共存 |

**Multics** 是早期的多用户分时系统项目。Unix 的名称与它有双关关系，常见叙述也提到早期的拼法 Unics。不要把 Multics 当成 Unix 的原名，或把命名故事直接当作系统只能有一个用户的证据。

## 学习 Unix 的四个理由

1. 可以组合已有工具，做出适合自己工作流的操作。
2. 文件、进程、权限和管道的知识可以迁移到不同环境。
3. 从编辑器、编译器、调试器到 [[Git 本地提交与远程同步|版本控制]]，开发工具之间容易配合。
4. 通过手册、脚本和开源社区积累可以复查、可以复用的解法。

例如统计文本中含 `error` 的行数，`grep` 负责筛选，`wc` 负责计数。没有匹配时输出为 0，文件读不到时还要留意错误信息。

```bash
grep -i 'error' app.log | wc -l
```

## 苹果转向 Unix 基础有什么取舍

内存保护有助于隔离应用故障，抢占式调度改善多任务响应，BSD 环境有利于复用网络工具和开发环境。代价包括旧应用、驱动的兼容或重写工作，以及用户和开发者的迁移成本。稳定性仍受配置、硬件和程序质量影响，日常仍需要更新和备份。

史料可查 [Ritchie 与 Thompson 的 Unix 论文](https://www.bell-labs.com/usr/dmr/www/cacm.pdf) 和 [Apple 的系统架构说明](https://developer.apple.com/library/archive/documentation/Darwin/Conceptual/KernelProgramming/Architecture/Architecture.html)。

---

[[00 Linux 索引|Linux 索引]]
