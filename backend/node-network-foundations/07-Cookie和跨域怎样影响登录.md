# 07. Cookie 和跨域怎样影响登录

你在 MiniCMS 输入账号密码，登录成功。刷新管理页面以后，页面会向 `/api/auth/me` 问“我现在是谁？”这一次没有再提交密码，后端怎么认出你？

登录成功时，后端给浏览器一个随机编号，浏览器用 **Cookie** 保存它。下一次请求带回这个编号，后端就能查到对应的登录记录，这份记录叫 **Session**。如果刚登录就收到 401，沿着编号走一趟：后端发出来了吗？浏览器带回来了吗？记录还有效吗？

## 1. 登录成功，浏览器收到了什么？

打开 `server/src/modules/auth/auth-router.ts`，看登录成功前的最后几步。后端验证密码后，会生成一个随机字符串，代码里叫 `token`。它为这次登录准备了两样东西：

- **给数据库的登录记录。** 后端把编号算成一个用于查找的值（`tokenHash`），连同管理员 ID 和过期时间存进 Session。
- **给浏览器的登录凭证。** 后端用 `res.cookie` 把原始编号放进名为 `mini_cms_session` 的 Cookie，通过响应头 `Set-Cookie` 交给浏览器。

同一份响应的 JSON 里还有管理员的 ID 和用户名，供页面显示。刷新后，页面能重新确认身份，靠的是浏览器保存的 Cookie 和数据库里的 Session。即使两次请求复用了同一条网络连接，后端仍会检查这次请求带来的凭证。

## 2. 刷新一次页面，看编号怎样回来

按 MiniCMS README 启动本地前后端，在 `http://localhost:3000` 打开后台。用现有账号登录前，先打开开发者工具的 Network。只需看 Cookie 的名字和收发方向，凭证值留在浏览器里。

| 你做的动作 | 在 Network 里选哪条请求 | 具体看什么 |
|---|---|---|
| 提交登录 | `POST /api/auth/login` | 响应头的 `Set-Cookie` 里有没有 `mini_cms_session`？在开发者工具的 Cookie 存储面板里能找到它吗？ |
| 登录成功后刷新后台 | `GET /api/auth/me` | 请求的 Cookies 里有没有同名 Cookie？响应里有没有你的管理员信息？ |

第一条是**后端请浏览器保存编号**，第二条是**浏览器把编号交还给后端**。开发者工具中，这两处分别出现在响应和请求里。上一章的文章 JSON 放在正文，这个凭证则随请求头发送。

```mermaid
sequenceDiagram
    participant B as 浏览器
    participant A as Express
    participant D as PostgreSQL
    B->>A: POST /api/auth/login，提交账号密码
    A->>D: 密码验证通过，保存 Session
    A-->>B: Set-Cookie 设置编号，JSON 返回管理员信息
    B->>A: GET /api/auth/me，Cookie 带回编号
    A->>D: 按编号的哈希查 Session 和管理员
    D-->>A: 返回登录记录
    A-->>B: 登录仍有效，返回管理员信息
```

## 3. 为什么带了 Cookie 还会收到 401？

看 `server/src/middleware/require-auth.ts` 的 `RequestAuth`。它先从本次请求里读编号，再按同样的规则计算哈希，用它去查 Session。找到记录且还在有效期内，才把管理员信息交给后面的路由。退出登录时，项目会删除对应的 Session，并通知浏览器清除 Cookie。

现在可以根据刚才的两条请求决定往哪查：

| 你看到什么 | 下一步看哪里 |
|---|---|
| 登录响应带了 `Set-Cookie`，浏览器却没有保存 | 看浏览器给出的拒绝原因，再对照下一节的 Cookie 设置和第 6 节的请求配置 |
| 已经保存，发给 `/me` 时却没有带上 | 看这次请求实际发往哪个主机、使用什么协议，以及前端是否允许携带凭证 |
| 请求确实带了 Cookie，`/me` 仍然返回 401 | 看响应的错误信息，检查服务端能否找到 Session，以及记录是否过期 |

还有一种现象：页面报的是 **CORS 错误**，连响应内容都读不到。先记下浏览器报错，第 6 节再查它为什么不肯把响应交给页面代码。

## 4. 浏览器根据什么决定要不要带 Cookie？

比如，线上后台页面在 `admin.example.com`，点文章时请求发往 `api.example.com`。浏览器会拿**这次请求的目标地址**去匹配已经保存的 Cookie。MiniCMS 的设置集中在 `server/src/modules/auth/session.ts`，排查时按现象查对应的一行就够了。

| 你的疑问 | 这项设置管什么 |
|---|---|
| UI 和 API 是两个主机，Cookie 跟哪一个走？ | 项目省略了 `Domain`，Cookie 属于设置它的 API 主机。`Path=/` 让这个主机下的各条路径都能匹配 |
| 线上为什么要看请求是不是 HTTPS？ | 生产配置开启 `Secure`，浏览器通过安全连接发送这个 Cookie |
| 页面脚本读不到，怎么还能登录？ | `HttpOnly` 限制 `document.cookie` 读取它，浏览器仍能在符合条件的请求中自动携带 |
| 跨站时也会自动带吗？ | `SameSite=Lax` 会限制跨站携带，先用下一节的两个地址判断这次请求是否跨站 |
| 过几天为什么要重新登录？ | 浏览器的 Cookie 有保存期限，服务器也会独立检查 Session 的到期时间 |

这些属性可以直接在浏览器的 Cookie 面板中核对。[Cookie 属性说明](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

## 5. 同一台电脑上的两个端口，为什么也会跨域？

你打开的页面是 `http://localhost:3000`，请求发往 `http://localhost:3001`。比较**协议、主机、端口**，只要有一项不同，浏览器就把它们算作不同的来源。这里端口不同，所以浏览器会检查页面有没有权限读取 API 的响应。

刚才 Cookie 的 `SameSite` 用的“站”范围更宽。这里两个地址的协议和主机相同，端口不参与站点判断，因此它们**跨来源，但同站**。这解释了一个常见现象：本地登录既要配置跨域，又可以使用 `SameSite=Lax`。线上同为 HTTPS 的 `admin.example.com` 和 `api.example.com` 也通常同站。

本地跟练时两边统一用 `localhost`。如果一边改成 `127.0.0.1`，即使连的是同一台电脑，浏览器匹配 Cookie 时看到的主机名也变了。

## 6. 为什么 curl 能看到结果，页面却报 CORS？

curl 能读到响应，说明这个地址回复了它。网页还要经过浏览器的一道检查：**这个 API 允许当前来源的页面读取带凭证的响应吗？** 这套通过响应头表达许可的规则叫 CORS。以本地后台为例，看项目两端各写了什么：

```ts
// 管理端 lib/api-client.ts，摘出与 Cookie 有关的一行
fetch(url, { ...options, credentials: "include" });
```

前端的 `include` 告诉浏览器，这次跨来源请求也要按 Cookie 规则收发凭证。它发往的主机、协议等仍需满足上一节讲的条件。

```ts
// 后端 server/src/app.ts
cors({ origin: adminWebOrigin, credentials: true });
```

后端通过响应头告诉浏览器，配置的后台来源可以读取带凭证的响应。如果页面从 `http://localhost:3000` 打开，就要和允许的来源对得上；带凭证时允许来源不能填通配符 `*`。[CORS 说明](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

MiniCMS 还会在服务器上检查写请求的 `Origin`，来源与配置不符时返回 403 和 `INVALID_ORIGIN`。接着，受保护的文章路由还会用 Session 检查管理员身份。于是排错时有三个不同的问题：**浏览器肯让页面读吗？服务器接受这个写请求的来源吗？当前管理员登录有效吗？**

## 7. 点击一次登录，Network 里怎么多了个 OPTIONS？

本地后台跨来源提交 JSON 时，浏览器通常先替页面发一条 `OPTIONS`，问 API：“来自这个来源的页面能用 POST、带这个 Content-Type 吗？”这一步叫**预检**。许可通过后，浏览器才发送装着账号密码的 POST。预检结果可以缓存，所以每次登录不一定都能看到 OPTIONS。

回到 Network 看登录请求：如果只有 OPTIONS，随后浏览器报预检失败，先对照允许的来源、方法和请求头；如果 POST 已经发出，就点开 POST 看实际响应。OPTIONS 常见的 204 只说明这一步得到了响应，管理员的身份要在真正的登录请求里验证。

<details>
<summary>想单独查看本地 API 的预检响应头时，再用这条命令</summary>

本地 API 运行时执行。下面的来源按项目默认的开发端口填写：

```bash
curl -i -X OPTIONS http://localhost:3001/api/auth/login \
  -H 'Origin: http://localhost:3000' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type'
```

看响应允许的来源能否对上页面地址、是否允许凭证，以及方法和请求头是否匹配。curl 只显示服务器的回答，实际放行与否由浏览器判断。

</details>

## 8. 合上文档，讲给别人听

1. 在登录响应和刷新后的 `/me` 请求里，分别去哪里找 `mini_cms_session`？谁发给谁？
2. 同一个 401，“请求没带 Cookie”和“带了仍失败”，你下一步分别查哪里？
3. 本地登录出现 OPTIONS、POST 两条记录。哪条在问跨域许可，哪条在核验密码？页面只是打不开响应时，为什么不该先去改密码？

<details>
<summary>讲完后再看提示</summary>

从“保存、携带、核验”三步复述一次登录。讲跨域时，再加一个问题：浏览器是否允许这个来源的页面读到 API 的响应？把每一步对应到 Network 里的一项观察。

</details>

继续阅读：[把本地原理带到线上排错](./08-把本地原理带到线上排错.md)。
