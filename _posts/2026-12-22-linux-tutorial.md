---
title: Linux 命令行入门与实战
date: 2026-12-22 21:35:00 +0800
categories: [技术教程]
tags: [Linux, 命令行, Shell]
---

前面几篇讲了 Git、npm、uv、Homebrew 这些工具，它们大多在命令行里运行。这篇把底座补上——讲 Linux 命令行本身。

哪怕你主力用 macOS（它和 Linux 同属 Unix 系，命令高度相似），或者只在 CI、服务器、Docker 容器里接触 Linux，懂命令行都是绕不开的基本功。本站的 GitHub Actions 就跑在 Ubuntu 上，后面会拿它做实战案例。

## Linux 是什么

Linux 是一个操作系统内核，日常说的"Linux"通常指基于它的各种发行版：

| 发行版 | 特点 | 常见场景 |
| --- | --- | --- |
| Ubuntu / Debian | 易用、社区大、apt 包管理 | 服务器、桌面、CI |
| CentOS / RHEL / Rocky | 稳定、企业级、dnf/yum | 企业服务器 |
| Alpine | 极小（几 MB）、apk | 容器镜像 |
| Arch | 滚动更新、自定义强 | 桌面发烧友 |

和 macOS、Windows 的关系：

- macOS 底层是 Darwin（Unix 系），自带 bash/zsh，大部分 Linux 命令都能用
- Windows 的命令行传统上和 Unix 不同，但 WSL（Windows Subsystem for Linux）能在 Windows 里跑真正的 Linux
- 服务器、云主机、Docker 容器绝大多数是 Linux

## 文件系统与路径

Linux 的文件系统是一棵树，根是 `/`，没有 Windows 的 C 盘、D 盘概念。

常见目录：

| 目录 | 用途 |
| --- | --- |
| `/` | 根目录 |
| `/home` | 普通用户的主目录 |
| `/root` | 管理员的主目录 |
| `/etc` | 系统配置文件 |
| `/var` | 可变数据（日志、缓存） |
| `/usr` | 安装的软件和程序 |
| `/tmp` | 临时文件 |
| `/bin`、`/usr/bin` | 可执行命令 |

路径写法：

- **绝对路径**：从 `/` 开始，如 `/etc/hosts`
- **相对路径**：从当前目录开始，如 `docs/readme.md`
- `.` 当前目录，`..` 上一级目录，`~` 当前用户主目录

```bash
cd /etc              # 绝对路径
cd ../var/log        # 相对路径：上一级再进 var/log
cd ~                 # 回到主目录
pwd                  # 显示当前所在路径
```

## 核心命令

### 导航与查看

```bash
pwd                  # 显示当前目录
ls                   # 列出文件
ls -la               # 列出全部（含隐藏文件）和详细信息
cd <目录>            # 切换目录
tree                 # 树形显示目录结构（可能需要安装）
```

`ls -la` 的输出里，第一列是权限，后面是所有者、大小、修改时间：

```text
drwxr-xr-x  2 user group 4096 Dec 22 21:00 documents
-rw-r--r--  1 user group  128 Dec 22 21:00 notes.md
```

开头的 `d` 表示目录，`-` 表示普通文件。

### 文件操作

```bash
mkdir mydir              # 创建目录
mkdir -p a/b/c           # 递归创建多级目录
touch file.txt           # 创建空文件（或更新修改时间）
cp source.txt dest.txt   # 复制文件
cp -r dir1 dir2          # 递归复制目录
mv old.txt new.txt       # 重命名或移动
rm file.txt              # 删除文件
rm -r dir                # 递归删除目录
```

> `rm -rf /` 是经典的危险命令，会强行删除根目录下所有东西。手敲 `rm` 时一定确认路径，尤其是带 `-r` 和通配符时。

### 查看内容

```bash
cat file.txt             # 显示全部内容
less file.txt            # 分页查看（q 退出）
head -n 10 file.txt      # 前 10 行
tail -n 20 file.txt      # 后 20 行
tail -f app.log          # 实时追踪日志追加（看日志神器）
grep "error" app.log     # 搜包含 error 的行
grep -i "error" app.log  # 忽略大小写
grep -rn "TODO" .        # 递归搜索当前目录
```

### 查找、管道与重定向

```bash
find . -name "*.md"              # 查找所有 md 文件
find /var/log -type f -mtime -1  # 找 1 天内修改过的文件
```

管道 `|` 把一个命令的输出传给下一个命令：

```bash
cat app.log | grep "error" | head -n 20    # 找 error 并只看前 20 条
ps aux | grep java                         # 找 java 进程
```

重定向把输出存到文件：

```bash
echo "hello" > out.txt       # 覆盖写入
echo "world" >> out.txt      # 追加写入
command 2> error.log         # 把错误输出重定向
```

## 权限与用户

Linux 每个文件都有三类权限：所有者（user）、同组用户（group）、其他人（other），每类有读（r）、写（w）、执行（x）三种。

```bash
ls -l script.sh
# -rwxr-xr-x  1 user group  ...  script.sh
```

`rwxr-xr-x` 拆成三段：`rwx`（所有者）、`r-x`（同组）、`r-x`（其他人）。

用 `chmod` 改权限，两种写法：

```bash
chmod 755 script.sh      # 数字：7=rwx, 5=r-x, 5=r-x
chmod +x script.sh       # 符号：给所有角色加执行权限
chmod u+x script.sh      # 只给所有者加执行权限
```

常用数字：

| 数字 | 权限 |
| --- | --- |
| 7 | rwx（读写执行） |
| 6 | rw-（读写） |
| 5 | r-x（读执行） |
| 4 | r--（只读） |
| 0 | ---（无权限） |

其他权限命令：

```bash
chown user:group file     # 改所有者和所属组
sudo command              # 以管理员权限执行
whoami                    # 当前用户名
id                        # 用户和组信息
```

> 日常尽量少用 `sudo`，只在需要改系统级配置时用。

## 包管理

不同发行版用不同的包管理器：

| 发行版 | 包管理器 | 安装命令 |
| --- | --- | --- |
| Ubuntu / Debian | apt | `sudo apt install <包>` |
| RHEL / Rocky | dnf / yum | `sudo dnf install <包>` |
| Alpine | apk | `apk add <包>` |
| macOS | Homebrew | `brew install <包>` |

Ubuntu 上的常用操作：

```bash
sudo apt update              # 更新包索引
sudo apt install curl        # 安装
sudo apt remove curl         # 卸载
sudo apt upgrade             # 升级所有包
apt list --installed         # 列出已安装
```

和前面讲的 Homebrew 是同一个思路——用一条命令管理软件，不用手动下载编译。

## 进程与服务

```bash
ps aux                  # 查看所有进程
top                     # 实时进程监控（q 退出）
kill 1234               # 终止 PID 为 1234 的进程
kill -9 1234            # 强制终止
pgrep -f "python"       # 按名字查进程 PID
```

systemd 服务管理（现代 Linux 主流）：

```bash
systemctl status nginx         # 查看服务状态
systemctl start nginx          # 启动
systemctl stop nginx           # 停止
systemctl restart nginx        # 重启
systemctl enable nginx         # 开机自启
journalctl -u nginx -n 50      # 查看服务日志
```

## 实战：拆解本站的 Ubuntu Actions 环境

本站的 `.github/workflows/pages-deploy.yml` 里，每个 job 都指定：

{% raw %}
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Setup Ruby
        uses: ruby/setup-ruby@v1
        with:
          ruby-version: 3.4
          bundler-cache: true

      - name: Build site
        run: bundle exec jekyll b -d "_site${{ steps.pages.outputs.base_path }}"
        env:
          JEKYLL_ENV: "production"

      - name: Test site
        run: |
          bundle exec htmlproofer _site \
            --disable-external \
            --ignore-urls "/^http:\/\/127\.0\.0\.1/,/^http:\/\/0\.0\.0\.0/,/^http:\/\/localhost/"
```
{% endraw %}

把这段和 Linux 命令对照着看：

- `runs-on: ubuntu-latest`：GitHub 分配一台 Ubuntu 虚拟机，这就是一个干净的 Linux 环境
- `run:` 后面的内容，就是在这台 Ubuntu 上执行的 **shell 命令**，每一行等价于你手动在终端敲
- `env:` 设置环境变量，等价于 `export JEKYLL_ENV="production"` 后再跑命令
- `run: |` 的多行写法，是把多行脚本一次传给 shell 执行
- `bundle exec jekyll b`、`htmlproofer` 这些命令，和本地 macOS 上跑的完全一样——因为 Jekyll 是 Ruby 写的，跨平台

为什么 CI 选 Ubuntu 而不是 macOS：

1. **更快更便宜**：Ubuntu runner 启动快，GitHub 免费额度里 Linux 是 2 倍时长
2. **更贴近生产**：大多数静态站点最终部署在 Linux 服务器上
3. **依赖好装**：Ruby、Node、Python 在 Ubuntu 上都有成熟的安装方式

这个例子说明一件事：**你在 macOS 上熟悉的命令行，换到 Linux 基本直接能用**。差别主要在包管理（brew vs apt）和少量系统工具，核心命令是共通的。

> 想本地模拟这个环境，装 Docker 后跑一个 Ubuntu 容器，把 workflow 里的命令敲一遍，就能理解 CI 到底在做什么。

## SSH 与远程操作

连到远程 Linux 服务器：

```bash
ssh user@server-ip                  # 登录
ssh -i ~/.ssh/key.pem user@host     # 用指定密钥登录
scp file.txt user@host:/path/       # 传文件到服务器
scp user@host:/path/file.txt .      # 从服务器拉文件
rsync -avz ./dist/ user@host:/var/www/  # 增量同步目录（部署常用）
```

配置 SSH 密钥后免密登录，是管理服务器的基础。

## 常用命令速查

| 场景 | 命令 |
| --- | --- |
| 看当前目录 | `pwd` |
| 列文件 | `ls -la` |
| 切换目录 | `cd` |
| 建目录 | `mkdir -p` |
| 复制 / 移动 / 删除 | `cp` / `mv` / `rm` |
| 看文件内容 | `cat` / `less` / `head` / `tail` |
| 搜文本 | `grep -rn` |
| 找文件 | `find` |
| 管道 / 重定向 | `\|` / `>` / `>>` |
| 改权限 | `chmod` |
| 管理员执行 | `sudo` |
| 看进程 | `ps aux` / `top` |
| 看服务 | `systemctl status` |
| 看日志 | `journalctl` / `tail -f` |
| 远程登录 | `ssh` |
| 查帮助 | `man <命令>` / `<命令> --help` |

## 踩坑与最佳实践

**删除前确认路径**。尤其 `rm -r` 配合通配符或变量时，先 `echo` 一下展开结果再执行。

**路径有空格要加引号**。`cd "my folder"`，否则会被拆成两个参数。

**善用 `man` 和 `--help`**。忘了参数不用搜，`man ls` 或 `ls --help` 最权威。

**理解退出码**。命令执行成功返回 `0`，失败返回非 `0`。脚本里用 `&&` 连接命令，前一个成功才执行后一个：`npm test && npm run build`。

**管道要小心**。`cmd1 | cmd2` 默认只看 `cmd2` 的退出码，需要 `set -o pipefail` 才能让管道中任何一步失败都算失败（CI 脚本里很有用）。

**别直接用 root 干活**。日常用普通用户，需要权限时 `sudo`，减少误操作风险。

**日志用 `tail -f` 追**。排查服务问题时，实时看日志比反复打开文件高效。

## 小结

Linux 命令行的核心其实不多：**导航（cd/ls/pwd）、文件操作（cp/mv/rm）、查看与搜索（cat/grep/find）、权限（chmod/sudo）、进程（ps/kill/systemctl）**。掌握这些，日常开发和部署够用了。

本站的 GitHub Actions 跑在 Ubuntu 上，每次构建执行的都是 Linux 命令——理解命令行，也能看懂 CI 到底在做什么。前面讲的 Git、npm、uv、Homebrew 全都是在这个底座上运行的工具。

想深入的话，从这几个地方入手：

- [Linux 命令行基础](https://linuxcommand.org/)——经典入门
- [The Linux Documentation Project](https://tldp.org/)——文档宝库
- [ExplainShell](https://explainshell.com/)——粘贴命令，逐段解释参数
- 本站的 `.github/workflows/pages-deploy.yml`——一份真实的 Ubuntu 执行命令清单

> 最好的学习方式是开一个 Linux 虚拟机或容器，把上面的命令亲手敲一遍。从 `pwd`、`ls`、`cd` 开始，慢慢就熟了。
