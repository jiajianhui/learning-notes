# 02. 同一份 JavaScript 在哪里运行

你在前端和后端都写 TypeScript。为什么前端点击事件里能访问 `window`，后端却能读取数据库连接地址、监听端口？

关键是执行位置。语言描述怎么算，运行环境决定程序能向外界做什么。

## 1. 语言像手艺，运行环境像工作场所

同一个厨师到家庭厨房和餐厅厨房，都可以切菜，但能够使用的设备不同。JavaScript 也一样：函数、对象、数组属于语言；DOM、文件和网络能力由运行环境提供。

| 能力 | 浏览器页面 | Node.js 进程 |
|---|---|---|
| 执行函数、操作对象、使用 Promise | 可以 | 可以 |
| 操作页面 DOM、使用 window | 可以 | 默认没有 DOM 和 window |
| 访问本机服务器文件系统 | 受浏览器权限和 API 限制 | 可通过文件 API，在进程权限范围内操作 |
| 监听 TCP/HTTP 端口 | 普通页面没有这类服务端 API | 可以 |
| 发出 HTTP 请求 | 可以，例如 fetch | 也可以，例如 fetch |

所以看见 `fetch` 不能直接判断代码在浏览器中。要追问是谁调用了它、代码运行在哪个进程或页面里。

Node.js 中，V8 负责 JavaScript 的执行与内存管理；Node.js 还提供模块、文件、网络等接口，借助 libuv 和操作系统协调相应工作。V8 不是整个 Node.js，浏览器也不是 Node.js 加上一个窗口。

## 2. MiniCMS 同时存在几个执行现场

下面每一列是一个执行现场，时间从上往下。先取得页面，再由浏览器里的代码发出文章请求：

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant W as Next.js 开发服务
    participant A as Express API
    participant D as PostgreSQL
    Note over W,A: 两个分别启动的 Node.js 服务
    B->>W: 请求页面与资源
    W-->>B: 返回 HTML 与浏览器需要的 JavaScript
    Note over B: 执行页面交互代码<br/>用户查看文章列表
    B->>A: fetch 请求文章 API
    A->>A: 校验输入、检查权限
    A->>D: 通过数据库客户端查询
    D-->>A: 查询结果
    A-->>B: HTTP 响应，正文为 JSON
    Note over B: 解析结果，更新 React 状态与页面
```

Next.js 和 Express 是分别启动的服务。浏览器按钮触发的文章请求，在当前 MiniCMS 中直接访问配置好的 Express API 地址，不必先经过 Next.js 服务转发。

实际入口可沿这几处追踪：

```text
页面中的事件或 Effect
→ admin-web-antd/features/articles/api.ts
→ admin-web-antd/lib/api-client.ts 中的 fetch
→ server/src/app.ts 挂载的文章路由
```

文件在 `lib` 目录，并不能证明它属于服务端。调用位置和模块依赖决定它最终被用在哪一侧。

## 3. 写了 "use client"，为什么读取 window 还可能报错？

浏览器打开网页时，会给页面里的 JavaScript 提供一个叫 `window` 的对象。例如，点击按钮时可以用 `window.innerWidth` 读取当前窗口宽度。Node.js 运行在服务端，那里没有网页窗口。

| 在哪里试 | 输入什么 | 会看到什么 |
|---|---|---|
| 网页开发者工具的 Console | `typeof window` | `"object"`，浏览器提供了这个对象 |
| 终端 | `node -p 'typeof window'` | `undefined`，Node.js 默认没有这个名字 |

写了 `"use client"`，组件就可以使用状态、点击事件和 `useEffect`。首次打开页面时，Next.js 仍可能在服务器上执行这个组件函数，生成首屏 HTML。如果 `const width = window.innerWidth` 直接写在函数里，服务器执行到这一行就会报 `window is not defined`。

**那在哪里读窗口宽度？** 点击按钮时才需要，就在点击事件的回调里读。组件刚显示就需要，就在 `useEffect` 的回调里读。这个回调只在浏览器里执行，服务端渲染时会跳过它。[React 对 useEffect 的说明](https://react.dev/reference/react/useEffect)

**每个用 `useEffect` 的文件都要写 `"use client"` 吗？** 假设 A 导入 B。A 写了 `"use client"`，B 就可以直接用 `useEffect`，不用再写一遍。反过来，如果只有 B 写了，A 不会因为导入 B 就变成客户端组件。[Next.js 客户端组件说明](https://nextjs.org/docs/app/getting-started/server-and-client-components)

## 4. import 怎样把多个文件连起来

后端 `src/server.ts` 导入 `app`，`app.ts` 又导入路由，路由导入 repository，repository 导入数据库客户端。

```text
server.ts
→ app.ts
→ article-router.ts
→ article-repository.ts
→ db/client.ts
```

这些箭头表示模块依赖，不表示发出了网络请求。它们通常在同一个后端进程里协作，调用函数时直接传递 JavaScript 值。直到数据库客户端真正进行查询，才会涉及后端与 PostgreSQL 的通信。

同一个后端进程里，第一次导入 `db/client.ts` 时会创建一个 Prisma 客户端。哪个文件要查数据库，就导入 `prisma`，用的都是这一个实例。

## 5. TypeScript 被执行前发生了什么

把 `title` 声明为 `string`，编辑器就能提醒你别把标题写成数字，但后端收到请求时还得检查客户端实际发来的值。

```ts
type Input = { title: string };
```

这个类型不能阻止客户端发送 `{ "title": 123 }`。执行时需要实际的检查逻辑，MiniCMS 使用 Zod 完成这一步。

后端能启动，只说明 `tsx` 成功转换并运行了启动代码。要查代码里有没有类型错误，还得单独运行 TypeScript 类型检查。至于请求里的 `title` 到底是不是字符串，Zod 会在请求到达后检查。

## 6. 环境变量是谁的环境

`process.env` 读取的是当前进程的环境变量。可以把它理解成进程开工时拿到的配置卡：端口是多少、数据库在哪里。通常值是字符串，未设置时是 `undefined`。

所以后端写：

```ts
const port = Number(process.env.PORT ?? 3001);
```

`??` 提供缺省值，`Number` 把环境中的文本转换为数字。

`.env` 则只是一个文件。必须有人读取它，值才会进入程序使用的配置：MiniCMS 后端使用 dotenv；Next.js 有自己的 `.env*` 加载约定；Compose 也有读取和传递变量的规则。三者不能合并成“放一个 .env，所有程序就自动拥有配置”。

## 7. 为什么改了 `.env`，页面还在请求旧的 API 地址？

MiniCMS 管理端在 `api-client.ts` 里这样读取 API 地址：

```ts
const BASE_URL = process.env.NEXT_PUBLIC_API_BASE_URL;
```

运行 `next build` 时，Next.js 就把当时的 API 地址写进了发给浏览器的 JavaScript。之后改服务器的 `.env`，已经部署的页面仍会用旧地址。要让页面请求新地址，得用新配置重新构建并部署管理端。[Next.js 环境变量说明](https://nextjs.org/docs/app/guides/environment-variables#bundling-environment-variables-for-the-browser)

公开配置会送到浏览器，所以数据库密码等服务端秘密不能放到 `NEXT_PUBLIC_` 变量中。

## 8. 合上文档，讲给别人听

1. JavaScript 是同一种语言，为什么 Node.js 默认没有 window？
2. import repository 和通过 HTTP 请求另一台服务，差别在哪里？
3. 把数据库密码写到 NEXT_PUBLIC_ 变量中，会发生什么？
4. 改了 `.env`，页面还在请求旧的 API 地址，该查什么？

<details>
<summary>参考答案</summary>

1. `window` 是浏览器为网页提供的对象。Node.js 默认没有网页窗口，也就没有 `window`。
2. 路由 `import` 了 repository，就可以在同一个后端进程里调用它的函数，直接传入 JavaScript 值。通过 HTTP 调用另一个服务时，要把数据放进请求发给对方，再读取对方的响应。
3. 如果前端代码引用了保存密码的 `NEXT_PUBLIC_` 变量，Next.js 构建时会把密码写进发给浏览器的 JavaScript。访问页面的人就有可能读到它。
4. 查前端上次构建时用的 `NEXT_PUBLIC_API_BASE_URL`。如果是旧地址，就用新地址重新构建并部署管理端。

</details>

继续阅读：[服务怎样监听端口并等待请求](./03-服务怎样监听端口并等待请求.md)。
