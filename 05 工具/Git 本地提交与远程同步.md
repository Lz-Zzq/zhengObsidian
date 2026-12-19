---
aliases:
  - "Git"
  - "Git 命令"
  - "GitHub"
  - "Gitee"
tags:
  - 工具/Git
---

# Git 本地提交与远程同步

**已有远程项目就克隆，本地新项目才初始化。** 每次同步前确认当前分支、要提交的差异以及远程地址。下文用 `main` 举例，已有仓库可能使用 `master` 或其他名称。

## 先看状态

```bash
git status -sb
git branch --show-current
git remote -v
git diff
git diff --cached
```

`git diff` 看工作区相对暂存区的差异，`git diff --cached` 看这一次准备提交的内容。未跟踪的新文件要从 `git status` 中看。

## 第一次使用

| 环节 | 操作 |
| --- | --- |
| 提交署名 | 用 `git config --global user.name "你的名字"` 与 `git config --global user.email "你的邮箱"`。只为当前仓库设置时去掉 `--global` |
| GitHub 或 Gitee | 确认远程仓库是否已经有提交，从项目页面复制克隆地址 |
| SSH 身份 | 已有密钥时先检查对应的公钥文件。平台只需要 `.pub` 文件中的公钥，例如 `id_ed25519.pub` 或 `id_rsa.pub` |
| HTTPS 方式 | 按平台要求使用凭据管理器或令牌，避免把凭据写进仓库 URL |

> [!warning] 保护私钥
> Windows 用户的密钥通常放在 `%USERPROFILE%\.ssh`。没有 `.pub` 后缀的 `id_rsa`、`id_ed25519` 是私钥，保留在本机，不能粘贴到平台注册公钥的输入框或提交到仓库。

### 路线一 · 远程已有内容

```bash
git clone git@github.com:USER/REPO.git
cd REPO
git remote -v
git status -sb
```

把 `USER/REPO` 换成真实路径。克隆通常已配置 `origin`，无需再次 `git remote add`。如果原文件就在本地，先在空目录克隆再比较内容。

### 路线二 · 本地已有文件，远程是空仓库

```bash
git init -b main
git add -- README.md
git diff --cached
git commit -m "创建项目说明"
git remote add origin git@github.com:USER/REPO.git
git push -u origin main
```

示例假设已有 `README.md`。`-u` 设置上游分支，后续可直接 `git push`。`git add .` 会把当前目录及其子目录中的多项变化一起暂存，先确认忽略规则和文件清单。

## 日常同步与常见提示

1. 在工作区干净时执行 `git fetch origin`，用 `git status -sb` 检查领先或落后。若只落后且已设上游，可用 `git pull --ff-only`。
2. 编辑后检查 `git diff`，按路径 `git add -- 文件名`，复查暂存差异，再 `git commit -m "说明这次修改"`。
3. 确认目标正确后再推送。远程拒绝非快进推送时，先比较双方历史，协商合并或变基策略。强制推送可能覆盖他人提交。

| 提示 | 先检查 |
| --- | --- |
| `remote origin already exists` | `git remote get-url origin`，核对已有地址 |
| `src refspec main does not match any` | 是否已有首次提交、当前分支是否真的叫 main |
| `nothing to commit` | 当前目录与分支、文件是否保存、是否被忽略 |
| `non-fast-forward` | `git fetch` 后看 `git log --oneline --graph --all -12` |

参考 [Git 远程仓库](https://git-scm.com/book/zh/v2/Git-%E5%9F%BA%E7%A1%80-%E8%BF%9C%E7%A8%8B%E4%BB%93%E5%BA%93%E7%9A%84%E4%BD%BF%E7%94%A8)、[GitHub 公钥设置](https://docs.github.com/zh/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) 和 [git push](https://git-scm.com/docs/git-push)。

> [!example]- 旧笔记的两张外部截图
> [设置姓名和邮箱](https://cdn.nlark.com/yuque/0/2023/png/26515759/1678593942429-ca42da72-d06c-4d0e-938e-99a081b7f31a.png) · [SSH 配置](https://cdn.nlark.com/yuque/0/2023/png/26515759/1678594012725-476ed326-3fcf-4e83-9f03-652e888cfb24.png)。外链可能失效，操作步骤已写在上面。

---

[[00 知识库导航|知识库导航]]
