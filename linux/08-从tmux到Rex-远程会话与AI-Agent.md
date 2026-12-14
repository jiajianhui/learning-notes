# 08. 从 tmux 到 Rex：管理远程会话与 AI Agent

在[第 07 章](./07-SSH断了工作还在-tmux与Zellij.md)，你用 `tmux attach` 接回了阿里云上还在走的秒针。这次我们换用 Rex，在 Mac 上退出 App，再打开它，看看能不能接回同一个 Shell。

## 已经会用 tmux，为什么还要试 Rex？

如果你用 Rex 跟练第 07 章，先在本地分屏里执行 `ssh aliyun`，再进入 tmux，就会遇到两套快捷键。在 tmux 里左右分屏，要按 `Control-b`，松开后再按 `%`。能不能直接用熟悉的 `⌘D`，还能在断线后接回原来的 Shell？

可以。先在阿里云上安装 Rex Server，再把这台服务器添加到 Rex，**在阿里云主机下新建会话**。

## Rex 怎样管理本地和远程会话

在 Rex 里，一台主机（Host）可以有多个会话（Session），每个会话可以有多个标签页（Tab），每个标签页又可以分成多个分屏（Pane）。

下面两种方式都通过 SSH 连接阿里云，也都能让你在 Ubuntu 上执行命令。区别在于**哪台机器上的 Rex Server 负责保留会话**。

### 方式一：在 Rex 的本地分屏里执行 `ssh aliyun`

Mac 上的 Rex App 自带 Rex Server。你在本地会话里打开一个分屏，运行 `ssh aliyun` 登录服务器，再启动第 07 章的秒针。

```text
Mac 上的 Rex Server
└── 本地会话
    ├── 分屏 A：ssh aliyun → 阿里云上的 Shell → watch 秒针
    └── 分屏 B：按 ⌘D 新开的 Mac 本地 Shell
```

分屏 A 已经登录了阿里云。按 `⌘D` 新开的分屏 B 仍然属于 Mac 本地会话，想在里面操作服务器，还要再登录一次。

如果分屏 A 的 SSH 连接断了，Mac 上的 Rex Server 能保留本地分屏，但远端 Shell 和秒针可能随之结束。第 07 章用的办法是在服务器上启动 tmux，由它保留远端会话。

### 方式二：在 Rex 里添加远程主机

在 Mac 的 Rex App 里添加 `ssh://aliyun`，选中阿里云主机，再新建会话。Rex 会通过 SSH 连接服务器上的 Rex Server，由它在 Ubuntu 上启动和管理各个分屏里的 Shell。

```text
Mac 上的 Rex App
    ↓ SSH
阿里云上的 Rex Server
└── 远程会话
    ├── 分屏 A：阿里云上的 Shell → watch 秒针
    └── 分屏 B：按 ⌘D 新开的阿里云 Shell
```

这时按 `⌘D`，新分屏已经在阿里云上，可以直接执行 Linux 命令。即使 Mac 断网，只要阿里云上的 Rex Server 和会话仍在运行，秒针就会继续走。重新连接后，选回原来的会话和分屏，就能看到它。

**怎么确认新分屏开在哪台机器上？** 按 `⌘D` 后，在新分屏里运行 `hostname`。第一种方式会显示 Mac 的主机名，第二种会显示阿里云服务器的主机名。

## 在阿里云上试一次 Rex 重连

这次先用方式一登录服务器，安装并检查 Rex Server。第 3 步再换到方式二，在远程会话里启动秒针。

沿用第 04 章的 Ubuntu 服务器和 Mac 上的 SSH 别名 `aliyun`。如果你的别名是 `linux-learning`，把下面的 `aliyun` 换成它。Mac 上已装好 [Rex App](https://www.superlogical.com/rex) 就可以开始。

### 1. 从 Mac 登录，确认服务器和账号

在 **Mac 本地终端**执行：

```bash
ssh aliyun
```

登录后，在 **Ubuntu** 上执行：

```bash
hostname
whoami
```

记下主机名和用户名。稍后在 Rex 里连接同一台服务器时，还要用这个账号。

### 2. 在 Ubuntu 上准备 Rex Server

在刚登录的 **Ubuntu 终端**安装 Rex，再用当前账号启用个人服务。装过 Rex 并启用了服务，可以直接检查下面的 `Linger` 设置。[Rex 官方 Linux 安装说明](https://www.superlogical.com/rex/docs/linux/installation)

```bash
curl -fsSL https://pkgs.superlogical.com/rex/install.sh | sh
rex server install
```

希望断开 SSH 后秒针还能继续走，Rex Server 就得在你退出登录后继续运行。在 Ubuntu 上检查当前账号的设置：

```bash
loginctl show-user "$(whoami)" -p Linger
```

看到 `Linger=yes`，说明 Ubuntu 允许这个账号的个人服务在退出登录后继续运行。如果是 `Linger=no`，执行 `sudo loginctl enable-linger "$(whoami)"`，再查一次。[Rex 远程连接说明](https://www.superlogical.com/rex/docs/linux/remote-access)

输入 `exit` 回到 **Mac**，再执行：

```bash
ssh aliyun rex version
```

看到版本号，说明通过这个别名登录时，能找到服务器上的 `rex` 命令。

### 3. 在 Mac 的 Rex 里添加阿里云主机

打开 **Rex App**，选择 **Add Remote Host…**，填入 `ssh://aliyun`。Rex 会沿用 Mac 上的 SSH 配置和密钥，连接阿里云上的 Rex Server。已经添加过这台主机，可以直接选中它。

在**阿里云主机下**新建会话。在新分屏里执行：

```bash
echo "$(hostname) PID=$$"
whoami
```

对照第 1 步的主机名和用户名。确认一致后，记下 `PID=` 后面的数字。它是当前 Shell 的进程号。接着启动第 07 章的秒针：

```bash
watch -n 1 'date; echo; hostname; echo; whoami'
```

### 4. 退出 Rex，再接回原来的 Shell

让秒针继续走，在 Mac 上按 `⌘Q` 退出 Rex。此时退出的是 Mac 客户端，阿里云上的 Rex Server 仍在运行。

重新打开 Rex，选回刚才的阿里云主机、会话和分屏。看到时间仍在刷新后，按 `Control-C` 停下秒针，再执行：

```bash
echo "$(hostname) PID=$$"
```

**主机名和 PID 都与第 3 步一致，就接回了原来的 Shell。** 如果主机名相同但 PID 变了，先看看自己是不是新开了一个分屏，或选到了另一个会话。

<details>
<summary>学习服务器的内存够用吗？</summary>

**2 核 2 GB 的学习服务器**通常足够做这个秒针实验。安装软件主要占磁盘；打开会话后，tmux 或 Rex Server、Shell 以及里面启动的每个程序才会占用运行资源。在同一台机器上跑数据库、构建 Next.js 或并行启动多个 Agent 时，剩余内存更值得关注。可以在打开会话前后各执行一次 `free -h`，比较 `available`，再用 `top` 看实际消耗 CPU 和内存的进程。

</details>

### 可选：用 iPhone 接手同一个会话

在 iPhone 的 Rex 里填写阿里云服务器的实际地址和 SSH 端口，为手机的 SSH 密钥配置同一 Linux 账号的登录权限。Mac 上的 `aliyun` 是本机别名。手机换用蜂窝网络后，出口 IP 可能变化，请使用安全组已放行的网络。[iPhone 的 SSH 密钥设置](https://www.superlogical.com/rex/docs/reference/ios-settings)

```mermaid
flowchart TD
    M["Mac 上的 Rex"] -->|SSH：先连接| R
    I["iPhone 上的 Rex（可选）"] -->|SSH：稍后接手| R
    R["Ubuntu 上的 Rex Server"] --> S["同一用户的同一个会话"]
    S --> P["第 3 步记下 PID 的 Shell"]
```

即使 Mac 已经合盖，iPhone 也能通过自己的 SSH 连接直接接入 Ubuntu。在 iPhone 上选回刚才的会话和分屏，执行 `echo "$(hostname) PID=$$"`。主机名和 PID 都与第 3 步一致，就接回了同一个 Shell。

## Rex 的会话管理与 Agent 协作

在第 07 章的 MiniCMS 选做练习中，左侧分屏一直显示 API 日志，右下分屏留给你执行命令。换到 Rex 里，你还可以让 Codex 直接读取另一个分屏的输出。

### 用 Codex 读取和操作其他分屏

这次回到 **Mac 本地会话**。在一个分屏里运行 MiniCMS 后端，另一个分屏里运行 Codex CLI。下面假设 Codex 已能调用 Rex CLI。如果还没设置过，可以在 Mac 上用 `rex skill setup` 为已安装的 Agent 配置 Rex 技能和钩子。[Rex 官方 Agent 指南](https://www.superlogical.com/rex/docs/automate/agent-skill)

在 MiniCMS 页面点一次登录，再对 Codex 说：

> 用 `$rex` 看一下 `mini-cms/server` 分屏最近的日志。刚才的登录请求返回了什么状态码？如果有报错，帮我找出对应的那几行。

Codex 可以按工作目录找到后端分屏，用 `rex capture` 读取输出。对照你在后端分屏里看到的时间、请求路径和状态码，就能判断它找到的是不是刚才那次请求。

你还可以对 Codex 说「在我右边再开一个终端」，让它用 `rex split` 创建分屏。读日志和开分屏都只需要一个 Agent。

支持状态上报的程序可以通知 Rex 自己正在工作、等待输入、已完成或失败。你可以从会话选择器和标签页看到相应提示。[程序状态协议](https://www.superlogical.com/rex/docs/build/program-status)

### 在 Rex 里用 CLI 组织多 Agent 开发

如果登录失败时页面没有提示，你可能需要同时查两件事：后端什么时候返回 `401`，前端收到后怎样处理。可以按下面三种方式分工。

| 谁负责协调 | 怎样安排分屏 | 怎样分工 |
|---|---|---|
| Codex 调用子 Agent | 一个分屏运行 Codex CLI | 让子 Agent 查后端，Codex 查前端并汇总。[Codex 子 Agent 说明](https://developers.openai.com/codex/subagents/) |
| 你分别交代任务 | 左边运行 Codex，右边运行 Claude Code | 你让左边查后端、右边查前端，再对照两边的结论。 |
| Codex 通过 Rex 给 Claude Code 派任务 | 同样开两个分屏 | 你让左边的 Codex 分析问题，把修复要求发到右边，最后由 Codex 验收。 |

第三种用法里，两个 Agent 各有自己的对话。Codex 用 `rex send` 把分析结论和验收条件输入右侧分屏，用 `rex send-key` 提交，再用 `rex capture` 读取回复。

通过分屏交接任务时，接收方要能在终端中接收输入、输出结果。发起方只要能调用 Rex CLI 并有权访问目标分屏，也可以在 Rex 外运行。tmux 的 `send-keys` 和 `capture-pane` 同样能发送输入、读取输出。[Rex 官方 Agent 指南](https://www.superlogical.com/rex/docs/automate/agent-skill) · [tmux 手册](https://man.openbsd.org/tmux)

#### 多 Agent 协作时，换模型就要换 CLI 吗？

在 Rex 里，左边开 Codex CLI，右边开 OpenCode CLI。今天想用 Kimi，明天想试 Qwen，只要 OpenCode 支持对应的模型服务，并且已经配好访问凭据，就可以直接在右边切换模型。[OpenCode 模型配置](https://opencode.ai/docs/models/)

**以 MiniCMS 登录为例。** 在右边选好 Kimi，然后在左边对 Codex 说：“输错密码时页面没有提示。请分析原因，把修复交给右边的 OpenCode，改完后帮我验收。”

1. **派发。** Codex 分析原因，把修复要求和验收条件通过 Rex 发到右侧分屏。OpenCode 收到任务后交给 Kimi。
2. **执行。** Kimi 请求查看登录表单，OpenCode 读取文件并返回代码。Kimi 提出修改，OpenCode 写入改动并按请求运行测试。如果测试失败，OpenCode 把报错发给 Kimi，Kimi 再据此调整修改方案。
3. **验收。** Codex 检查改动，验证输错密码时页面是否显示提示。

OpenCode 在这里承担 *agent harness* 的角色。**Harness 是一套程序。** Kimi 请求运行 `npm test`，OpenCode 就调用终端工具执行命令。假设登录测试失败，测试程序会输出报错，比如“预期显示‘密码错误’，实际提示为空”。

**不同的 harness 调用同一个模型时，给模型的反馈可能不同。** 编写 harness 的开发者决定它提供哪些工具、怎样处理执行结果，以及把哪些信息传给模型。对于同一次测试失败，一个 harness 可能只传回“测试失败”，另一个可能还会附上具体报错。Harness 按程序逻辑传回结果，Kimi 根据收到的信息分析原因，决定下一步该检查哪段代码。[OpenCode Agent 配置](https://opencode.ai/docs/agents/)

**如果两个项目要同时开工**，在两个项目目录里各启动一次 `opencode`，由 Codex 向对应的 Rex 分屏派发任务。同一台机器上安装一次 OpenCode CLI 即可。

## 接下来去哪里

能说清哪台机器在保留会话，并在重新打开 Rex 后接回原来的 Shell，就完成了本章的重连练习。

如果服务器本机能访问 MiniCMS 接口，Mac 却无法通过域名访问，该从哪里查起？[第 09 章](./09-云服务器网络安全组与防火墙.md)会带你沿着公网请求的路径，逐步检查安全组、防火墙和反向代理。

## 选读：Rex 与 Ghostty 是什么关系

Ghostty 提供终端窗口、输入与渲染，tmux、Zellij、Herdr 的客户端可以运行在它里面。Rex 则自己提供终端界面，可以作为另一种日常终端入口：

```text
Ghostty / Terminal.app
└── 里面可以运行 tmux / Zellij / Herdr 的终端客户端
    └── 连接各自的后台服务，保留终端进程

Rex macOS App
└── 自带终端界面，连接本机或其他机器上的 Rex 服务端

libghostty：可供终端应用使用的公开终端组件
```

从项目关系看，Ghostty 仍由非营利组织持有。Mitchell Hashimoto 在[创立说明](https://mitchellh.com/writing/superlogical)中表示，Superlogical 会使用公开的 MIT License `libghostty` 组件，并把通用改进贡献回上游；Ghostty 的使命、治理和开源路线继续保持独立。

## 其他工具选读：Zellij 与 Herdr

### Zellij：分屏布局与快捷键提示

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

Zellij 的 Web Client 也不是第一轮服务器练习的公网入口。它默认关闭，并涉及认证、HTTPS 和新的攻击面。

### Herdr：管理多个 Agent 的终端工作区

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

想在 Mac 上试用 Herdr，可以执行：

```bash
brew install herdr
herdr
```

如果已经能用 `ssh aliyun` 登录，也可以在 Mac 的 Shell 里用这个别名打开 Herdr 的远程工作区：

```bash
herdr --remote aliyun
```

Herdr 若需要在远端安装匹配版本，会提示你确认。

### 怎样选择日常用的工具

| 工具 | 主要用途 | 适合怎样的操作 |
|---|---|---|
| tmux | 通用的终端会话管理器 | 从普通 SSH 终端离开会话，再用 `tmux attach` 接回 |
| Zellij | 带快捷键提示的终端会话管理器 | 用分屏和布局组织命令，也可以保存布局供以后恢复 |
| Herdr | 面向多个 Coding Agent 的终端工作区 | 保留现场，再按项目组织终端，并汇总受支持 Agent 的状态，找到需要介入的那个 |
| Rex | 集成持久会话与远程连接的终端应用 | 从 Mac 打开 Linux 上的会话，断线后用 Mac 或 iPhone 接回同一任务 |

比较时可以沿用同一个秒针实验，看断线后能否接回原来的 Shell。再试一次第 07 章的分屏排查，看看切换分屏、查看日志、接手 Agent 任务时，哪种操作更顺手。

## 选读：Superlogical 的产品方向与团队

### 为什么从终端开始

Superlogical 把长期目标称为 “multiplexer for all work”。团队希望人和程序都能接入同一个工作会话，查看进度、执行操作和交接任务。

Agent 让这种需求更容易被看见：

```text
人提出目标
-> Agent 在本地或远程环境持续执行
-> 测试、日志和子任务并行发生
-> 人中途离开，又从另一台设备回来
-> 人需要看见历史、验收结果、接管操作或停止任务
```

这些工作可能跨越本地机器、远程服务器、CI 和生产系统。Superlogical 想让工作本身拥有长期存在的 Session，让人和程序都能读取状态、保留历史并执行动作。

Rex 是团队围绕持久会话做出的第一款产品，于 2026 年 12 月 3 日公开发布。前面用 Mac 或 iPhone 接回同一个远端 Shell，就是其中一个例子。[Superlogical 发布说明](https://www.superlogical.com/updates/rex-available-to-everyone)

### 创立团队

Superlogical 在[官网](https://www.superlogical.com/)介绍了四位创立成员。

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
