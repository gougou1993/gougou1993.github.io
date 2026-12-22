---
title: SSH 入门与实战：配置 GitHub 免密推送
date: 2026-12-22 22:00:00 +0800
categories: [技术教程]
tags: [SSH, GitHub, Git]
---

前面几篇讲了 Git、Linux 命令行和 GitHub Actions。这篇把 Git 和 Linux 串起来——讲 SSH，重点是**配置 GitHub 免密推送**。

如果你每次 `git push` 都要输密码，或者被 GitHub 的密码认证拒绝过（GitHub 从 2021 年起已不支持账号密码推送），SSH 是必配的一步。配好之后，push、pull 都不用再输任何凭据。

## SSH 是什么

SSH（Secure Shell）是一种加密的网络协议，用来安全地登录远程机器、传输文件。Git 用它来认证身份、和 GitHub 通信。

GitHub 支持两种远程连接方式：

| 方式 | 地址格式 | 认证 | 特点 |
| --- | --- | --- | --- |
| HTTPS | `https://github.com/user/repo.git` | 个人访问令牌（PAT） | 无需配密钥，但每次要凭证 |
| SSH | `git@github.com:user/repo.git` | SSH 密钥对 | 配一次，之后免密 |

SSH 的认证靠一对密钥：

- **私钥**：留在本地，绝不外传
- **公钥**：上传到 GitHub，用来验证你的身份

就像一把锁（公钥）挂在 GitHub 上，只有你手里的钥匙（私钥）能开。

## 第一步：生成密钥

推荐用 ed25519 算法，比老旧的 RSA 更短、更快、更安全：

```bash
ssh-keygen -t ed25519 -C "your_email@example.com" -f ~/.ssh/id_ed25519_github
```

参数说明：

- `-t ed25519`：密钥类型
- `-C`：注释，方便辨认，一般填邮箱
- `-f`：生成路径，这里专门给 GitHub 建一把密钥

执行后会问是否设置 passphrase（密钥口令）：

- 设了更安全，但每次用密钥要输入（可配合 ssh-agent 缓存）
- 不设则直接回车，最省事

> 如果同时用 GitHub 和 Gitee 等多个平台，**建议每个平台一把独立密钥**，方便管理和隔离。本机就是这么配的：`id_ed25519_github` 和 `id_ed25519_gitee`。

生成后 `~/.ssh/` 下会有两个文件：

```text
id_ed25519_github      # 私钥，权限 600，绝不外传
id_ed25519_github.pub  # 公钥，要上传到 GitHub
```

## 第二步：添加公钥到 GitHub

1. 复制公钥内容：

```bash
cat ~/.ssh/id_ed25519_github.pub
```

把输出的整行（以 `ssh-ed25519` 开头）复制下来。

2. 打开 GitHub → 右上角头像 → **Settings** → **SSH and GPG keys** → **New SSH key**
3. Title 填个能认出的名字（如 "MacBook"），Key 粘贴刚才的公钥
4. 点 **Add SSH key**

也可以用 GitHub CLI 一步添加：

```bash
gh ssh-key add ~/.ssh/id_ed25519_github.pub --title "my-laptop"
```

## 第三步：测试连接

```bash
ssh -T git@github.com
```

第一次连接会问是否信任主机指纹，输入 `yes` 回车。成功后会看到：

```text
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

> 最后那句"does not provide shell access"是**正常的**——GitHub 只允许 Git 操作，不提供交互式 shell。看到这句就说明认证成功了。

## 第四步：把仓库切到 SSH

本机已经配好了 GitHub SSH 认证，但本站仓库的 remote 还是 HTTPS：

```bash
$ git remote -v
origin  https://github.com/<username>/<repo>.git (fetch)
origin  https://github.com/<username>/<repo>.git (push)
```

切换方式一——直接改 URL：

```bash
git remote set-url origin git@github.com:<username>/<repo>.git
```

切换方式二——先删再加：

```bash
git remote remove origin
git remote add origin git@github.com:<username>/<repo>.git
```

验证：

```bash
git remote -v
git push origin main      # 这次不需要输密码了
```

新克隆的仓库直接用 SSH 地址即可：

```bash
git clone git@github.com:<username>/<repo>.git
```

## 进阶：用 SSH config 管理多平台

如果你有多个密钥（比如 GitHub 一个、Gitee 一个），每次都要指定用哪把密钥很麻烦。`~/.ssh/config` 能按主机自动选择。

本机的真实配置：

```sshconfig
Host github
  HostName github.com
  User git
  IdentityFile ~/.ssh/id_ed25519_github
  IdentitiesOnly yes

Host gitee
  HostName gitee.com
  User git
  IdentityFile ~/.ssh/id_ed25519_gitee
  IdentitiesOnly yes
```

几个字段的含义：

| 字段 | 作用 |
| --- | --- |
| `Host` | 别名，本地用这个名字 |
| `HostName` | 真实域名 |
| `User` | 登录用户名，GitHub/Gitee 都固定是 `git` |
| `IdentityFile` | 用哪把私钥 |
| `IdentitiesOnly` | 只用指定密钥，不尝试其他密钥 |

配好后，可以用别名代替完整地址：

```bash
ssh -T git@github        # 别名，等价于 git@github.com
git clone git@github:<username>/<repo>.git
```

`IdentitiesOnly yes` 很关键——当 ssh-agent 里加载了多把密钥时，它能避免 SSH 挨个试错导致"Too many authentication failures"。

配置文件权限要设对：

```bash
chmod 600 ~/.ssh/config
chmod 700 ~/.ssh
```

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `ssh-keygen -t ed25519 -C "邮箱"` | 生成密钥 |
| `cat ~/.ssh/xxx.pub` | 查看公钥 |
| `ssh -T git@github.com` | 测试 GitHub 认证 |
| `ssh-add ~/.ssh/id_ed25519_github` | 把私钥加入 ssh-agent |
| `ssh-add -l` | 查看已加载的密钥 |
| `git remote set-url origin <地址>` | 切换 remote 地址 |
| `ssh -vT git@github.com` | 详细模式调试连接 |
| `ssh-copy-id user@host` | 把公钥装到自己的服务器 |

## 踩坑与最佳实践

**看到 "does not provide shell access" 不是错误**。这是 GitHub 的正常提示，说明认证已经成功。

**Permission denied (publickey)**。按顺序排查：

1. `ssh -T git@github.com` 先测认证
2. 确认公钥已加到 GitHub 账户（注意别粘错私钥内容）
3. `ssh -vT git@github.com` 看用了哪把密钥
4. 多密钥时用 `IdentitiesOnly yes` 指定

**私钥绝不外传**。不要提交到仓库、不要发聊天、不要贴到日志里。`.pub` 结尾的公钥可以随意分享。

**给密钥设 passphrase + 用 ssh-agent**。安全性更高，且不用每次输：

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519_github
```

macOS 可以加 `ssh-add --apple-use-keychain`，把口令存进钥匙串。

**多平台用多密钥**。GitHub、Gitee、公司 GitLab 各一把，通过 `~/.ssh/config` 分流，互不干扰。

**HTTPS 和 SSH 可以按仓库选**。公开仓库只读 clone 用 HTTPS 也方便；自己要推送的仓库配 SSH 更省心。

## 小结

配置 GitHub SSH 免密推送就四步：

1. `ssh-keygen` 生成密钥对
2. 把公钥加到 GitHub Settings
3. `ssh -T git@github.com` 测试
4. `git remote set-url` 把仓库切到 SSH

多平台用户再加一个 `~/.ssh/config` 管理不同密钥。配好之后，push、pull 再也不用输密码，配合前面讲的 Git 和 GitHub Actions，整个自动化流程就顺了。

想深入的话，从这几个地方入手：

- [GitHub 官方文档：连接 SSH](https://docs.github.com/authentication/connecting-to-github-with-ssh)
- [SSH 配置手册](https://man.openbsd.org/ssh_config)
- 本机 `~/.ssh/config`——一份多平台分流的真实配置

> 最好的验证方式是配完后做一次 `git push`。不用输密码就成功，说明一切就绪。
