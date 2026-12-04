# 07. Cookie 和跨域怎样影响登录

你在 MiniCMS 输入账号密码，登录成功。刷新管理页面以后，页面会向 `/api/auth/me` 问“我现在是谁？”这一次没有再提交密码，后端怎么认出你？

登录成功时，后端把这次登录记在数据库里（**Session**），并让浏览器保存一个带随机编号的 **Cookie**。刷新时，浏览器请求 `/api/auth/me` 并带上这个 Cookie。后端找到有效的登录记录，就返回你的管理员信息。

## 1. 登录成功，浏览器收到了什么？

打开 `server/src/modules/auth/auth-router.ts`，看登录成功前的最后几步。后端验证密码后，会生成一个随机字符串，代码里叫 `token`。它为这次登录准备了两样东西：

- **给数据库的登录记录。** 后端把编号算成一个用于查找的值（`tokenHash`），连同管理员 ID 和过期时间存进 Session。
- **给浏览器的登录凭证。** 后端用 `res.cookie` 把原始编号放进名为 `mini_cms_session` 的 Cookie，通过响应头 `Set-Cookie` 交给浏览器。

登录响应的 JSON 正文里还有管理员的 ID 和用户名，供页面显示。

## 2. 登录时看 Set-Cookie，刷新时看 Cookie

按 MiniCMS README 启动本地前后端，在 `http://localhost:3000` 打开后台。用现有账号登录前，先打开开发者工具的 Network。只需看 Cookie 的名字和收发方向，凭证值留在浏览器里。

| 你做的动作 | 在 Network 里选哪条请求 | 具体看什么 |
|---|---|---|
| 提交登录 | `POST /api/auth/login` | 响应头的 `Set-Cookie` 里有没有 `mini_cms_session`？在开发者工具的 Cookie 存储面板里能找到它吗？ |
| 登录成功后刷新后台 | `GET /api/auth/me` | 请求头里的 `Cookie` 有没有带上 `mini_cms_session`？响应里有没有你的管理员信息？ |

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

## 3. 登录和刷新分别在检查什么？

**点登录时**，`POST /api/auth/login` 检查账号和密码。账号不存在或密码不对，这次 POST 返回 401。

**刷新后台时**，`GET /api/auth/me` 检查 Cookie 和 Session。`RequestAuth` 从 Cookie 读出编号，计算哈希，再去数据库查登录记录。记录有效就返回 200 和管理员信息。

如果登录 POST 已经成功，刷新时的 GET 却返回 401，再按下面三种情况查：

| 你看到什么 | 下一步看哪里 |
|---|---|
| 登录响应带了 `Set-Cookie`，浏览器却没有保存 | 看浏览器给出的拒绝原因，再对照下一节的 Cookie 设置和第 6 节的请求配置 |
| 已经保存，发给 `/me` 时却没有带上 | 看这次请求实际发往哪个主机、使用什么协议，以及前端是否允许携带凭证 |
| 请求确实带了 Cookie，`/me` 仍然返回 401 | 看响应的错误信息，检查服务端能否找到 Session，以及记录是否过期 |

## 4. MiniCMS 的登录 Cookie 配了哪些属性？

登录成功时，后端通过 `Set-Cookie` 把登录凭证发给浏览器，同时设置下面这些属性。配置在 `server/src/modules/auth/session.ts`。

| 项目里的配置 | 它管什么 |
|---|---|
| 省略 `Domain` | 登录时，`api.example.com` 通过响应头 `Set-Cookie` 把 Cookie 交给浏览器。刷新后台后，请求 `api.example.com/api/auth/me` 时可以带上它，请求 `admin.example.com` 的页面时不会带。**谁给浏览器设置了这个 Cookie，浏览器就只会在请求那个主机时带上它。** |
| `Path=/` | 该主机下的所有请求路径都能匹配这个 Cookie |
| `HttpOnly` | 页面脚本无法通过 `document.cookie` 读取它，浏览器仍可以随请求自动发送它 |
| 生产环境开启 `Secure` | 浏览器通过 HTTPS 向线上 API 发送这个 Cookie |
| `SameSite=Lax` | 限制浏览器在跨站请求中携带它。下一节用本地后台和 API 的地址说明什么叫“同站” |
| `maxAge` 设为 7 天 | 告诉浏览器这个 Cookie 可以保存多久。后端另外检查数据库中 Session 的有效期 |

这些属性可以直接在浏览器的 Cookie 面板中核对。[Cookie 属性说明](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)

## 5. 同一台电脑上的两个端口，为什么也会跨域？

假设页面在 `http://localhost:3000`，登录和刷新时都请求 `http://localhost:3001` 的 API。**这两个地址同站，但仍然跨域。** 浏览器分别判断三个问题：

| 问题 | 在 MiniCMS 里怎么判断？ |
|---|---|
| 页面能读 API 的响应吗？（CORS） | 3000 和 3001 端口不同，所以跨域。API 需要通过 CORS 允许这个页面读取带 Cookie 的响应。 |
| `SameSite=Lax` 会挡住 Cookie 吗？ | 两边都是 `http://localhost`，判断同站时不看端口，所以这项规则允许携带 Cookie。页面读取响应仍要满足上一行的 CORS 要求。 |
| 如果把 API 地址换成 `127.0.0.1:3001`，原来的 Cookie 还能带上吗？ | 不能。登录时 Cookie 由 `localhost` 设置，项目又省略了 `Domain`，换成 `127.0.0.1` 就匹配不上原来的主机了。 |

## 6. 为什么 curl 能看到结果，页面却报 CORS？

**后端把允许的页面来源写在响应头里。浏览器收到响应后，会核对这些头，再决定是否把响应交给页面里的 JavaScript。** 比如，你在 `http://localhost:3000` 打开管理后台，页面用 `fetch` 请求 `http://localhost:3001/api/auth/me`，并设置了 `credentials: "include"`。。[CORS 说明](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

```mermaid
flowchart TD
    A["Express 返回 HTTP 响应<br/>CORS 中间件按后端配置填写响应头"]
    A -->|浏览器收到响应| B{"Access-Control-Allow-Origin 的值<br/>与发起请求的页面来源 http://localhost:3000 一致吗？"}
    B -->|一致| C{"这次 fetch 使用了凭证模式 include<br/>Access-Control-Allow-Credentials 的值是 true 吗？"}
    B -->|不一致或缺少该头| F["浏览器报 CORS 错误<br/>页面的 fetch 失败，读不到响应"]
    C -->|否| F
    C -->|是| D["页面的 fetch 拿到 Response<br/>可以用 response.json() 读取响应正文"]
    A -->|curl 收到响应| E["curl 直接显示响应内容<br/>跳过浏览器的 CORS 检查"]
```

这次请求用了 `credentials: "include"`，浏览器确认响应头既允许当前页面来源、也允许携带凭证后，才会让页面代码读取响应。

## 7. 点击一次登录，Network 里怎么多了个 OPTIONS？

你点一次登录，页面要向另一个端口的 API 发送 JSON。浏览器通常先自动发一条 `OPTIONS`，问后端“允许这个页面用 POST 发 JSON 吗？”这一步叫**预检**。预检通过后，浏览器才发 `POST /api/auth/login`，把账号密码交给后端核验。

看 Network 时，如果预检失败，登录 POST 就没发出去；如果已经看到 POST，点开它的响应就能看登录结果。

## 8. 合上文档，讲给别人听

1. 在登录响应和刷新后的 `/me` 请求里，分别去哪里找 `mini_cms_session`？谁发给谁？
2. 如果登录 POST 返回 401，你先查什么？如果刷新时 `GET /api/auth/me` 返回 401，你会检查请求里的哪个 Cookie？
3. 本地登录出现 OPTIONS、POST 两条记录。哪条在问跨域许可，哪条在核验密码？

<details>
<summary>参考答案</summary>

1. 登录时看 `POST /api/auth/login` 的响应头 `Set-Cookie`，是后端把 `mini_cms_session` 发给浏览器。刷新时看 `GET /api/auth/me` 的请求头 `Cookie`，是浏览器把它带回后端。
2. 登录 POST 返回 401，先核对这次提交的账号和密码。刷新时 `/api/auth/me` 返回 401，先看请求头 `Cookie` 有没有 `mini_cms_session`。如果带了，就查数据库里有没有对应的 Session；查到了，再看它是否已经过期。
3. `OPTIONS` 是浏览器发的预检，用来确认后端是否允许页面发这次跨域请求。预检通过后，浏览器才发登录 `POST`，由后端核验其中的账号和密码。

</details>

继续阅读：[把本地原理带到线上排错](./08-把本地原理带到线上排错.md)。
