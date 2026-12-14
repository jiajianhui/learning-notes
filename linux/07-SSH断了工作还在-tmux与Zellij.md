# 07. SSH 断了，工作还在：第一次使用 tmux

你 SSH 进服务器，启动一个需要十分钟的任务。三分钟后 Mac 合盖、Wi-Fi 切换，SSH 断了。

直接运行在远程 Shell 里的交互式任务可能跟着连接一起结束。tmux 做的事情，是把“任务活多久”与“这次 SSH 连接活多久”拆开：

```text
SSH 连接：可以断开再重连
tmux 会话：继续留在服务器上
会话里的进程：继续由 tmux 管理
```

tmux 既能保留终端会话，也能实现终端分屏。这一章先学习如何保留和重新接入会话。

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

本章使用 tmux 的默认配置，无需额外安装插件或修改快捷键。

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

按[后端第 20A 章](../backend/backend-system-learning/20A-用宝塔和Docker-Compose部署MiniCMS.md)部署 MiniCMS 后，再做这个练习。还没部署的话，可以直接进入[第 08 章](./08-云服务器网络安全组与防火墙.md)。

假设公开文章接口偶尔请求失败。你想一边看 API 日志，一边定时请求接口，还能随时敲命令查容器状态。用 tmux 把一个窗口分成三格，就能同时做这三件事。

### 在服务器上分出三格

通过 SSH 登录服务器后，在 tmux 外的 Shell 里进入部署目录，再创建会话。

```bash
cd /opt/mini-cms/deploy
tmux new -s minicms-debug
```

1. 按 `Control-b`，松开后按 `%`，把窗口分成左右两格。
2. 光标在右格时，按 `Control-b`，松开后按 `"`（双引号），把右格分成上下两格。
3. 按 `Control-b`，松开后按 `←`，回到左侧。之后用同样的方式配合方向键切换分屏。

```text
┌──────────────────┬──────────────────┐
│                  │ 右上：请求接口   │
│   左侧：看日志   ├──────────────────┤
│                  │ 右下：执行命令   │
└──────────────────┴──────────────────┘
```

### 左侧看日志，右上看接口响应

在**左侧分屏**查看 API 服务最近 100 行日志。`-f` 会持续显示新日志，`--timestamps` 会给每条日志加上时间，方便对照请求。

```bash
docker compose logs -f --tail=100 --timestamps api
```

让左侧继续运行，切到**右上分屏**。用 `watch` 每两秒请求一次服务器本机的公开文章接口。

```bash
watch -n 2 'curl -fsS http://127.0.0.1:3001/api/public/articles || echo FAIL'
```

正常时，右上会显示包含 `data` 和 `pagination` 的 JSON。没有已发布的文章时，`data` 是空数组。如果连接失败，或接口返回 `404`、`500` 等错误，右上会显示 `FAIL`。

### 右下查容器状态

切到**右下分屏**，查看容器状态。这个分屏留给你随时执行命令或运行 Coding Agent，左侧和右上的任务会继续运行。

```bash
docker compose ps -a
```

在 `SERVICE` 列找到 `api` 和 `postgres`，再看对应的 `STATUS` 列。`Up` 表示容器正在运行，`Exited` 表示已经退出。`-a` 让你也能看到已退出的容器。

如果右上出现 `FAIL`，先看左侧同一时间的日志。比如日志提示数据库连接失败，就在右下再查一次 `docker compose ps -a`，看看 `postgres` 是否还在运行。

### 结束练习

在左侧和右上分屏分别按 `Control-C`，停止跟踪日志和定时请求。然后在三个分屏中依次输入 `exit`。最后一个分屏关闭后，tmux 会话结束，你会回到原来的 SSH 登录 Shell。

关闭 tmux 会话不会影响 MiniCMS 的正常运行，因为它的服务由 Docker Compose 启动和管理。

刚才我们在服务器上访问的是 `127.0.0.1:3001`。如果服务器自己能访问接口，Mac 却无法通过域名访问，该从哪里查起？[第 08 章](./08-云服务器网络安全组与防火墙.md)会带你沿着公网请求的路径逐步排查。

## 路边资料

- [tmux 官方入门](https://github.com/tmux/tmux/wiki/Getting-Started)
- [tmux 官方安装说明](https://github.com/tmux/tmux/wiki/Installing)
- [Zellij：Session Resurrection](https://zellij.dev/documentation/session-resurrection.html)
- [Zellij：Web Client](https://zellij.dev/documentation/web-client.html)
- [Herdr：核心概念](https://herdr.dev/docs/concepts/)
- [Herdr：Agents](https://herdr.dev/docs/agents/)
- [Rex 公开发布说明](https://www.superlogical.com/updates/rex-available-to-everyone)
- [OpenAI：创建可供 Codex 组合调用的 CLI](https://learn.chatgpt.com/use-cases/agent-friendly-clis)
