# 01. npm run dev 后面发生了什么

在 MiniCMS 的两个目录里，你都执行过 `npm run dev`。前端启动 Next.js，后端启动 Express。命令一样，为什么结果不同？

先猜一猜：`dev` 是 Node.js 内置命令，还是这个项目自己起的名字？

## 1. 同样输入 npm run dev，前后端分别启动了什么？

两个 `package.json` 的相关片段如下，省略了其他脚本：

前端 `admin-web-antd/package.json`：

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  }
}
```

后端 `server/package.json`：

```json
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "start": "tsx src/server.ts"
  }
}
```

`npm run dev` 让 npm 读取当前项目的 `package.json`，执行 `scripts.dev` 里写的命令。

- **在前端目录**，npm 运行 `next dev`。`next` 是 Next.js 提供的命令行工具（CLI），它读到自己的子命令 `dev`，就启动开发服务。你打开后台时，这个服务向浏览器提供页面和 JavaScript。
- **在后端目录**，npm 运行 `tsx watch src/server.ts`。`tsx` 帮 Node.js 运行 TypeScript 入口文件 `src/server.ts`，文件里的 `app.listen(port)` 让 Express 开始接收请求。`watch` 表示源码修改后自动重新运行。

所以，`npm run dev` 中的 `dev` 是你在项目里起的脚本名；前端脚本 `next dev` 中的 `dev` 才是 Next.js 定义的启动方式。

## 2. 只在项目里装了 Next.js，npm 为什么能找到 next？

Next.js 在自己的 `package.json` 里用 `bin` 声明命令入口：

```json
{
  "bin": {
    "next": "./dist/bin/next"
  }
}
```

安装依赖时，npm 会在项目的 `node_modules/.bin` 目录里创建名为 `next` 的入口，指向上面声明的文件。

执行 `npm run dev` 时，npm 把这个目录加进脚本的 `PATH`（查找命令时要搜索的目录）。这样，负责执行脚本的 Shell 就能找到项目里的 `next`，再把参数 `dev` 交给它。[npm 脚本如何查找命令](https://docs.npmjs.com/cli/v11/commands/npm-run/)

<details>
<summary>在 Mac 上查看 next 的入口和执行它的程序</summary>

在已经装好依赖的前端目录运行：

```bash
cd ~/Desktop/mini-cms/admin-web-antd
ls -l node_modules/.bin/next
head -n 1 node_modules/next/dist/bin/next
```

`ls -l` 显示本地的 `next` 链接指向哪个文件。`head -n 1` 只读那个文件的第一行，你会看到 `#!/usr/bin/env node`。这行叫 shebang，在 macOS 上它告诉系统通过 `env` 找到 `node`，用 Node.js 执行入口文件里的 JavaScript。

</details>

## 3. next dev、next build 和 next start 分别做什么？

本地开发时，`next dev` 启动开发服务，修改页面后就能看到效果。上线时，先用 `next build` 生成生产版本，构建完成后这条命令就结束了。接着用 `next start` 启动服务，持续接收浏览器请求。

MiniCMS 后端的生产脚本是 `tsx src/server.ts`。它运行同一个后端入口，省去了开发时监视文件变化的 `watch`。

## 4. 合上文档，讲给别人听

1. 为什么两个目录的 `npm run dev` 会执行不同命令？
2. 没有全局安装 next，npm 脚本为什么能找到它？
3. 在终端直接输入 next 提示找不到命令，能否据此认定依赖没有安装？
4. 把后端脚本名改为 `serve`，原来的 `npm run dev` 还能自动猜到它吗？只推理，不必修改项目。

<details>
<summary>参考答案</summary>

1. 两个目录各有一份 `package.json`。npm 读当前项目的 `scripts.dev`，所以前端执行 `next dev`，后端执行 `tsx watch src/server.ts`。
2. 安装 Next.js 后，项目的 `node_modules/.bin` 里有 `next` 的入口。npm 运行脚本时会把这个目录加进 `PATH`，Shell 就能找到它。
3. 不能。直接在终端输入 `next` 时，Shell 使用当前终端的 `PATH`。即使项目里已经装了 Next.js，这个 `PATH` 也可能不包含项目的 `node_modules/.bin`。
4. 如果把 `dev` 改名为 `serve`，`npm run dev` 会提示找不到 `dev` 脚本。要启动同一个后端，改用 `npm run serve`。

</details>

下一章：[同一份 JavaScript 在哪里运行](./02-同一份JavaScript在哪里运行.md)。
