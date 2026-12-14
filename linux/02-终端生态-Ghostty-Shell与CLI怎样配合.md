# 02. 打开终端这只透明盒子：Ghostty、Shell 与 CLI 怎样配合

打开 Ghostty，输入：

```bash
git --version
```

屏幕上只有一行字，背后却有好几个角色同时工作。

最容易记的版本是：

```text
Ghostty / Terminal.app / iTerm2
-> 提供终端窗口

zsh / bash / fish
-> 读取并解释命令

ssh / git / npm / docker
-> 完成具体任务

macOS / Linux
-> 管理进程、文件、内存、设备和网络
```

这是一张使用地图，不是一摞从上到下安装的软件。操作系统始终在最底下支撑所有进程；终端会话管理器也是按需加入，不是每条命令必须经过的固定层。

---

## Ghostty 负责“看见”和“输入”

Ghostty、iTerm2 和 Terminal.app 都是终端模拟器。

它们主要负责：

- 创建窗口、标签页和分屏。
- 接收键盘与鼠标输入。
- 显示字符、颜色、光标和全屏终端界面。
- 理解程序发来的终端控制序列。

它们不负责理解：

```bash
cd ~/projects
npm run dev
git status
```

真正解释这些输入的是 Shell。

Ghostty 的优势是启动快、使用原生界面、终端能力现代，而且官方强调开箱即用。第一轮先用默认配置。换字体、主题和几十个快捷键不会让 Shell 或 Linux 基础变得更扎实。

## Shell：读取并执行命令的程序

**Shell 是命令解释器。** 你在它的命令行界面（CLI）里输入命令，它负责解释并执行。

打开 Ghostty 时，Ghostty 提供窗口，并启动你的 Shell。在 Mac 上，默认启动的通常是 `zsh`。命令运行完，你看到提示符再次出现，就是 `zsh` 在等下一条命令。

`zsh`、Bash 和 PowerShell 都是具体的 Shell 程序。

| 系统 | 默认或自带的 Shell |
|---|---|
| macOS | 默认使用 `zsh` |
| Linux（以 Ubuntu 为例） | 通常默认使用 Bash |
| Windows | 自带 Windows PowerShell 和命令提示符 `cmd.exe` |

[Apple 的默认 Shell 说明](https://support.apple.com/guide/terminal/change-the-default-shell-trml113/mac) · [Windows Terminal 常见问题](https://learn.microsoft.com/windows/terminal/faq)

苹果可以随 macOS 更新自带的 `zsh`。你也可以另装 `fish`，让终端改为启动它，同时保留系统自带的 `zsh`。

想临时试试 Bash，可以在 `zsh` 里输入 `bash`。接下来输入的命令由 Bash 读取。在 Bash 里输入 `exit`，就回到了原来的 `zsh`。

`cd` 是 Shell 自带的命令，用来切换当前目录。Shell 还能展开变量和通配符，用 `|`、`&&` 组合命令，用 `>` 把输出写进文件。

```bash
printf "node\npostgres\nnode\n" | sort | uniq -c
```

这行命令里，`|` 左边的程序产生一份结果，右边的程序接着处理这份结果。按顺序看：

1. `printf` 生成三行文字，第一行是 `node`，第二行是 `postgres`，第三行又是 `node`。
2. `sort` 接到这三行，把它们排成 `node`、`node`、`postgres`。现在两个 `node` 挨在一起了。
3. `uniq -c` 接到排好的三行，数出每组相邻的相同行有几行。所以最后显示 `node` 有两行，`postgres` 有一行。

```text
   2 node
   1 postgres
```

这些命令也可以写进文件，让 Shell 按顺序执行。这种文件叫 Shell 脚本。

## CLI：用命令操作程序

CLI（Command-Line Interface）是命令行界面。用 Git 查版本号时，你可以输入这条命令。

```bash
git --version
```

Shell 启动 Git，把 `--version` 交给它。这个选项是 Git 提供的，意思是“显示版本号”。Git 输出版本号后退出。这就是通过 CLI 使用 Git。

下面是几个常见的命令行程序。

```text
git     -> 管理代码版本
ssh     -> 连接远程机器
npm     -> 管理 Node.js 项目的依赖
docker  -> 管理镜像和容器
codex   -> 在终端里使用 Coding Agent
```

### TUI：在终端里持续操作

TUI（Text User Interface，文本用户界面）是显示在终端里、可以用键盘操作的文本界面。

在 Mac 上运行自带的 `top`，你会看到实时刷新的进程列表。按 `q` 退出，就回到了 Shell。如果装了 Codex CLI，直接运行 `codex` 也会进入 TUI。

## CLI 和 Shell 的关系

你在提示符后敲命令，是在用 Shell 的 CLI。“命令解释器”说的是 Shell 收到这行输入后要做的事。看两条命令，区别在于读懂之后由谁执行。

| 你输入的命令 | Shell 怎么处理 |
|---|---|
| `cd ~/Desktop` | `cd` 是内建命令，Shell 自己把当前目录切换到桌面。 |
| `node app.js` | Shell 按 `PATH` 查找 `node`，启动它，并把 `app.js` 作为参数交给它。读取文件、执行 JavaScript 的是 Node.js。 |

想看看自己的 Shell 会怎样处理这些命令名，可以运行：

```bash
type cd
type git
type node
```

`cd` 通常显示为 Shell 内建命令，由 Shell 自己执行，因为它要改的正是 Shell 的当前目录。`git` 和 `node` 通常显示一个文件路径，说明它们是外部程序。如果没装 Node.js，会提示找不到 `node`。

**Shell 本身是一个具有命令行交互能力的命令解释器，它既能执行自身的内置命令，也能查找、启动和组织其他独立程序。**

## 为什么 Linux 总和终端一起出现

技术上，它们完全不是一回事：

- Linux 是操作系统内核和围绕它形成的系统生态。
- 终端模拟器是运行在操作系统上的应用。
- Shell 和命令行工具都由操作系统运行。
- Linux 桌面完全可以运行 GNOME、KDE、Hyprland 等图形界面。
- Ghostty、zsh、tmux 和大量 CLI 同样可以运行在 macOS。

但到了开发和服务器工作流，它们又贴得很紧：

```text
服务器通常不安装桌面
-> 人通过 SSH 远程进入
-> Shell 成为主要交互入口
-> 配置、日志和自动化大多能用文本处理
-> 小型 CLI 可以通过管道组合
-> 同一套动作容易复现到另一台服务器
```

Unix 传统很重视“小工具通过文本流组合”。例如：

```bash
ps aux | grep '[n]ode'
```

`ps` 产生进程列表，Shell 建立管道，`grep` 只筛选含有 `node` 的行。每个程序只完成一小段工作，组合关系则留在命令中。

所以可以说“终端是 Linux 服务器最常用的语言”，但不要进一步误解成：Linux 就是终端，或者会用终端就已经学完 Linux。

Linux 仍然有两张脸：

```text
Linux
├── GUI 工作流
│   ├── GNOME / KDE
│   └── Hyprland / Omarchy
│
└── Terminal-first 工作流
    ├── Shell 与 CLI
    ├── SSH
    ├── tmux / Zellij
    ├── Git / Docker
    └── Vim / Neovim / AI Coding Agent
```

当前路线先学第二张脸，因为它与云服务器和你的 Web 技术栈直接相连；GUI 那张脸留在附录 A 的 DHH 支线体验。

## 现在亲手看看自己站在哪一层

在 Mac 终端运行：

```bash
printf "当前 Shell 进程："
ps -p $$ -o comm=

printf "登录默认 Shell："
echo "$SHELL"

printf "当前终端设备："
tty

printf "终端能力标识："
echo "$TERM"

printf "操作系统内核："
uname -s
```

这里有两个容易混淆的点：

- `$SHELL` 通常记录当前用户的登录默认 Shell，不保证等于此刻正在运行的 Shell。
- `$TERM` 描述终端能力，不是可靠的 App 名称。Ghostty 常使用 `xterm-ghostty`，让远程程序知道它支持哪些显示能力。

如果 SSH 到旧服务器后出现 `unknown terminal type` 或全屏程序显示异常，才去检查远端 `terminfo`。第一轮不用提前修改配置。

## SSH 登录后，命令在哪里执行？

在 Mac 终端里运行 `hostname`，你会看到 Mac 的主机名。通过 SSH 登录云服务器后，在同一个窗口再运行一次 `hostname`，你会看到服务器的主机名，因为这次命令在服务器上执行。

输入 `exit` 退出 SSH，就回到了 Mac 的命令行。登录步骤见[第 04 章](./04-SSH-从Mac安全连接Linux.md)。

## 关掉 Ghostty 窗口后，服务器上的任务还在吗？

**直接用 SSH 看日志。** 在 Mac 的 Ghostty 窗口里通过 SSH 登录服务器，运行命令实时查看日志。关掉窗口后，这次 SSH 会话结束，查看日志的命令通常也会退出。

**SSH 登录后，在 tmux 里看日志。** 你在服务器上启动 tmux，再在里面运行同一条命令。服务器上有一个后台进程叫 **tmux server**，负责维持 tmux 会话。关掉 Mac 窗口后，SSH 连接断开，查看日志的命令仍在这个会话里运行。下次登录可以接回去继续看，操作见[第 07 章](./07-SSH断了工作还在-tmux与Zellij.md)。

## 选工具时只回答一个问题

| 我想做什么 | 可以用什么 |
|---|---|
| 在 Mac 上开终端窗口、切标签或分屏 | Terminal.app、Ghostty、iTerm2 或 Rex |
| 改变输入命令时的补全和语法 | 选择或配置 Shell，如 zsh、bash、fish |
| 断开连接后让远端任务继续，下次接回同一个会话 | tmux、Rex、Zellij 或 Herdr |
| 同时跑多个 Coding Agent，想看哪个还在工作、哪个在等我输入 | Herdr 或 Rex，都能显示受支持 Agent 的状态 |
| 在终端里编辑文件 | Vim 或 Neovim |
| 让线上服务随服务器启动、按配置重启 | systemd，或用 Docker Compose 配置容器的重启策略 |

- 用 **tmux** 时，重新 SSH 登录服务器，运行 `tmux attach` 接回会话。[第 07 章练习](./07-SSH断了工作还在-tmux与Zellij.md)
- 用 **Rex** 时，在 Mac 或 iPhone 的 Rex App 里选回服务器上的原会话。[第 08 章重连练习](./08-从tmux到Rex-远程会话与AI-Agent.md#在阿里云上试一次-rex-重连)

## 关掉窗口前，讲清这段故事

```text
我在 Ghostty 里输入 git status
-> ______ 读取这行命令
-> ______ 被找到并启动
-> ______ 管理这些进程和文件
-> 输出最终由 ______ 显示
```

答案依次是 Shell、Git CLI、操作系统、Ghostty。

下一站进入[第 03 章](./03-命令行基础-从macOS终端到Linux.md)，让这些角色通过文件、管道、PATH 和一个 Node.js 进程真正配合起来。

## 路边资料

- [Ghostty 官方文档](https://ghostty.org/docs)
- [Ghostty：Terminfo 与 SSH](https://ghostty.org/docs/help/terminfo)
- [GNU Bash：Shell 是什么](https://www.gnu.org/software/bash/manual/html_node/What-is-a-shell_003f.html)
- [POSIX：Pipeline](https://pubs.opengroup.org/onlinepubs/9699919799.2013edition/utilities/V3_chap02.html#tag_18_09_02)
