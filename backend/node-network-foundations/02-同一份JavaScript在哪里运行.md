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

为什么这个差别会影响 Next.js 组件？`"use client"` 让组件可以使用状态和点击事件。**首次打开页面时**，Next.js 也会在服务端预渲染客户端组件的 HTML。如果在组件渲染时直接读 `window.innerWidth`，这一步就可能报 `window is not defined`。**等用户点击按钮时**，处理点击的代码已经在浏览器执行，可以读取 `window`。需要在页面显示后读取窗口宽度，也可以放进 `useEffect`。[Next.js 服务端与客户端组件说明](https://nextjs.org/docs/app/getting-started/server-and-client-components)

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

导入模块时，模块顶层的代码也会执行。例如，`db/client.ts` 先用 `import "dotenv/config"` 加载配置，再读取 `DATABASE_URL`，创建供后端各模块使用的 Prisma Client。

## 5. TypeScript 被执行前发生了什么

类型声明帮助开发工具检查代码，但不会自动成为网络输入的运行时规则。

```ts
type Input = { title: string };
```

这个类型不能阻止客户端发送 `{ "title": 123 }`。执行时需要实际的检查逻辑，MiniCMS 使用 Zod 完成这一步。

MiniCMS 启动后端时，tsx 负责转换并运行 TypeScript 代码。完整的类型检查需要另外运行，收到请求时的字段检查则由 Zod 完成。

把三个动作分开：

```text
转换：让源码能进入执行流程
类型检查：在执行前发现类型使用问题
运行时校验：检查真正收到的数据
```

“项目能启动”证明了其中一部分，不能单独证明另外两部分已经通过。

## 6. 环境变量是谁的环境

`process.env` 读取的是当前进程的环境变量。可以把它理解成进程开工时拿到的配置卡：端口是多少、数据库在哪里。通常值是字符串，未设置时是 `undefined`。

所以后端写：

```ts
const port = Number(process.env.PORT ?? 3001);
```

`??` 提供缺省值，`Number` 把环境中的文本转换为数字。

`.env` 则只是一个文件。必须有人读取它，值才会进入程序使用的配置：MiniCMS 后端使用 dotenv；Next.js 有自己的 `.env*` 加载约定；Compose 也有读取和传递变量的规则。三者不能合并成“放一个 .env，所有程序就自动拥有配置”。

在终端运行下面的最小观察，不读取项目密钥：

```bash
FOUNDATIONS_LABEL=from-shell node -p 'process.env.FOUNDATIONS_LABEL'
node -p 'process.env.FOUNDATIONS_LABEL'
```

第一条应输出 `from-shell`。如果你之前没有在 Shell 中设置同名变量，第二条输出 `undefined`。前一条只给那次启动的命令附加了变量，没有永久修改 Shell，也没有修改任何 `.env`。

## 7. 前端的公开配置为什么在构建后固定

项目的 `api-client.ts` 读取：

```ts
const BASE_URL = process.env.NEXT_PUBLIC_API_BASE_URL;
```

在浏览器端构建中，Next.js 会把这类直接引用替换为构建时取得的公开值。浏览器拿到的是包含地址的 JavaScript，不是在运行时访问服务器的 `process.env`。

可以把它想成印在传单上的电话号码：改了办公室通讯录，不会改掉已经印出的传单。生产构建时写入旧 API 地址，之后只改服务器环境变量或重启容器，旧页面代码不会自动换号；需要重新构建并交付相应前端产物。[Next.js 环境变量说明](https://nextjs.org/docs/app/guides/environment-variables#bundling-environment-variables-for-the-browser)

公开配置会送到浏览器，所以数据库密码等服务端秘密不能放到 `NEXT_PUBLIC_` 变量中。

## 8. 合上文档，讲给别人听

1. JavaScript 是同一种语言，为什么 Node.js 默认没有 window？
2. import repository 和通过 HTTP 请求另一台服务，差别在哪里？
3. 把数据库密码写到 NEXT_PUBLIC_ 变量中，会发生什么？
4. 页面仍请求旧地址时，怎样判断应该检查构建结果还是服务器运行配置？

<details>
<summary>参考答案</summary>

1. `window` 是浏览器为网页提供的对象。Node.js 默认没有网页窗口，所以同一句 `window.innerWidth` 在浏览器的点击事件里能读到宽度，在 Node.js 里直接执行会报错。
2. 路由 `import` 了 repository，就可以在同一个后端进程里调用它的函数，直接传入 JavaScript 值。通过 HTTP 调用另一个服务时，要把数据放进请求发给对方，再读取对方的响应。
3. 如果前端代码引用了保存密码的 `NEXT_PUBLIC_` 变量，Next.js 构建时会把密码写进发给浏览器的 JavaScript。访问页面的人就有可能读到它。
4. 先在 Network 看页面实际请求的 URL。如果是旧 API 地址，MiniCMS 的浏览器代码在构建时就读了 `NEXT_PUBLIC_API_BASE_URL`，要核对构建时的值和部署的前端版本。如果浏览器请求的是正确的 API，但后端连到了旧数据库，就查 API 进程读到的 `DATABASE_URL`。

</details>

继续阅读：[服务怎样监听端口并等待请求](./03-服务怎样监听端口并等待请求.md)。
