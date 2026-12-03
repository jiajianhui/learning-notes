# 05. JSON 怎样穿过网络变成 req.body

在 MiniCMS 管理端新建文章，你填好标题和正文，点击保存。前端代码手里有一个表单对象 `input`，后端路由却是从 `req.body.title` 读到标题的。这个值是怎么过去的？

浏览器把表单写成 JSON 文本，编码成字节发出去。后端收齐字节，读回文本，再把它解析成自己的 JavaScript 对象。下面跟着标题“文章”走一遍，最后再看保存结果怎样回到页面。

## 1. 前端先把内存中的值表示成文本

前端先要把表单里的值写进 HTTP 请求的正文。只看标题这一个字段，`JSON.stringify({ title: "文章" })` 得到的文本就是 `{"title":"文章"}`。实际保存时，MiniCMS 在 `admin-web-antd/features/articles/api.ts` 对整个表单做这一步：

```ts
// 项目中的核心片段，input 是已经组装好的文章输入
return apiRequest<Article>("/api/articles", {
  method: "POST",
  headers: {
    "Content-type": "application/json",
  },
  body: JSON.stringify(input),
});
```

读这段代码时看两处就够了。`body` 放的是刚生成的 JSON 文本；请求头里的 `Content-Type: application/json` 告诉后端该按什么格式读它。如果文本少了一个右花括号，即使请求头写对了，后端也读不出完整的对象。

## 2. 文本与字节为什么还要分开

假设你在标题栏输入“文章”两个字，点了保存。浏览器发送请求时，会按 UTF-8 这套规则把文字转换成字节：这里的“文”和“章”各占 3 个字节。后端按同样的规则把收到的字节读回文字，得到的还是“文章”。**同一个标题，在输入框里看是 2 个字，在请求里传输时占 6 个字节。**

可以在终端用下面的命令比较这个标题的字符串长度和它占用的字节数：

```bash
node -e 'const text = "文章"; console.log(text.length, Buffer.byteLength(text, "utf8"));'
```

输出是 `2 6`。这里的 `2` 是字符串 `"文章"` 的 `length`，`6` 是这两个字按 UTF-8 编码后的字节数。如果发送整段 `{"title":"文章"}`，字段名、引号和括号也占空间，整份正文是 18 字节。HTTP 请求头里的 `Content-Length` 计算的就是整份正文的字节数。

## 3. 请求到达时，正文可能还没收完

Node.js 读到请求头时，就知道有人发来了 `POST /api/articles`，但装着文章内容的字节可能还在陆续到达。比如，同一份正文可能分两次读到：

```text
第一次读到：{"tit
第二次读到：le":"文章"}
```

如果这时只拿第一段去做 `JSON.parse`，肯定会失败。Node.js 允许程序从 `req` 陆续读取正文，直到读完，这就是这里说的“可读流”。每次读到的一块字节在代码里叫 `Buffer`。一个汉字的几个字节也可能分在两块里，所以本章实验先把字节拼齐，再按 UTF-8 读成文字。小请求一次就收完也很正常。[Node.js 请求对象说明](https://nodejs.org/api/http.html#class-httpincomingmessage)

## 4. express.json 做了什么

写 MiniCMS 的文章路由时，你能直接用 `req.body.title`，是因为 `server/src/app.ts` 提前安排好了读取正文的步骤：

```ts
app.use(express.json({ limit: "1mb" }));
```

`express.json()` 遇到标明 JSON 格式的请求，会读取请求体的字节，按 UTF-8 解码成 JSON 文本，再把这段文本解析成文章对象，存入 `req.body`。路由此时读 `req.body.title` 就能得到字符串 `"文章"`。`limit: "1mb"` 限制的是整份请求正文的大小。

```mermaid
flowchart TD
    subgraph Browser["前端 · 浏览器"]
        A["表单对象 input"] -->|"序列化：JSON.stringify()"| B["JSON 文本"]
        B -->|按 UTF-8 编码| C["请求体字节"]
    end
    C -->|随 HTTP 请求发送| D
    subgraph Server["后端 · Express"]
        subgraph Middleware["express.json() 内部"]
            D["从请求体读取字节"] -->|按 UTF-8 解码| E["JSON 文本"]
            E -->|"反序列化：JSON.parse()"| F["JavaScript 文章对象"]
        end
        F -->|存入 req.body| G["文章路由读取 req.body.title"]
    end
```

读出对象以后，还有一件事要确认：这些值能用来创建文章吗？例如，把标题换成数字 `123`，正文 `{"title":123}` 依然是合法 JSON，解析得到的对象里，`req.body.title` 的值是数字。文章路由随后用 `createArticleSchema.parse(req.body)` 检查字段；标题要求是字符串，数字就会在这里被拒绝。

## 5. next 连接的是应用步骤，不是网络连接

正文读完了，同一个保存请求还要经过登录检查，再交给文章路由。Express 把这些处理函数按顺序排好。前一个函数调用 `next()`，Express 就带着同一份 `req` 和 `res` 继续往下走。因此，后面的文章路由能读到前面准备好的 `req.body`。

以登录检查为例：`RequestAuth` 确认当前用户已登录后，调用 `next()`，文章路由才会校验字段、调用数据库写入函数。如果登录已经失效，请求会进入错误处理，文章也就不会写入。整个过程只用浏览器最初发出的那一次 POST。

## 6. 把 JSON 解析过程拿出来观察

下面的小服务会把解析结果原样返回，不会往 MiniCMS 写文章。你可以改动请求正文，观察两件事：收到的字节解码后，这段文本能否解析成对象？如果能，对象里的标题是什么值？

**终端 A** 在学习仓库根目录启动[请求体实验](./labs/02-http-body.mjs)，保持运行。

```bash
node backend/node-network-foundations/labs/02-http-body.mjs
```

**终端 B** 发送下面的请求。`-H` 设置正文格式，`--data-binary` 后面的单引号里是要发送的原文。

```bash
curl -i http://127.0.0.1:4312/echo \
  -H 'Content-Type: application/json' \
  --data-binary '{"title":"文章"}'
```

你会看到 `200 OK`。响应里的 `received.title` 是 `"文章"`，`bytes` 是整份正文的 18 个字节。`chunks` 记录这次分几块读完，可以是 1。

保持 A 运行，在 B 里重复上面的命令，每次只替换 `--data-binary` 后面单引号里的正文。先猜能否解析，再对照结果：

| 换成什么正文 | 实验会返回什么 | 原因 |
|---|---|---|
| `{"title":` | 400，`invalid JSON` | 冒号后面缺值，JSON 没写完整 |
| `{"title":123}` | 200，`received.title` 是数字 `123` | JSON 格式完整，回显服务接受这个值。MiniCMS 的文章路由还会检查标题类型 |

如果想对照代码，实验里把字节读回对象的过程只有三步：

```js
// 核心步骤，chunks 装着这次请求收到的各块字节
const bytes = Buffer.concat(chunks);   // 按顺序拼齐正文
const text = bytes.toString("utf8");   // 读回 JSON 文本
const value = JSON.parse(text);        // 得到可以读取 title 的对象
```

在终端 A 按 `Ctrl+C` 结束实验。

## 7. 响应沿着相反方向走

回到 MiniCMS。文章写入数据库后，页面还需要拿到保存结果。创建文章的路由用下面这行代码回复浏览器：`201` 表示创建成功，`data` 里装着保存后的文章。

```ts
res.status(201).json({ data: article });
```

Express 把这个对象写成 JSON 响应。管理端的 `admin-web-antd/lib/api-client.ts` 收到响应后，先检查状态，再读取正文。只看成功时的两步：

```ts
// 成功路径示意，省略请求配置和错误处理
const response = await fetch(url, options);
const body = await response.json();
```

第一行的 `await fetch(...)` 等到浏览器收到状态码和响应头，就能拿到一个 `Response` 对象，代码把它命名为 `response`。这时用 `response.status` 就能读到 `201`（创建成功），文章数据所在的响应正文可能还在传输。

第二行调用的是浏览器 `Response` 对象的 `json()` 方法。它会读完响应正文，并完成下面两步。假设后端返回的文章标题是“文章”，这里只展示标题字段：

1. **解码（字节 → 文本）。** 浏览器按 UTF-8 把收到的字节读成一段 JSON 文本：`'{"data":{"title":"文章"}}'`。此时得到的是字符串。
2. **解析（文本 → JavaScript 对象）。** 浏览器按 JSON 格式解析这段字符串，相当于执行 `JSON.parse(text)`。这一步完成后，才可以用 `.data.title` 读取标题。

`await response.json()` 等这两步都完成，才把最终的对象赋给 `body`。后端用 `.json({ data: article })` 把文章放在 `data` 字段里，所以 `body.data.title` 的值就是 `"文章"`。这一次调用已经完成了解码和解析，可以直接使用 `body`。

如果服务器返回 404 或 500，第一行通常也能拿到响应，因此项目还会检查 `response.ok`，把失败响应交给错误处理。

## 8. 日志里的 finish 到底证明了什么

假设你点了保存，服务端已经打印了这次请求的耗时，页面却还在转圈。这两件事可以同时发生。

MiniCMS 在 `res.on("finish", ...)` 里记录耗时。`finish` 触发时，Node.js 已把响应交给操作系统发送。日志里的计时到这里就结束了。浏览器什么时候收完数据、解析出文章并更新页面，要看浏览器这一侧。[Node.js 对 finish 的说明](https://nodejs.org/api/http.html#event-finish_1)

## 9. 合上文档，讲给别人听

1. 你在标题栏填了“文章”。从点击保存到路由读出 `req.body.title`，这个值经历了哪些转换？如果正文分两块到，哪一步必须等它收齐？
2. 同样带着 `Content-Type: application/json`，为什么 `{"title":` 会在解析时失败，而 `{"title":123}` 能通过解析，却过不了 MiniCMS 的标题校验？
3. 文章已经写进数据库，服务器也打印了完成日志。浏览器还要做什么，页面才能用上返回的文章？

<details>
<summary>参考答案</summary>

1. 前端用 `JSON.stringify` 把含有标题 `"文章"` 的对象序列化成 JSON 文本，浏览器把文本编码成 UTF-8 字节发送。如果正文分两块到，`express.json()` 要等正文收齐，将解码后的完整 JSON 文本解析成对象，路由才能从 `req.body.title` 读到 `"文章"`。
2. `{"title":` 缺少值和结束的 `}`，`express.json()` 解析时就会报错。`{"title":123}` 是完整的 JSON，解析得到一个对象，但它的 `title` 是数字；文章路由用 Zod 校验时要求标题是字符串，所以这一步才失败。
3. 浏览器还要读完响应正文。`await response.json()` 把收到的字节解码成文本，再把文本解析成 JavaScript 对象；页面拿到这个对象后，就能用 `body.data` 里的文章更新界面。

</details>

继续阅读：[等待数据库时 Node.js 在做什么](./06-等待数据库时Nodejs在做什么.md)。
