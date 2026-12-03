# 06. 等待数据库时 Node.js 在做什么

你在 MiniCMS 打开文章列表。假设 PostgreSQL 要花两秒才能查到文章，这时另一个人访问同一个后端的健康检查接口，他也得等两秒吗？

Node.js 把查询发给 PostgreSQL 后，等数据库查文章的这段时间里，它可以先回复健康检查。等文章查回来，假设 Node.js 要用一个 `for` 循环逐条处理结果，这时收到的健康检查请求就得等循环跑完。

## 1. 文章列表的哪一行要等数据库？

```ts
// server/src/modules/articles/article-router.ts 的局部片段
const query = listArticleQueryScheme.parse(req.query);
const { articles, total } = await getArticles(query);
res.json({
  data: articles,
  pagination: { page: query.page, pageSize: query.pageSize, total },
});
```

### 调用 getArticles 和 await 它，分别拿到什么？

先把路由里的 `await getArticles(query)` 拆开看：

```ts
const pending = getArticles(query);   // 现在拿到一个 Promise
const result = await pending;         // 查询成功后，拿到 { articles, total }
```

**`async` 写在函数定义上。** 项目里的定义是 `async function getArticles(...)`。调用这样的函数，一定会拿到一个 Promise。哪怕一个函数只写 `async function f() { return 3; }`，调用 `f()` 拿到的也是 Promise，`await f()` 的结果才是数字 `3`。

**Promise 是调用方现在就能拿到的对象。** 在第一行，它代表已经发起的这次文章查询。查询可以还在进行，也可以已经成功或失败。普通函数也能返回 Promise，比如 `function load() { return fetch(url); }` 会直接把 `fetch` 返回的 Promise 交给调用方。

**`await` 写在需要结果的地方。** 第二行等待的是第一行发起的那一次查询。成功时，`result.articles` 就是文章列表；失败时，错误会在 `await` 这一行抛出。回到上面的路由，只有拿到 `articles` 和 `total`，才能用 `res.json` 回复页面。

以后看到 TypeScript 里的 `Promise<Article>`、`Promise<void>`，可以回看 [MiniCMS 14B 的 Promise 复习](../backend-system-learning/14B-管理后台里的TypeScript-Promise和React状态.md#2-promise-是以后才拿到的结果)。

此时执行 SQL 的是 PostgreSQL。Node.js 记着收到结果后还要往下执行，但它现在可以去处理健康检查。像服务员把订单交给厨房，第一桌在等菜，他还有空招呼第二桌。下面让两桌请求真的跑一次。

## 2. 发一个慢请求，看健康检查要等多久

这个实验可以只在本机做。它用计时器模拟等待查询结果，再用一个持续计算的循环作对照。两次慢请求都约两秒，**要比较的是健康检查花了多久**。

**终端 A** 在学习仓库根目录启动[实验服务](./labs/03-event-loop.mjs)，保持运行。

```bash
node backend/node-network-foundations/labs/03-event-loop.mjs
```

**终端 B** 也进入学习仓库根目录，依次运行下面两条命令。这个[观察程序](./labs/04-probe.mjs)会先发慢请求，等服务告诉它“开始了”，马上再发健康检查。你只要看每次输出中以“健康检查”开头的那一行。

```bash
node backend/node-network-foundations/labs/04-probe.mjs wait
node backend/node-network-foundations/labs/04-probe.mjs block
```

| 模式 | 终端 A 里的服务在做什么 | 终端 B 通常会看到什么 |
|---|---|---|
| `wait` | 设好两秒的计时器，等时间到 | 健康检查很快返回，整轮仍用约两秒 |
| `block` | 用循环连续计算约两秒 | 健康检查也要等到循环结束 |

机器负载会影响具体毫秒数。对比完，在 A 按 `Ctrl+C`。如果你能解释为什么只有第二次的健康检查也变慢，就已经抓住这一章的重点。

## 3. 为什么给循环加上 async 也没用？

实验服务里，两种模式就在同一个 `async` 回调中。下面分别是产生两秒耗时的代码：

```js
// wait：计时器到点以后，再继续这次请求
await delay(2000);
```

```js
// block：在循环结束前，Node.js 一直在这里读取时间、比较大小
const end = performance.now() + 2000;
while (performance.now() < end) {
  // 故意忙等两秒
}
```

Node.js 用来执行这些 JavaScript 的线程叫**主线程**。第一段把接下来要做的事留到计时器到点，主线程腾出来了。第二段里，每一次判断时间都要主线程亲自做，所以健康检查的处理函数只能排在它后面。你给函数加上 `async`，里面的循环依然得这样跑完。

回到上一章，`JSON.parse(text)` 也需要主线程实际做解析。理解这个差别，以后碰到接口慢，就知道先观察其他请求有没有一起变慢，再去查耗时在哪里。

## 4. 数据库查好了，谁来接着回复？

回到文章列表。图里的 A 是你的文章查询，B 是另一个人的健康检查。顺着 Node.js 那一列看，它先接 A，中途回复 B，等 PostgreSQL 交回结果，才接着回复 A。

```mermaid
sequenceDiagram
    participant A as 请求 A 的客户端
    participant B as 请求 B 的客户端
    participant N as Node.js 主线程
    participant D as PostgreSQL
    A->>N: 查询文章列表
    activate N
    N->>N: 校验输入，准备查询
    N->>D: 通过驱动发起数据库查询
    Note over N: A 在 await 处暂停后续步骤<br/>调用栈腾出执行机会
    deactivate N
    Note over D: 执行查询
    B->>N: 请求健康检查
    activate N
    N-->>B: 返回健康检查结果
    deactivate N
    D-->>N: 查询结果就绪
    activate N
    N->>N: 驱动处理结果，Promise 完成<br/>继续 A 的 await 后续
    N-->>A: 返回文章列表 JSON
    deactivate N
```

Node.js 会在当前正在执行的 JavaScript 告一段落后，安排已经可以做的工作，比如处理新请求、读取数据库发来的数据。这种反复等待并安排工作的机制叫**事件循环**。数据库驱动读到结果，让代表这次查询的 Promise 完成，之前停在 `await` 后面的代码就有机会继续，最后调用 `res.json`。[Node.js 事件循环说明](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)

<details>
<summary>如果想把调用栈、微任务和 libuv 对上这张图</summary>

调用栈记录眼下正在执行的 JavaScript 函数。Promise 完成后，`await` 后续的代码会作为微任务等待执行；正在运行的同步循环仍要先结束。V8 执行 JavaScript，Node.js 借助 libuv 和操作系统等待网络数据就绪。有些文件或加密操作会用到工作线程池，这次 SQL 查询则由 PostgreSQL 自己执行。[Node.js 的事件循环与工作线程池](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)

</details>

## 5. 主线程有空，为什么查文章还可能排队？

顺着 `getArticles` 再往下看。MiniCMS 的 repository 通过 Prisma Client 发起查询，项目配置的 PrismaPg 适配器和 pg 驱动使用数据库连接把查询交给 PostgreSQL，再读回结果。在这段通信里，Node.js 是数据库的客户端。

数据库连接可以重复使用。驱动把这些连接放在一起管理，这就是**连接池**。请求多起来，如果连接都有人用，下一条查询就得先等空位。文章查询要借数据库连接，所以得排队。健康检查只返回一段固定的 JSON，用不到数据库连接，Node.js 可以先回复它。

## 6. 为什么文章列表要用 Promise.all？

页面既要显示这一页的文章，也要知道总共有多少条，好画出分页按钮。`server/src/modules/articles/article-repository.ts` 里的两次查询共用筛选条件，哪一个都用不到另一个的结果。

```ts
// 省略分页、排序等参数，只保留两个查询的关系
const [articles, total] = await Promise.all([
  prisma.article.findMany({ where }),
  prisma.article.count({ where }),
]);
```

`Promise.all` 让这两项查询可以一起推进，两项都成功后再把结果交给路由。查文章和查总数这两条查询各自何时开始、能不能同时执行，还要看当时有没有可用的数据库连接。这也解释了上一节为什么要关心连接池。

## 7. 如果数据库报错，浏览器会一直等吗？

回到第 1 节的 `await getArticles(query)`。如果查询失败，这里会抛出错误，后面的成功响应就不会执行。MiniCMS 使用 Express 5，路由返回的 Promise 失败时，Express 会把错误交给项目的 `errorHandler`，由它发出错误状态和 JSON。浏览器于是能结束等待、显示失败。

这条链能接上，是因为路由确实 `await` 了查询。如果只在路由里启动一个异步操作，既不等待也不返回它，Express 就无法通过路由返回的 Promise 获知那项操作后来失败了。

## 8. 合上文档，讲给别人听

1. 文章列表的 `await` 暂停了哪几行？这段时间谁在执行 SQL，谁可以回复健康检查？
2. 实验里两个慢请求都用了约两秒。看哪一行输出，能判断哪次请求占住了主线程？
3. 健康检查很快，列表请求却越积越多。即使 Node.js 还有空，查询可能在哪里等？

<details>
<summary>参考答案</summary>

1. 这次列表请求停在 `await getArticles(query)`，拿到结果后才会给 `articles`、`total` 赋值并执行 `res.json(...)`。等待期间由 PostgreSQL 执行 SQL，Node.js 可以回复另一个请求的健康检查。
2. 看终端 B 以“健康检查”开头的那一行。`wait` 时健康检查很快返回；`block` 时它也等了约两秒，因为 Node.js 主线程正在执行同步循环，得等循环结束才能回复。
3. 查询可能在数据库连接池里等空闲连接。已有连接都在使用时，新的文章查询得等其他请求归还连接；健康检查只返回固定 JSON，用不到数据库连接。

</details>

继续阅读：[Cookie 和跨域怎样影响登录](./07-Cookie和跨域怎样影响登录.md)。
