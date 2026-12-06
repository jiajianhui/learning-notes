# 附录 B：持久终端会话比较与 Rex 远程重连实操

> 状态核对：2026 年 12 月 4 日。[Herdr 提供 Linux、macOS 与 Windows 的稳定渠道版本](https://herdr.dev/docs/install/)；[Rex 已于 12 月 3 日公开发布](https://www.superlogical.com/updates/rex-available-to-everyone)，Mac、iPhone 和 iPad 客户端可以连接 Linux 上的 Rex Server。
>
> 名称先对齐：Superlogical 是公司，Rex 是它的终端产品；Herdr 是独立的终端工作区管理器。

这篇附录围绕一个问题展开：**终端里的工作怎样持续保留，人怎样回来管理这些工作？** 先沿着同一个场景比较 tmux、Herdr 与 Rex，再补 Superlogical 的长期方向与团队背景。

## 同一个工作现场，三种侧重点

沿用[第 07 章的排错场景](./07-SSH断了工作还在-tmux与Zellij.md)：你一边看日志，一边检查接口，一边运行 Coding Agent。中途离开，之后还要回到同一个现场。

| 工具 | 一句话定位 | 放到这个场景里，重点看什么 |
|---|---|---|
| tmux | 通用的终端会话管理器 | 用 Session、Window、Pane 保留日志、检查和 Agent；Detach 后，再 Attach 回来 |
| Herdr | 面向多个 Coding Agent 的终端工作区 | 保留现场，再按项目组织终端，并汇总受支持 Agent 的状态，找到需要介入的那个 |
| Rex | 集成持久会话与远程连接的终端应用 | 从 Mac 打开 Linux 上的会话，断线后用 Mac 或 iPhone 接回同一任务 |

三者的能力有交集，表中列的是各自的介绍重点。它们各自实现会话管理，可以根据实际任务选择主要工作台。

共同的基础是：**后台服务保管终端进程，客户端可以离开再连接。** 工作持续运行依赖任务所在机器和后台服务继续运行；重启后重新创建布局、恢复 Agent 对话，是需要另外确认的能力。tmux 的基础机制与实操见[第 07 章](./07-SSH断了工作还在-tmux与Zellij.md)。

### 从 Mac 连接阿里云，两边各装什么？

| 工具 | 本地 Mac | 阿里云服务器 |
|---|---|---|
| tmux | 用系统自带的 SSH 登录即可，无需安装 tmux | 安装 tmux，客户端和服务端都在这里运行 |
| Rex | 安装 Rex App，用它连接云端 | 安装并运行 Rex Server |

**Rex 具备与 tmux 类似的持久会话和分屏能力，还把本地和远程会话整合在一个方便人和 Agent 共同操作的图形工作台里。** 比如，你在 Mac 上点开阿里云的 MiniCMS 后端分屏，本机的 Codex 也可以通过 Rex CLI 连接那台主机，读取同一分屏的日志。

## 如果你更关心布局，看看 Zellij

Zellij 与 tmux 解决相近问题，但更强调开箱可见的界面、布局、插件和现代交互。

当前值得知道的差异：

| 角度 | tmux | Zellij |
|---|---|---|
| 第一印象 | 朴素，很多能力藏在快捷键和命令里 | 状态栏会提示常用操作 |
| 服务器普及度 | 很高，资料和系统包丰富 | 较新，需要额外确认安装方式和版本 |
| 配置与布局 | `.tmux.conf` 和命令 | KDL 配置、Layout 和插件 |
| Session 恢复 | 运行中的 tmux server 保存现场 | 还可序列化已退出 Session 的布局和命令 |
| Web 访问 | 本身不提供 | 当前版本提供可选 Web Client |

Zellij 的 Session Resurrection 不等于让进程穿越服务器重启。它保存布局与命令，之后重新创建现场；默认会先等待你确认，再重新执行发现的命令。

Zellij 的 Web Client 也不是第一轮服务器练习的公网入口。它默认关闭，并涉及认证、HTTPS 和新的攻击面。现在继续通过 SSH 使用 tmux 即可。

## Herdr：管理多个 Agent 的终端工作区

Herdr 官方把自己称为 terminal workspace manager。它自己的后台 Server 保管真实终端进程，Client 在终端 App 中显示工作区，离开客户端后，Pane 与 Agent 仍由后台服务管理。

相比 tmux 的 Session → Window → Pane，Herdr 使用自己的项目工作区结构：

```text
Session：一套独立运行的 Herdr 后台服务
└── Workspace：一个仓库、任务或调查
    └── Tab：agents、logs、server、review 等布局
        └── Pane：一个真实终端
            └── Agent：Herdr 在 Pane 中识别出的进程
```

Pane 里仍然运行着 Shell 或程序；当 Codex、Claude Code 等受支持程序运行在里面时，Herdr 会把它识别成 Agent，并显示：

```text
working：正在工作
blocked：需要输入、批准或决定
done：已完成，但你还没看
idle：已经看过，或者正在等待
unknown：暂时无法可靠判断
```

状态会从 Pane 汇总到 Tab 与 Workspace。现场扩展到多个项目、多个 Agent 时，你可以从工作区找到需要输入或已经完成的 Agent，减少逐个查看终端的次数。识别方式与支持范围见[Herdr Agent 文档](https://herdr.dev/docs/agents/)。

它还提供：

- 鼠标点击 Pane、拖动边界、右键分屏，不必先背快捷键。
- CLI、本地 Socket API 与插件，让脚本或 Agent 读取终端、等待状态并执行动作。
- 通过普通 SSH 在远程机器运行，也可以让本地客户端复用 `~/.ssh/config` 中的主机别名。
- 对受支持 Agent 使用集成上报的会话引用，在 Herdr Server 重启后尝试恢复 Agent 自己的原生会话。

最后一项恢复的是 Agent 自己的会话，任意进程能否恢复需要分别判断。日常选择一个主要工作台也更容易观察：Herdr 官方说明，它不会检查启动在 Herdr Pane 里面的 tmux Session；外层可能只看见 `tmux`，看不见里面的 Agent 状态。

## Rex 怎样保留本地和远程会话

**为什么按 `⌘Q` 退出 Rex，再打开还能接着用？** Mac 上的 Rex 客户端基于 libghostty 显示终端，随 App 安装的 **Rex Server** 在后台管理会话、标签页、分屏布局和各分屏里的终端。以 MiniCMS 为例，左边开 Codex，右边跑前后端服务。退出客户端后，只要本机 Server 和这些进程仍在运行，重新打开 Rex 就能接回这三个分屏，继续和原来的 Codex 对话。

在 Rex 里，一台主机（Host）上的 Rex Server 可以管理多个会话（Session）。每个会话可以有多个标签页（Tab），每个标签页又可以分成多个分屏（Pane）。

Mac 客户端通过 SSH 打开云服务器上的会话时，Shell 和程序都在云服务器上运行。Rex 可免费自托管，无需注册账号。Linux 已提供服务端，原生 Linux 桌面客户端仍在规划中。

详细文档还说明了两种与 Agent 工作流有关的能力：

- **程序上报状态**：[Program Status Protocol](https://www.superlogical.com/rex/docs/build/program-status) 让程序主动告诉终端自己正在工作、等待用户、完成或失败，Rex 可以在会话选择器和标签页中显示状态提示。
- **Codex 读取分屏、调整布局。** 你可以对左边的 Codex 说：“看看 MiniCMS 后端分屏里哪个请求返回了 401。”即使后端在另一个标签页或会话里，Codex 也可以在有访问权限时找到目标，用 `rex capture` 读取终端画面和仍能向上翻看的输出。Codex 的完整聊天记录由 Codex 自己管理。

Rex CLI 提供操作命令，Rex 的 skill 指导 Codex 选用命令。例如你说“在我右边开一个终端”，Codex 可以调用 `rex split` 创建分屏。在提示里写 `$rex` 可以显式选用这份指南，直接调用 CLI 也能完成相同操作。[Rex 官方 Agent 指南](https://www.superlogical.com/rex/docs/automate/agent-skill)

因此，两者的比较也要看状态从哪里来：Herdr 可以识别受支持 Agent 的画面，或接收集成上报；Rex 的状态协议让程序主动上报。具体 Agent 是否已经接入、能否可靠提示需要人工介入的任务，要结合对应集成与实际体验确认。

### 在阿里云上试一次 Rex 重连

沿用第 04 章已经能登录的 Ubuntu 学习服务器。下面用 `aliyun` 表示 Mac 上的 SSH 别名，如果你保存的是 `linux-learning`，在 Mac 端换成自己的别名即可。

先看接手时换了什么。Mac 和 iPhone 各自通过 SSH 登录同一台 Ubuntu，使用同一个 Linux 账号。两条连接都能选回服务器上原来的 Rex 会话。

```mermaid
flowchart TD
    M["Mac 上的 Rex"] -->|SSH：先连接| R
    I["iPhone 上的 Rex（可选）"] -->|SSH：稍后接手| R
    R["Ubuntu 上的 Rex Server"] --> S["同一用户的同一个会话"]
    S --> P["原来的 Shell 和 watch"]
```

**Mac 合盖后，手机需要连接 Mac 吗？** 不需要。手机通过自己的 SSH 连接访问 Ubuntu。需要保证网络和账号允许登录，远端 Rex Server 和会话也仍在运行。接手时选回已有会话，任务始终在 Ubuntu 上运行。只用 Mac 退出再重连，也能完成下面的验证。

1. **在 Mac 安装 Rex App，再从原来的终端登录服务器。** 执行 `ssh aliyun`，用 `hostname` 和 `whoami` 记下远端机器名和登录用户。后面用同一用户接回会话。[Mac 客户端下载](https://www.superlogical.com/rex)

2. **在 Ubuntu 安装 Rex，并为当前用户启用个人服务。** 第一条命令使用官方稳定版安装源，第二条以当前登录用户执行，使 Ubuntu 在该用户退出登录后仍能保留个人服务。[Linux 安装说明](https://www.superlogical.com/rex/docs/linux/installation)

   ```bash
   curl -fsSL https://pkgs.superlogical.com/rex/install.sh | sh
   rex server install
   ```

   执行 `loginctl show-user "$(whoami)" -p Linger`，看到 `Linger=yes` 表示该用户退出后服务仍可运行。如果显示 `Linger=no`，在 Ubuntu 上执行 `sudo loginctl enable-linger "$(whoami)"`，再查一次。然后输入 `exit` 回到 Mac，执行 `ssh aliyun rex version`。看到远端 Rex 的版本号，就说明这个 SSH 别名能找到服务器上的程序。

3. **从 Mac 的 Rex App 打开远端会话。** 前面手动运行 `ssh aliyun` 是为了安装和检查服务。现在选择 **Add Remote Host…**，填入 `ssh://aliyun`，Rex 客户端会沿用 Mac 上这个别名的 SSH 配置和密钥，自己发起连接，访问 Ubuntu 上的 Rex Server。选中这台主机，新建会话，再运行下面两行。第一行显示远端机器名和当前 Shell 的进程号，第二行启动第 07 章的秒针。[Rex 远程连接说明](https://www.superlogical.com/rex/docs/linux/remote-access)

   ```bash
   echo "$(hostname) PID=$$"
   watch -n 1 'date; echo; hostname; echo; whoami'
   ```

4. **退出 Mac 上的 Rex App，稍后重新打开，选回同一主机下刚才的会话。** 此时应能看到秒针仍在刷新。也可以合上 Mac，用 iPhone 上的 Rex 接手。手机换用蜂窝网络时，出口 IP 可能不在安全组允许的范围内。先用获准的网络测试，不要为重连而公开 SSH 端口。手机需要能通过 SSH 登录同一台服务器、使用同一用户；在手机上填写实际主机地址和端口，并为手机的 SSH 密钥配置登录权限。Mac 上的 `aliyun` 别名只保存在 Mac 的 SSH 配置中。[iPhone 的 SSH 密钥设置](https://www.superlogical.com/rex/docs/reference/ios-settings)

5. **验证接回的是原来的 Shell。** 在接手的设备上按 `Ctrl+C` 停下秒针，再执行 `echo "$(hostname) PID=$$"`。机器名和进程号应与第 3 步一致。如果当时运行的是还在等待输入的 Coding Agent，这时也能在原来的终端继续回答它。

**2 核 2 GB 的学习服务器**通常足够做这个秒针实验。安装软件主要占磁盘；打开会话后，tmux 或 Rex Server、Shell 以及里面启动的每个程序才会占用运行资源。在同一台机器上跑数据库、构建 Next.js 或并行启动多个 Agent 时，剩余内存更值得关注。可以在打开会话前后各执行一次 `free -h`，比较 `available`，再用 `top` 看实际消耗 CPU 和内存的进程。

## 这和 Ghostty 是什么关系

Ghostty 提供终端窗口、输入与渲染，tmux、Zellij、Herdr 的客户端可以运行在它里面。Rex 则自己提供终端界面，可以作为另一种日常终端入口：

```text
Ghostty / Terminal.app
└── 里面可以运行 tmux / Zellij / Herdr 的终端客户端
    └── 连接各自的后台服务，保留终端进程

Rex macOS App
└── 自带终端界面，连接本机或其他机器上的 Rex 服务端

libghostty：可供终端应用使用的公开终端组件
```

从项目关系看，Ghostty 仍由非营利组织持有。Mitchell 在[创立说明](https://mitchellh.com/writing/superlogical)中表示，Superlogical 会使用公开的 MIT License `libghostty` 组件，并把通用改进贡献回上游；Ghostty 的使命、治理和开源路线继续保持独立。

## 按场景选择练习

学过[第 02 章的终端基础](./02-终端生态-Ghostty-Shell与CLI怎样配合.md)，并完成[第 07 章的 tmux 重连实验](./07-SSH断了工作还在-tmux与Zellij.md)后，可以按自己的场景选一个练习。

- **Rex · 用 Mac 和 Codex 开发 MiniCMS。** 先让 Codex [读取后端分屏里的日志](#rex-怎样保留本地和远程会话)，再做[阿里云重连练习](#在阿里云上试一次-rex-重连)，比较 Rex 和 tmux 怎样接回同一台服务器上的秒针。
- **Herdr · 集中查看多个 Agent 的状态。** 如果你经常逐个切换终端，看哪个 Agent 正等你输入，可以在 Mac 上试用 Herdr。

   ```bash
   brew install herdr
   herdr
   ```

   如果已经能用 `ssh aliyun` 登录，也可以用这个别名打开 Herdr 的远程工作区。

   ```bash
   herdr --remote aliyun
   ```

   Herdr 若需要在远端安装匹配版本，会提示你确认。

比较时记录这些实际结果：

```text
客户端离开或连接断开后，任务是否可靠保留？
跨设备回来时保留了哪些上下文？
哪些 Agent 状态可以自动识别，人怎样回来接管？
如果提供共享 Session，权限怎样控制？
日志、历史和敏感信息怎样保存？
它替代了哪些现有步骤，需要额外维护什么？
```

## Superlogical 为什么从终端开始

它的长期方向叫 “multiplexer for all work”：让交互式工作、自动任务和生产工作共享一个可组合、可观察、可由人和软件共同控制的底层系统。

Agent 让这种需求更容易被看见：

```text
人提出目标
-> Agent 在本地或远程环境持续执行
-> 测试、日志和子任务并行发生
-> 人中途离开，又从另一台设备回来
-> 人需要看见历史、验收结果、接管操作或停止任务
```

这些工作可能跨越本地机器、远程服务器、CI 和生产系统。Superlogical 想让工作本身拥有长期存在的 Session，让人和程序都能读取状态、保留历史并执行动作。

今天已经能用 Mac 或 iPhone 接回同一个远端终端。这是团队围绕持久 Session 做出的第一款产品。[Superlogical 发布说明](https://www.superlogical.com/updates/rex-available-to-everyone)

## 补充背景：Superlogical 的团队

Mitchell 创建了 Ghostty，联合创办 HashiCorp，并创建 Vagrant、Terraform、Vault 等开发者基础设施工具。Superlogical 的[创立团队](https://www.superlogical.com/)有 4 人：

| 成员 | 带来的经验 |
|---|---|
| Mitchell Hashimoto | Ghostty 作者；HashiCorp 联合创始人；Vagrant、Terraform、Vault 等工具的创建者 |
| Jack Pearkes | HashiCorp 第一位员工，后来担任工程与研发副总裁；参与早期产品并组建原始工程团队 |
| Alasdair Monk | 曾在 Poolside、Vercel、HashiCorp、Heroku 负责开发者产品体验与设计 |
| Hector Simpson | 曾为 Poolside 设计应用、服务与 Agent 体验，也在 Heroku、HashiCorp、Clearbit、Vercel 做过开发者产品 |

机构投资者是 Notable Capital 与 Amplify Partners；官网列出的个人支持者包括：

```text
Aaron Levie       Armon Dadgar       Dax Raad
Greg Foster       Guillermo Rauch    Jacob Thornton
Mario Zechner     Merrill Lutsky      Patrick Collison
Paul Copplestone  Stephen Haney       Steve Ruiz
Tobias Lütke      Tomas Reimers
```

这些背景解释了团队在开发者工具上的积累。工具是否适合自己，仍要放回实际任务中比较。

## 继续观察

- [tmux 官方入门](https://github.com/tmux/tmux/wiki/Getting-Started)
- [Herdr 官方文档](https://herdr.dev/docs/)
- [Herdr 核心概念](https://herdr.dev/docs/concepts/)
- [Herdr：Agent 状态与集成](https://herdr.dev/docs/agents/)
- [Herdr：持久会话与远程 SSH](https://herdr.dev/docs/persistence-remote/)
- [Superlogical 官方说明](https://www.superlogical.com/)
- [Rex 公开发布说明](https://www.superlogical.com/updates/rex-available-to-everyone)
- [Rex：当前安装范围](https://www.superlogical.com/rex/docs/installation)
- [Rex：程序状态上报协议](https://www.superlogical.com/rex/docs/build/program-status)
- [Rex：Agent 操作终端](https://www.superlogical.com/rex/docs/automate/agent-skill)
- [Mitchell Hashimoto 的创立公告](https://x.com/mitchellh/status/2093451043661316217)
- [Amplify Partners：为什么投资 Superlogical](https://www.amplifypartners.com/blog-posts/announcing-our-investment-in-superlogical)
- [Mitchell Hashimoto：Superlogical](https://mitchellh.com/writing/superlogical)
- [Ghostty 官方文档](https://ghostty.org/docs)
