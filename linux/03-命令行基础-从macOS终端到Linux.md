# 03. 命令行游乐场：让文件、管道、PATH 和 Node.js 动起来

这一章在你自己的 Mac 终端里练。先建一个练习文件夹，在里面创建文件、统计文本，再用 Node.js 启动一个本地网页服务。最后，你会写一个检查网页的小工具 `sitecheck`：给它一个网址，它会显示服务器返回的状态码；如果连不上，就提示请求失败。

---

## 创建练习文件夹，再复制和改名

打开 Mac 终端，先给这些练习建一个文件夹，再进入它。

```bash
mkdir -p ~/linux-playground/notes
cd ~/linux-playground
```

`~` 代表你的个人目录。`mkdir -p` 会把路径里缺少的文件夹一起建好：外层叫 `linux-playground`，里面有一个 `notes`。第二行的 `cd` 把当前目录切换到外层。输入 `pwd` 看自己在哪里，输入 `ls` 看里面有什么。第一次做时，你应该能看到 `notes`。

现在在 `notes` 里建一个空文件，复制一份，再给**副本**改名：

```bash
touch notes/first-note.txt
cp notes/first-note.txt notes/first-note-copy.txt
mv notes/first-note-copy.txt notes/renamed-note.txt
ls notes
```

第一次做完，应该能看到 `first-note.txt` 和 `renamed-note.txt`。原文件还在，因为 `cp` 做的是复制。`mv` 改的是副本的名字。这里的 `notes/first-note.txt` 是**相对路径**，从当前目录开始找；刚才 `pwd` 打印的是**绝对路径**，从文件系统根目录 `/` 开始。

## 写四行文字，数一数谁出现了两次

继续留在 `~/linux-playground`。把四个词写进 `topics.txt`，再读出来：

```bash
printf "linux\nssh\nnode\nlinux\n" > topics.txt
cat topics.txt
```

`\n` 表示换行。`>` 让 Shell 把输出写入文件，文件已有内容时会覆盖。`cat` 显示文件里的四行文字。现在试着排序，再把排序的结果交给 `uniq -c` 计数：

```bash
sort topics.txt
sort topics.txt | uniq -c
```

| 文件里的顺序 | `sort` 的输出 | `uniq -c` 收到排序结果后的输出 |
|---|---|---|
| linux | linux | 2 linux |
| ssh | linux | 1 node |
| node | node | 1 ssh |
| linux | ssh | |

每列从上往下读。`uniq -c` 只统计相邻的重复行。`sort` 让两个 `linux` 挨在一起，管道 `|` 再把排好的四行交给它。此时再运行 `cat topics.txt`，文件里还是原来的顺序。

## 拆开一条命令，再查它的用法

```bash
wc -l topics.txt
```

读作「让 `wc` 数一数 `topics.txt` 有几行」。`wc` 是命令，`-l` 是选择“数行”的选项，`topics.txt` 是要读的文件。结果应是 `4 topics.txt`，数字前面可能有空格。

给这个文件加一行，再数一次：

```bash
printf "postgresql\n" >> topics.txt
wc -l topics.txt
```

这次应该是 5 行。`>>` 把新内容加在文件末尾，保留原来的四行。

忘了 `-l` 的含义时，运行 `man wc` 打开这台 Mac 上的手册，找到 `-l`，读完按 `q` 返回。像 Node.js 这样的程序也提供自己的帮助：装好后输入 `node --help` 就能看它接受哪些选项。

## 为什么只输入 `node` 就能启动 Node.js

先看看你的 Mac 找到的是哪个 `node`。

```bash
which node
```

假如结果是 `/opt/homebrew/bin/node`，说明 `node` 在 `/opt/homebrew/bin` 目录里。记下你实际看到的目录，再到下面的输出里找一找它。

```bash
echo "$PATH" | tr ':' '\n'
```

`PATH` 用冒号分隔目录，`tr` 把输出里的冒号换成换行。现在每行一个目录。你输入 `node` 时，Shell 从上往下查找这些目录，**找到第一个名为 `node` 的可执行文件，就启动它。**

```mermaid
flowchart TD
    A["Shell 读取命令"] -->|内建命令，例如 cd| G["Shell 自己切换目录"]
    A -->|外部程序，例如 node| P["按 PATH 的目录顺序查找外部程序"]
    P --> Q{"找到同名的可执行文件？"}
    Q -->|找到| R["启动第一个匹配的程序<br/>例如 /opt/homebrew/bin/node"]
    Q -->|目录全部查完仍未找到| S["提示 command not found"]
    classDef focus fill:#e5efff,stroke:#3867a1,color:#122943,stroke-width:2px;
    class P focus;
```

最后运行 `node -v`，让找到的 Node.js 报告版本。后面的练习可以沿用 MiniCMS 使用的 Node.js 24。如果找不到 `node`，先安装 Node.js，再打开终端确认版本。

## 在一个终端启动服务，在另一个终端访问

**终端一**负责运行服务。把下面整段粘贴进去。`node -e` 会执行引号里的 JavaScript，让这个 Node.js 进程在本机的 8000 端口等待请求。

```bash
node -e '
require("http").createServer((request, response) => {
  if (request.url === "/") {
    response.end("hello from 8000\n");
  } else {
    response.statusCode = 404;
    response.end("not found\n");
  }
}).listen(8000, "127.0.0.1");
'
```

启动后通常没有输出，也不会马上回到提示符，因为服务还在运行。保持这个窗口开着，**另开终端二**，向它发一次请求：

```bash
curl http://127.0.0.1:8000
```

看到 `hello from 8000`，说明请求已经到达终端一里的 Node.js，返回的正是代码里写的那行文字。这里 `127.0.0.1` 指这台 Mac，`8000` 是服务监听的端口。想核对谁在监听，在终端二运行：

```bash
lsof -nP -iTCP:8000 -sTCP:LISTEN
```

看 `COMMAND` 和 `NAME` 两列，应当能找到 `node` 和 `127.0.0.1:8000 (LISTEN)`。[Node.js 监听地址说明](https://nodejs.org/api/net.html#serverlistenport-host-backlog-callback)

## 把检查网页的动作做成一个 CLI

刚才用 `curl` 看到了网页内容。现在写一个自己的命令 `sitecheck`：输入网址，让它报告 HTTP 状态码。这样，即使两个网址都打不开，也能区分「服务器回了 404」和「根本没连上服务器」。

终端一继续运行服务。在终端二执行 `cd ~/linux-playground`，再用编辑器在这个文件夹里新建 `sitecheck.js`，写入下面的代码并保存。

```js
#!/usr/bin/env node

async function main() {
  const [url] = process.argv.slice(2);

  if (url === "--help") {
    console.log("用法：./sitecheck.js <URL>");
    return;
  }

  if (!url) {
    console.error("错误：缺少 URL");
    console.error("用法：./sitecheck.js <URL>");
    process.exitCode = 1;
    return;
  }

  try {
    const response = await fetch(url);
    const result = `${response.status} ${response.statusText} ${url}`;

    if (!response.ok) {
      console.error(result);
      process.exitCode = 1;
      return;
    }

    console.log(result);
  } catch {
    console.error(`请求失败：${url}`);
    process.exitCode = 1;
  }
}

main();
```

### sitecheck 怎样决定输出和退出码

输入 `node sitecheck.js http://127.0.0.1:8000` 时，**Shell 启动 `node` CLI，Node.js 执行 `sitecheck.js`，网址作为参数传给 `sitecheck.js`。** `process.argv` 是 Node.js 提供的数组，`sitecheck.js` 用它读取命令行参数。这次运行时，`process.argv` 数组里有三项，依次是 Node.js 的路径、`sitecheck.js` 的路径和你输入的网址。

`const [url] = process.argv.slice(2)` 分两步读。`slice(2)` 跳过前两项，留下 `["http://127.0.0.1:8000"]`。`[url]` 取出其中的网址，赋给变量 `url`。

如果第一个参数是 `--help`，程序就显示用法；没有参数，就提示缺少网址；其他情况，把它当作网址交给 `fetch` 尝试访问。

```mermaid
flowchart TD
    A{"第一个参数是什么？"}
    A -->|--help| H["输出用法<br/>标准输出 · 退出码 0"]
    A -->|没传或为空| M["提示缺少 URL 和用法<br/>标准错误 · 退出码 1"]
    A -->|其他值| F["调用 fetch(url)"]
    F -->|请求失败| C["进入 catch，提示请求失败<br/>标准错误 · 退出码 1"]
    F -->|收到响应| R{"response.ok？"}
    R -->|是：200～299| S["输出状态和 URL<br/>标准输出 · 退出码 0"]
    R -->|否：例如 404| E["输出状态和 URL<br/>标准错误 · 退出码 1"]
```

`sitecheck.js` 用 `console.log` 打印正常结果，用 `console.error` 打印错误信息。Node.js 进程结束时，还会用一个数字表示这次运行是否成功，这个数字叫**退出码**。检查成功时默认是 `0`；检查失败时，`sitecheck.js` 用 `process.exitCode = 1` 把退出码设为 `1`。Shell 会记住上一条命令的退出码。

### 在终端二验证五种结果

先试首页。紧接着运行 `echo $?`，它会显示**上一条命令**的退出码：

```bash
node sitecheck.js http://127.0.0.1:8000
echo $?
```

你会先看到 `200 OK` 和网址，再看到 `0`。然后逐条试下面四种情况，每次运行后都紧接着输入 `echo $?`。

| 在终端二运行 | 应该看到什么 | 退出码 |
|---|---|---|
| `node sitecheck.js --help` | 用法 | 0 |
| `node sitecheck.js` | 缺少 URL 的提示和用法 | 1 |
| `node sitecheck.js http://127.0.0.1:8000/missing` | `404 Not Found` 和网址 | 1 |
| `node sitecheck.js http://127.0.0.1:9999` | 请求失败和网址（假设 9999 没有服务监听） | 1 |

最后两行值得对照。收到 `404` 时，8000 端口上的服务已经回答了请求，要检查的是路径 `/missing`。访问空闲端口时，连 HTTP 响应都没收到，要检查的是服务有没有启动、端口写得对不对。

### 直接运行脚本，把检查结果存下来

继续在终端二运行：

```bash
chmod +x sitecheck.js
./sitecheck.js http://127.0.0.1:8000
```

`chmod +x` 给文件加上执行权限。`./` 表示从当前目录找这个文件；脚本开头的 `#!/usr/bin/env node` 会让系统通过前面看过的 `PATH` 找到 Node.js。现在不用在命令前写 `node`，应该也能看到相同的 `200 OK`。

想让一个文件只留成功结果，另一个文件专门用来排查失败原因，可以在同一条命令里指定两个去处。服务还在运行时，先在**终端二**执行一次。

```bash
./sitecheck.js http://127.0.0.1:8000 >> check-result.txt 2>> check-error.txt
```

检查成功时，`console.log(result)` 打印一行 `200 OK ...`。这行文字通常显示在终端，这里 Shell 用 `>> check-result.txt` 把它追加到结果文件。这个输出通道叫**标准输出**。

检查失败时，`console.error(...)` 会打印错误信息。它走的是**标准错误**通道，Shell 用 `2>> check-error.txt` 把它追加到错误文件。

Shell 在启动程序前就会打开这两个文件。文件不存在时会先创建，已经存在时就保留原有内容。即使这次没有错误输出，`check-error.txt` 也会被创建。

回到**终端一**按 `Control-C` 停止服务。在**终端二**用同一条命令再查一次，紧接着看退出码，然后查看两个文件。

```bash
./sitecheck.js http://127.0.0.1:8000 >> check-result.txt 2>> check-error.txt
echo $?
cat check-result.txt
cat check-error.txt
```

`echo $?` 应该显示 `1`。`check-result.txt` 的最后一行是第一次的 `200 OK http://127.0.0.1:8000`，`check-error.txt` 的最后一行是第二次的「请求失败」和网址。

在[第 04 章](./04-SSH-从Mac安全连接Linux.md)，你会在 Mac 的终端里用 SSH 登录一台运行 Ubuntu 的阿里云 ECS 服务器。登录后，运行 `hostname`，就能看到这台云服务器的主机名。
