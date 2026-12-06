# 07. SSH 断了，工作还在：第一次使用 tmux

你 SSH 进服务器，启动一个需要十分钟的任务。三分钟后 Mac 合盖、Wi-Fi 切换，SSH 断了。

直接运行在远程 Shell 里的交互式任务可能跟着连接一起结束。tmux 做的事情，是把“任务活多久”与“这次 SSH 连接活多久”拆开：

```text
SSH 连接：可以断开再重连
tmux 会话：继续留在服务器上
会话里的进程：继续由 tmux 管理
```

这就是终端多路复用器最值得先学的能力。分屏只是顺带得到的好处。

---

## 先在学习服务器装 tmux

SSH 登录 Ubuntu 学习服务器：

```bash
ssh linux-learning
```

确认当前位置确实是服务器：

```bash
hostname
whoami
cat /etc/os-release
```

然后安装：

```bash
sudo apt update
sudo apt install tmux
tmux -V
```

第一轮不下载别人的 `.tmux.conf`，也不安装插件。默认快捷键已经足够证明会话为什么有用。

## 给这次实验取个名字

```bash
tmux new -s playground
```

tmux 会创建一个名为 `playground` 的 Session，并立刻连接进去。

先认五个词，后面就不会像在背暗号。tmux 的内部关系是：

```text
Session：一次工作现场
└── Window：现场中的一个工作区
    └── Pane：真正运行 Shell 或程序的格子
```

- **Session**：整个可长期保留的工作现场，里面可以有多个 Window。
- **Window**：Session 里的一个工作区，很像标签页；一个 Window 又可以切成多个 Pane。
- **Pane**：屏幕上真正运行一个 Shell 或前台程序的格子。
- **Detach**：人暂时离开这个现场，但不结束 Session 和里面的程序。
- **Attach**：以后重新连回同一个现场。

这些不是 Linux 内核概念，而是 tmux、Zellij、Herdr 等工作区工具会反复使用的词，所以只在真正开始用 tmux 时加入。常说的“建立心智模型”，在这里也不是什么额外理论，只是脑中能画出“谁包含谁、离开和结束有什么区别”的这张地图。

现在只有一个 Window、一个 Pane，里面运行着新的 Shell。

## 启动一只不停走动的秒针

在 tmux 的 Pane 里先记下主机名和当前 Shell 的进程号（`$$`），再启动秒针：

```bash
echo "$(hostname) PID=$$"
watch -n 1 'date; echo; hostname; echo; whoami'
```

时间会每秒刷新。它不是什么有用的生产任务，只是一个很容易辨认“仍在运行”的实验对象。

现在按：

```text
Control-b
松开
d
```

这叫 Detach。你离开了 tmux 的显示界面，但没有结束 Session，也没有停止里面的 `watch`。

## 故意把 SSH 连接关掉

回到远程 Shell 后执行：

```bash
tmux ls
exit
```

现在 Mac 已经回到本地 Shell。重新连接：

```bash
ssh linux-learning
```

登录成功后，在服务器执行：

```bash
tmux ls
tmux attach -t playground
```

### 重连时，哪些进程还在？

如果秒针仍在更新，沿着下图从上往下看。留意两次登录之间，Mac 已经断开，服务器上的 `watch` 仍在运行。

```mermaid
sequenceDiagram
    participant M as Mac
    participant S as SSH 登录 Shell
    participant T as 远端 tmux
    participant W as Pane 内的 watch
    M->>S: 第一次 SSH 登录
    S->>T: 新建并进入 playground
    T->>W: 在 Pane 的 Shell 中启动秒针
    M->>T: Control-b，再按 d（Detach）
    T-->>S: 回到登录 Shell
    M->>S: exit，结束第一次连接
    Note over T,W: 会话保留，watch 继续刷新
    M->>S: 再次登录，得到新的 Shell
    S->>T: attach 到 playground
    T-->>M: 显示原来 Pane 中的秒针
```

`Detach` 后还有 SSH 连接，你回到的是 **tmux 外面的登录 Shell**。在这里执行 `exit` 才会断开 SSH。重新登录后，`attach` 接回原来的 Pane，不需要再启动一次 `watch`。

## 收好实验现场

在接回的 Pane 里按 `Control-C` 停止 `watch`，再执行：

```bash
echo "$(hostname) PID=$$"
```

主机名和进程号应与启动秒针前一致。这个 PID 属于 **Pane 里的 Shell**。外面的登录 Shell 换了，里面的 Shell 还在。

现在在 Pane 里输入 `exit`，结束的是这个 Shell。

最后一个 Pane 关闭后，这个 Session 也会结束。确认：

```bash
tmux ls
```

看到 `no server running` 或没有 Session 都是正常结果。

不要用 `tmux kill-server` 当普通退出命令。它会结束当前用户的所有 tmux Session。

## 只记四个动作就够了

| 动作 | 命令或按键 |
|---|---|
| 新建并进入命名 Session | `tmux new -s playground` |
| 暂时离开，任务继续 | `Control-b`，再按 `d` |
| 查看仍在运行的 Session | `tmux ls` |
| 回到指定 Session | `tmux attach -t playground` |

需要第二个工作区时，再加一条：`Control-b`，再按 `c` 创建 Window。

先别急着背分屏、复制模式和一整张快捷键表。能离开并回来，已经抓住了 tmux 的核心。

## SSH、tmux 和服务管理各管多久

```text
SSH
-> 管一次远程连接

tmux / Zellij / Herdr
-> 管一个可离开、可回来的交互式工作现场

Docker Compose / systemd
-> 管应该自动启动、崩溃重启、长期运行的线上服务
```

适合放进 tmux：

- 临时观察日志。
- 运行测试或构建。
- 使用 Vim / Neovim。
- 运行需要人工交互的 AI Coding Agent。
- 在学习环境中同时观察几个命令。

不应该只靠 tmux：

- 生产环境的 Express API。
- 正式 Next.js 服务。
- PostgreSQL 数据库。
- 必须在服务器重启后自动恢复的任务。

tmux 能熬过 SSH 断线，但熬不过服务器关机、tmux 进程退出或主机故障。它也不会替你做健康检查、重启策略和日志轮转。

## `nohup &`、tmux 与 Docker 不要混用答案

| 工具 | 更适合的场景 | 能否回来继续交互 |
|---|---|---|
| `nohup command &` | 简单、非交互的临时后台命令 | 不方便 |
| tmux / Zellij / Herdr | 人还会回来查看和输入的终端工作 | 可以 |
| Docker Compose / systemd | 需要被系统长期监督的服务 | 通过日志和管理命令操作 |

如果你想“回来看到原来的终端画面”，选 Session 管理器。如果你想“服务器重启后网站自动回来”，选服务管理。

## 什么时候试其他会话工具

断开 SSH 后，能接回原来的 tmux 会话，并解释为什么秒针还在走，就完成了本章的核心练习。

如果你平时在 Mac 上用 Codex 开发 MiniCMS，可以接着试试 Rex。你在 Rex 里打开运行后端服务的分屏，Codex 也能按你的要求读取同一个分屏里的日志。[附录 B 的 Rex 小节](./附录B-Superlogical与持久工作会话.md#rex-的会话管理与-agent-协作)介绍了这种用法，也演示了怎样接回云端的秒针。

想体验可视布局和快捷键提示时，可以试 Zellij。需要集中查看多个 Agent 的状态时，可以选学 Herdr。

## 选读：用 tmux 同时看 MiniCMS 日志和接口响应

先分清命令行界面（CLI）和文本用户界面（TUI）：

- CLI 通常接收参数，输出结果，然后结束，例如 `git status` 和 `curl URL`。
- TUI 在终端里持续显示和接收操作，例如 `top`、tmux、Zellij 和交互式 Coding Agent。
- 一条 CLI 命令可以启动一个 TUI，它们描述的是两种交互方式，不是互相排斥的工具类别。

GUI 适合浏览文件和审查改动。下面用 tmux 的分屏保留几条持续运行的命令，方便把请求结果和同一时间的日志放在一起看。

MiniCMS 按第 20A 章部署后，如果 API 偶尔失败，可以在服务器上开一个名为 `minicms-debug` 的 tmux 会话。目标是把三个 Pane 摆成下面这样。图里的名字表示用途，不需要给 Pane 改名。

```text
┌─────────────────┬─────────────────┐
│                 │ check           │
│ logs            │ watch + curl    │
│ API logs        ├─────────────────┤
│                 │ agent           │
│                 │ Shell           │
└─────────────────┴─────────────────┘
```

1. 在服务器的普通登录 Shell 里执行 `cd /opt/mini-cms/deploy`，再执行 `tmux new -s minicms-debug`。
2. 按 `Control-b`，松开再按 `%`，分成左右两格。
3. 确认光标在右格（需要时按 `Control-b`，松开再按 `→`），按 `Control-b`，松开再按 `"`。只有右格分成上下两格，左格仍占整列。
4. 按 `Control-b`，松开再按方向键切换 Pane。左边看日志，右上请求接口，右下用普通 Shell 排查，也可以按需运行 Agent。

在要运行 Compose 命令的 Pane 里先用 `pwd` 确认目录。若不在 `/opt/mini-cms/deploy`，先切过去，`docker-compose.yml` 和 `.env` 都在这里。

`logs` Pane 持续显示新日志：

```bash
docker compose logs -f --tail=100 api
```

`check` Pane 临时观察公开文章接口是否能响应并读取数据库：

```bash
watch -n 2 'curl -fsS http://127.0.0.1:3001/api/public/articles || echo FAIL'
```

这里的 `curl -f` 会把 HTTP 错误状态当作失败，`-sS` 隐藏普通进度但保留错误；只有 `curl` 返回非零退出码时，Shell 才执行 `||` 后面的 `echo FAIL`。正常响应包含 `data` 和 `pagination`，没有已发布文章时 `data` 是空数组。这是临时排错中的业务接口检查，排查结束后按 `Ctrl+C` 停止。

**盯屏幕和交给脚本判断，有一个区别。** 如果 `curl` 失败，`echo FAIL` 成功后，`||` 这组命令的退出码通常是 `0`。脚本或 Agent 可以直接读取单独运行 `curl` 的退出码。手动验证时，在终端紧接着用 `echo $?` 显示它：

```bash
curl -fsS http://127.0.0.1:3001/api/public/articles
echo $?
```

还要核对返回内容。退出码为 `0` 本身不能证明收到的是预期的文章列表。

`agent` Pane 留给 Coding Agent 或人工排查。例如先收窄最近十分钟的错误：

```bash
docker compose logs --since=10m api | grep -E 'ERROR|ECONNREFUSED'
```

如果日志出现数据库连接失败，左边保留原始证据，右上仍在重复检查接口，右下则检查 Compose 状态和 `DATABASE_URL`。请勿把含密码的连接串打印到共享终端。若在测试环境更新了 Compose 注入的变量，需要重建相应容器才能读取新值。若日志跟踪已经结束，重新运行左侧命令，再对照启动日志和右上角的业务响应。

这里真正节省的是恢复现场和搬运信息的时间：

- SSH 断开后，日志、检查和 Agent 仍留在同一个 Session。
- 命令输出可以通过管道直接筛选，不需要在几个界面之间复制粘贴。
- 日志、检查与修改同时可见，修复是否生效能立刻得到反馈。

排查完成后，在日志和检查 Pane 分别按 `Control-C`，再在三个 Shell 里逐个输入 `exit` 结束实验会话。

线上 API 本身仍然应该交给 Docker Compose 或 systemd 管理；tmux 只保留人和 Agent 的临时观察、测试与排错现场。

```text
人给出目标和边界
-> Agent 在明确的仓库与 Session 中工作
-> 测试和日志留下可检查的证据
-> 人随时观察、停止或接管
-> 确认结果后再进入部署
```

这仍然只是开发或排错工作台。不要让 Agent 在无人观察时持有不必要的生产权限，也不要因为 Session 能长期存在，就把密钥直接打印在 Pane 中。

tmux 解决的是“连接断了，交互现场还在”，并没有决定谁能从互联网连接这台机器。下一站进入[第 08 章](./08-云服务器网络安全组与防火墙.md)，把 SSH 端口、网站入口和数据库端口分别放到正确的门后面。

## 路边资料

- [tmux 官方入门](https://github.com/tmux/tmux/wiki/Getting-Started)
- [tmux 官方安装说明](https://github.com/tmux/tmux/wiki/Installing)
- [Zellij：Session Resurrection](https://zellij.dev/documentation/session-resurrection.html)
- [Zellij：Web Client](https://zellij.dev/documentation/web-client.html)
- [Herdr：核心概念](https://herdr.dev/docs/concepts/)
- [Herdr：Agents](https://herdr.dev/docs/agents/)
- [Rex 公开发布说明](https://www.superlogical.com/updates/rex-available-to-everyone)
- [OpenAI：创建可供 Codex 组合调用的 CLI](https://learn.chatgpt.com/use-cases/agent-friendly-clis)
