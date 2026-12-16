# 从 Mac 出发，去 Linux 里跑一个网站

这套笔记从你熟悉的 Mac 和 Web 项目出发。学完后，试着回答两个问题。一个网页打不开，你怎么判断请求停在哪一步？关掉 SSH 或重启服务器后，哪些程序和数据还在？

## 三种走法

| 这次想做什么 | 从哪里开始 | 怎样确认学会了 |
|---|---|---|
| 在 Mac 上入门 | [00](./00-序章-你的Mac不用让位.md)～03，用本机终端和 Docker Desktop，不需要云服务器 | 用自己的 `sitecheck` 检查网页，停掉服务后能解释输出和退出码的变化 |
| 学会管理服务器 | 接着读 [04](./04-SSH-从Mac安全连接Linux.md)～[09](./09-云服务器网络安全组与防火墙.md)，使用 Ubuntu 服务器 | 能区分 SSH 隧道中断和网页服务停止，能用 tmux 和 Rex 接回远程会话 |
| 理解并部署 MiniCMS | [10](./10-Docker与Linux-容器不是云服务器.md) 在 Mac 练端口映射，[11](./11-Nodejs-Nextjs-PostgreSQL怎样运行在线上.md) 读懂线上运行关系，再进后端 [20](../backend/backend-system-learning/20-从开发环境到线上运行.md) 和 [20A](../backend/backend-system-learning/20A-用宝塔和Docker-Compose部署MiniCMS.md) | 从正式域名登录、保存并重新打开文章，再验证数据库备份能恢复 |

**已经能用 `ssh aliyun` 登录？** 第 04 章直接检查已有配置。若这台服务器已有网站或宝塔，第 09 章只核对规则，不跟着新机练习启用防火墙。

## 正在部署 Mini CMS：遇到问题从这里查

已经读到后端 20A 时，可以按问题回看下面几章，理解后返回[20A 部署步骤](../backend/backend-system-learning/20A-用宝塔和Docker-Compose部署MiniCMS.md)继续操作。

完成 MiniCMS 后，若想从 JavaScript 程序出发理解启动、HTTP、事件循环和 Cookie，可读[Node.js 与网络基础回顾](../backend/node-network-foundations/README.md)。下表可直接跳到 Linux 相关的流程图和练习。

| 当前疑惑 | 阅读位置 |
|---|---|
| PostgreSQL 容器在 Mac 和 ECS 上分别共享谁的内核 | [01：运行环境对照图](./01-Linux大图景-云服务器发行版与Mac.md#再拆一层虚拟机和容器) |
| SSH 登录前后，同一个窗口里的命令在哪里执行 | [02：用 hostname 对照 Mac 和服务器](./02-终端生态-Ghostty-Shell与CLI怎样配合.md#ssh-登录后命令在哪里执行) |
| CLI 返回 `1`，怎样区分 HTTP 错误和连接失败 | [03：sitecheck 分支图](./03-命令行基础-从macOS终端到Linux.md#sitecheck-怎样决定输出和退出码) |
| `ssh aliyun` 怎样完成登录，密钥放哪里；服务器怎样访问 GitHub | [04：SSH 配置与认证](./04-SSH-从Mac安全连接Linux.md#一次-ssh-密钥登录怎样完成) |
| 遇到 `Permission denied`，怎样判断谁缺了什么权限 | [05：复现拒绝写入](./05-文件系统用户权限与软件安装.md#亲手复现一次-permission-denied) · [文件权限判断图](./05-文件系统用户权限与软件安装.md#再遇到-permission-denied) |
| OpenSSL 和 npm 包分别安装在哪里 | [05：系统依赖与项目依赖](./05-文件系统用户权限与软件安装.md#系统依赖与-npm-依赖分别装在哪里) |
| Mac 打不开网页，服务器上的服务还在吗 | [06：两条访问路径](./06-进程服务日志与端口.md#先认清两条访问路径) · [排错判断图](./06-进程服务日志与端口.md#网页打不开下一步查什么) |
| SSH 断开后，任务和网站会怎样 | [07：tmux 重连时序图](./07-SSH断了工作还在-tmux与Zellij.md#重连时哪些进程还在) · [会话与服务管理](./07-SSH断了工作还在-tmux与Zellij.md#sshtmux-和服务管理各管多久) |
| 在 Rex 里执行 `ssh aliyun` 和添加远程主机有什么区别 | [08：本地和远程会话](./08-从tmux到Rex-远程会话与AI-Agent.md#rex-怎样管理本地和远程会话) · [阿里云重连练习](./08-从tmux到Rex-远程会话与AI-Agent.md#在阿里云上试一次-rex-重连) |
| 已有网站要不要启用 UFW？HTTPS 请求怎么到达 API | [09：防火墙操作范围](./09-云服务器网络安全组与防火墙.md#ufw已有服务器和新服务器分别怎么做) · [HTTPS 请求时序图](./09-云服务器网络安全组与防火墙.md#一次-https-请求怎样到达-express) |
| 宿主机和 API 容器为什么使用不同的数据库地址 | [10：两条数据库连接路径](./10-Docker与Linux-容器不是云服务器.md#两个容器都说-localhost指的却不是对方) |
| 管理页面能打开，为什么文章列表还可能加载失败 | [11：请求分流图](./11-Nodejs-Nextjs-PostgreSQL怎样运行在线上.md#两个域名怎样把请求送到不同容器) · [数据库与 API 启动图](./11-Nodejs-Nextjs-PostgreSQL怎样运行在线上.md#数据库就绪迁移和-api-启动的顺序) |

## 00～11 是一条连续主线

第一次学可以按顺序读。每次只改一个条件，比如停掉一个进程，先猜结果，再用命令验证。第 11 章负责串起运行原理，正式上线在后端 20A 完成。

### 第一幕：先在 Mac 上认识系统和终端

**00 · 先别换电脑**

[序章：你的 Mac 不用让位，Linux 先来当服务器](./00-序章-你的Mac不用让位.md)

先分清服务器 Linux、Linux 容器和 Linux 桌面。五分钟比较 macOS 与 Ubuntu，确认自己其实已经站在 Linux 门口。

**01 · 拆开“云服务器”这只盒子**

[Linux、Ubuntu、ECS、Docker 到底谁是谁](./01-Linux大图景-云服务器发行版与Mac.md)

把几个总在同一句话里出现的名词放回正确层级。买到 ECS 以后，你会知道自己究竟买了什么。

**02 · 打开终端这只透明盒子**

[Ghostty、Shell、CLI 与操作系统怎样配合](./02-终端生态-Ghostty-Shell与CLI怎样配合.md)

不把 Ghostty、zsh、tmux 和 Linux 画成一摞固定软件。亲手查看当前 Shell、TTY 和 `TERM`，先认清每天使用的终端环境。

**03 · 命令行游乐场**

[让文件、管道、PATH 和 Node.js 动起来](./03-命令行基础-从macOS终端到Linux.md)

在安全目录里造文件、接管道，再用 Node.js 临时开一家 8000 号小店。接着完成一个最小 `sitecheck` CLI，用参数、标准输出、标准错误和退出码检查网页是否可达。

### 第二幕：从 Mac 穿过互联网

**04 · 给服务器配一把只认你的钥匙**

[创建短期 ECS，再用 SSH 与 `~/.ssh/config` 登录](./04-SSH-从Mac安全连接Linux.md)

还没有服务器时，在 Mac 生成密钥并创建短期 Ubuntu ECS；已经能 `ssh aliyun` 时，从现有配置理解客户端怎样选密钥、服务器怎样验证签名，并分清登录服务器与服务器访问 GitHub 两次连接。

### 第三幕：进入没有桌面的 Linux

**05 · Linux 旅馆的门禁系统**

[文件住哪里，谁有钥匙，软件从哪来](./05-文件系统用户权限与软件安装.md)

认识常用目录和用户。用普通账号把临时文件设为只读，复现一次写入失败，再只给所有者补上写权限。

**06 · 网页失踪案**

[沿着进程、日志和端口找到它](./06-进程服务日志与端口.md)

分别关掉 SSH 隧道和网页服务，对比 Mac 与服务器的请求结果，再用进程、监听地址和日志定位原因。

**07 · SSH 断了，工作还在**

[第一次使用 tmux，断开 SSH 再接回原来的会话](./07-SSH断了工作还在-tmux与Zellij.md)

在 tmux 启动秒针，断开 SSH 后再接回同一个会话。部署 MiniCMS 后，可以选做分屏练习，同时观察日志和接口响应。

**08 · 从 tmux 到 Rex**

[管理远程会话与 AI Agent](./08-从tmux到Rex-远程会话与AI-Agent.md)

用 Rex 重做第 07 章的秒针实验。退出 Mac 客户端后，接回阿里云上的同一个 Shell，再试着让 Codex 读取另一个分屏里的 MiniCMS 日志。

**09 · 穿过三道门**

[公网 IP、安全组、防火墙与 HTTPS](./09-云服务器网络安全组与防火墙.md)

沿着一次 HTTPS 请求，区分网络放行、端口监听和反向代理。已有网站的服务器只核对规则，新建的 Ubuntu 服务器可以选练 UFW。

### 第四幕：从容器到网站部署

**10 · 打开 Docker 套娃**

[容器不是一台迷你云服务器](./10-Docker与Linux-容器不是云服务器.md)

拆开 Mac、Linux 虚拟机、容器、网络和卷。启动一个 Nginx 容器，追踪 `127.0.0.1:8080:80` 的请求到底去了哪里。

**11 · 把网站装上发射架**

[Next.js、Express、Prisma 与 PostgreSQL 在线上怎样碰头](./11-Nodejs-Nextjs-PostgreSQL怎样运行在线上.md)

区分页面请求与 API 请求，理解数据库就绪、迁移和应用启动的先后关系，再进入后端 20A 部署实操。

---

## 附录是真正可以跳过的内容

附录不会为后续主线提供必需知识。感兴趣时打开，不读也不影响 00～11。

**附录 A · DHH 的 Linux 桌面世界**

[Omakub、Omarchy，以及要不要离开 macOS](./附录A-DHH-Omarchy与Linux桌面选读.md)

去看 Omacom 的 1000 万美元要推动什么，再碰 Arch、Hyprland、键盘工作流和 dotfiles。它讨论的是个人桌面选择，不是管理服务器的前置课程。

---

## 默认装备

| 位置 | 第一轮选择 | 为什么这样选 |
|---|---|---|
| 主力电脑 | 继续使用 macOS | 性能充足，学服务器 Linux 不需要换系统 |
| Linux 发行版 | Ubuntu LTS | 新手资料多，云服务器和 Web 部署都顺手 |
| 本地试验场 | Mac 终端 + Docker 临时 Ubuntu 容器 | 随开随关，失败了重来即可 |
| 完整本地 Linux | UTM，可选 | 需要练 systemd 和完整启动流程时再加入 |
| 终端 App | Terminal 起步，想换手感时试 Ghostty | App 可以换，Shell、SSH 和命令仍然相通 |
| Shell | Mac 继续使用 zsh，Ubuntu 先使用 bash | 不为追新工具同时切换交互习惯 |
| 远程连接 | 系统 `ssh` + `~/.ssh/config` | 配置透明、可迁移，也不依赖某个 App |
| 远程会话 | 先学 tmux，再用 Rex | 用同一个秒针实验练习断线重连，再用 Rex 分屏与 Agent 协作 |
| 图形化传输 | Cyberduck，可选 | 用 GUI 辅助传文件，但不隐藏 SSH 基础 |
| 应用运行 | Docker Compose | 把 Node.js、PostgreSQL 和应用关系留在代码里 |
| 公网入口 | 当前复用宝塔 Nginx 和证书管理；新服务器可用 1Panel + OpenResty | 应用和数据库端口不用直接暴露公网 |

## 暂时封印的支线

第一轮先不碰这些：

- 编译 Linux 内核。
- 手工安装 Arch Linux。
- 一整套 Hyprland、Neovim 和 Shell 美化。
- tmux / Zellij 插件、主题和大篇幅快捷键配置。
- Kubernetes、多机集群和高可用数据库。
- 复杂 Bash 脚本、Ansible 和 Terraform。
- 原始 `iptables` 规则大全。

不是因为它们没意思，而是因为现在加入会把一条清楚的冒险路线炸成十几条支线。等真实需求出现，再回来解锁。

## 旅途中反复问自己的七句话

```text
我现在在哪台机器？
我以哪个用户操作？
目标文件或进程在哪里？
谁监听哪个地址和端口？
请求走到了哪一层？
我怎样证明刚才的改动真的生效？
如果交给 Agent，它被允许改什么，我又怎样验收？
```

能回答这七句，比背下一整张命令表更接近“会用 Linux”。

## 为什么还会讲桌面和 Agent

你对 DHH 的 Linux 桌面、Ghostty 和远程 Agent 的兴趣，都可以从这套基础里找到用处。比如让 Agent 在服务器上跑测试，你得知道它用哪个账号、能改哪些文件，以及断线后怎样回来验收。第 08 章介绍 Rex 与 Agent 协作，章末可以选读其他会话工具和团队背景。Linux 桌面留在附录 A。

## 路边资料

- [Ubuntu Server 文档](https://ubuntu.com/server/docs/)
- [OpenSSH 手册](https://man.openbsd.org/ssh)
- [Docker 文档](https://docs.docker.com/)
- [阿里云 ECS 文档](https://help.aliyun.com/zh/ecs/)
- [Herdr 官方文档](https://herdr.dev/docs/)
- [DHH：Introducing Omakub](https://world.hey.com/dhh/introducing-omakub-354db366)
- [DHH：Omarchy is out](https://world.hey.com/dhh/omarchy-is-out-4666dd31)
