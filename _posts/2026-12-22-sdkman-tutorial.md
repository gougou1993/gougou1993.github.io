---
title: SDKMAN! 入门与实战
date: 2026-12-22 21:13:00 +0800
categories: [技术教程]
tags: [SDKMAN, Java, 版本管理]
---

前面几篇讲了 nvm——它管 Node.js 的版本。这篇讲 SDKMAN!，它是 Java 生态里做同样事情的工具，而且管的不只是 Java，还有 Maven、Gradle、Kotlin 等一整套 JVM 工具。

如果你维护过多个 Java 项目，大概率遇到过：A 项目要 Java 8，B 项目要 Java 17，C 项目要 Java 21。全局只装一个 JDK 根本不够用。SDKMAN! 就是解决这个的。

## SDKMAN! 是什么

SDKMAN! 是一个管理多个软件开发工具版本的工具，主要面向 JVM 生态。

它能管什么：

- Java（JDK）：各种发行版和版本
- 构建工具：Maven、Gradle
- 语言：Kotlin、Scala、Groovy
- 框架：Spring Boot、Micronaut
- 其他：sbt、Leiningen 等

和 nvm 的类比：

| 工具 | 生态 | 管什么 |
| --- | --- | --- |
| nvm | Node.js | Node 版本 |
| SDKMAN! | JVM | Java、Maven、Gradle 等版本 |

两者思路一样——在一台机器上装多个版本，随时切换。

## 安装

### macOS / Linux / WSL

用官方安装脚本：

```bash
curl -s "https://get.sdkman.io" | bash
```

脚本会把 SDKMAN! 装到 `~/.sdkman`，并在 shell 配置里加初始化代码。装完重新打开终端，或：

```bash
source "$HOME/.sdkman/bin/sdkman-init.sh"
```

验证：

```bash
sdk version
```

### 配置 shell

SDKMAN! 需要在 shell 启动时加载。初始化代码通常被自动加到 shell 配置末尾，类似：

```bash
# THIS MUST BE AT THE END OF THE FILE FOR SDKMAN TO WORK!!!
export SDKMAN_DIR="$HOME/.sdkman"
[[ -s "$HOME/.sdkman/bin/sdkman-init.sh" ]] && source "$HOME/.sdkman/bin/sdkman-init.sh"
```

> 注意注释里强调"必须在文件末尾"——因为 SDKMAN! 会修改 PATH，放末尾才能覆盖其他工具的路径。

### Windows

SDKMAN! 原生不支持 Windows。用 WSL（Windows Subsystem for Linux）在 Linux 环境里装，或者用 scoop/choco 装单个工具。

## 快速上手

### 查看可用版本

```bash
sdk list java           # 列出所有可安装的 Java 版本
sdk list maven          # 列出 Maven 版本
```

`list` 输出很长，会显示每个版本的发行版、版本号、状态（已安装/当前使用）。

### 安装

```bash
sdk install java 17.0.12-tem      # 安装 Temurin JDK 17
sdk install java 21.0.12-tem      # 安装 Temurin JDK 21
sdk install maven 3.9.6           # 安装 Maven 3.9.6
```

版本后缀表示发行版：

- `tem`：Eclipse Temurin（原 AdoptOpenJDK，推荐）
- `zsulu`：Azul Zulu
- `amzn`：Amazon Corretto
- `graal`：GraalVM

不指定版本直接 `sdk install java`，会装默认的 LTS 版本。

### 切换版本

```bash
sdk use java 21.0.12-tem      # 当前 shell 临时切换
sdk default java 17.0.12-tem  # 设为默认（新 shell 生效）
```

`use` 只对当前终端会话有效，关掉就恢复默认；`default` 改的是全局默认。

### 查看当前版本

```bash
sdk current java
sdk current maven
```

### 卸载

```bash
sdk uninstall java 11.0.26-tem
```

## 实战场景

### 场景一：多项目不同 Java 版本

假设你有两个项目：

- 老项目：Java 8
- 新项目：Java 21

用 SDKMAN! 装好两个版本，然后每个项目用 `.sdkmanrc` 声明版本。在项目根目录创建：

```properties
# .sdkmanrc
java=8.0.422-tem
maven=3.6.3
```

进入项目目录后：

```bash
sdk env            # 按 .sdkmanrc 切换版本
```

想进目录自动切换，在 shell 配置里开启：

```bash
sdkman_auto_env=true
```

加到 `~/.sdkman/etc/config` 里，进目录就自动读 `.sdkmanrc` 切换。

### 场景二：临时试用新版

```bash
sdk install java 25.0.4-tem
sdk use java 25.0.4-tem
# 跑项目测试
```

新版有问题，切回稳定版：

```bash
sdk use java 21.0.12-tem
```

不用卸载，装着的版本随时能切回来。

### 场景三：配合 Maven 版本

不同项目可能要求不同 Maven 版本。同样用 `.sdkmanrc`：

```properties
java=17.0.12-tem
maven=3.9.6
```

`sdk env` 会同时切 Java 和 Maven，保证构建环境一致。

## 常用命令速查

| 命令 | 作用 |
| --- | --- |
| `sdk list <candidate>` | 列出可安装版本 |
| `sdk install <candidate> <版本>` | 安装 |
| `sdk use <candidate> <版本>` | 临时切换（当前 shell） |
| `sdk default <candidate> <版本>` | 设为默认 |
| `sdk current <candidate>` | 查看当前版本 |
| `sdk uninstall <candidate> <版本>` | 卸载 |
| `sdk env` | 按 `.sdkmanrc` 切换 |
| `sdk env init` | 生成 `.sdkmanrc` 模板 |
| `sdk upgrade` | 升级所有已安装的候选 |
| `sdk version` | 查看 SDKMAN! 版本 |

## 结合本机环境

本机装了 SDKMAN!，配置在 `~/.zshrc` 和 `~/.bash_profile` 里：

```bash
export SDKMAN_DIR="$HOME/.sdkman"
[[ -s "$HOME/.sdkman/bin/sdkman-init.sh" ]] && source "$HOME/.sdkman/bin/sdkman-init.sh"
```

管理的 Java 版本：

```text
8.0.422-tem
11.0.26-tem
11.0.32-tem
17.0.12-tem
21.0.12-tem
25.0.4-tem
```

Maven 版本：

```text
3.6.3
3.8.8
3.9.6
```

当前用的是 Java 8.0.422-tem 和 Maven 3.6.3（通过 `current` 符号链接指向）。

这些版本都是 Temurin 发行版——生产环境常用的选择，稳定、免费、社区支持好。

## 踩坑与最佳实践

**初始化必须在 shell 配置末尾**。SDKMAN! 会改 PATH，放末尾才能覆盖其他 Java 路径。否则 `sdk use` 切了版本，`java -version` 却没变。

**`use` 和 `default` 的区别**。`use` 只影响当前 shell，`default` 改全局默认。新开终端用 default，当前会话用 use。

**`.sdkmanrc` 要提交到仓库**。项目里声明 Java/Maven 版本，团队成员和 CI 能保持一致。配合 `sdkman_auto_env=true` 自动切换。

**发行版后缀要一致**。`17.0.12-tem` 和 `17.0.12-zsulu` 是不同发行版，`sdk use` 时要写全。只写版本号 `sdk use java 17` 可能匹配多个。

**离线场景**。SDKMAN! 默认会检查更新，离线时可能慢。在 `~/.sdkman/etc/config` 里设 `sdkman_offline_mode=true`。

**和 IDE 的配合**。IntelliJ 等 IDE 可能不认 SDKMAN! 的 `current` 符号链接。需要在 IDE 里手动配置 JDK 路径，指向 `~/.sdkman/candidates/java/<版本>`。

**别和手动安装的 JDK 混用**。系统里其他方式装的 JDK 会和 SDKMAN! 的冲突。用 `which java` 确认当前用的是哪个，必要时调整 PATH。

## 小结

SDKMAN! 的核心就一件事：**让多个 Java/Maven/Gradle 版本在一台机器上共存，随时切换**。

它的典型用法是：每个项目放一个 `.sdkmanrc`，进目录 `sdk env` 或自动切换。升级和回滚都是一条命令，再也不用手动改 JAVA_HOME。

本站自己不用 SDKMAN!（Jekyll 是 Ruby 项目），但如果你做 Java 开发，它是必备工具——和 Node 生态的 nvm 是一个思路。

想深入的话，从这几个地方入手：

- [SDKMAN! 官网](https://sdkman.io/)
- [SDKMAN! 使用文档](https://sdkman.io/usage)
- [Eclipse Temurin](https://adoptium.net/)——推荐的 JDK 发行版
- 本机 `~/.zshrc`——看 SDKMAN! 是怎么加载的

> 最好的学习方式是装两个 Java 版本，用 `sdk use` 来回切，看看 `java -version` 怎么变。再建个带 `.sdkmanrc` 的项目，试试自动切换。走一遍就理解了。
