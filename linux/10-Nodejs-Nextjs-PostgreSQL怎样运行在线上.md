# 10. 把网站装上发射架：Next.js、Express 与 PostgreSQL 在线上碰头

在浏览器打开 MiniCMS 管理端，看到页面，就能证明数据库正常吗？

先把两次请求分开看。第一次请求页面，Nginx 把它交给 Next.js。页面里的 JavaScript 在浏览器运行后，再向 API 域名发起请求。查询文章时，由 Express 通过 Prisma 读取 PostgreSQL。

## 两个域名怎样把请求送到不同容器

```mermaid
flowchart TD
    B["浏览器"] -->|请求管理页面| W["admin.example.com:443"]
    B -->|页面脚本请求 API| A["api.example.com:443"]
    W --> N["宿主机 Nginx：按域名选上游"]
    A --> N
    N -->|admin 域名| F["宿主机 127.0.0.1:3000"]
    N -->|api 域名| S["宿主机 127.0.0.1:3001"]
    F -->|端口映射| X["Next.js 容器返回页面"]
    S -->|端口映射| E["Express 容器处理 API 请求"]
    E -->|Prisma 查询文章| P["postgres:5432"]
    P --- V["PostgreSQL 数据卷"]
```

页面能打开，只证明取页面的路径可用。如果文章列表加载失败，先看浏览器实际请求的 API 地址、状态码和响应，再查对应的代理与容器日志。

公网只需要 80、443 和受限的管理入口。应用端口和数据库端口留在服务器内部。

---

## 前后端上线时分别怎样启动

开发时的 `dev` 会监听代码变化，方便修改后立即查看结果。当前 Mini CMS 上线使用下面的启动方式：

| 项目 | 上线时怎样运行 |
|---|---|
| Express：`server` | `npm run start` 执行 `tsx src/server.ts`，直接运行 TypeScript 源码，不监听修改 |
| Next.js：`admin-web-antd` | 先用 `npm run build` 生成 `.next`，再用 `npm run start` 启动 Next.js 服务 |

**当前 Express 项目通过 `tsx` 运行，不需要先生成 `dist`；Next.js 则需要先构建。** 第 20 章会补齐对应脚本，并把启动方式记到 README。

20A 将安装依赖、生成 Prisma Client、构建 Next.js 写进 Dockerfile；容器启动时，API 先应用已有数据库迁移，再执行 `start`。Compose 保存启动命令和重启策略，Docker 持续管理容器，退出 SSH 后应用仍然运行。

具体命令见[第 20 章：前后端上线时分别怎样启动](../backend/backend-system-learning/20-从开发环境到线上运行.md#2-前后端上线时分别怎样启动)。

---

## 环境变量：构建时写入还是运行时读取

当前 Express 运行时读取：

- `DATABASE_URL`。
- `PORT`。
- `NODE_ENV`：生产环境设为 `production`，当前项目据此设置 Cookie 的 `Secure`。
- `ADMIN_WEB_ORIGIN`：允许访问管理 API 的管理端来源。

管理端在构建时传入两个浏览器可见的变量：

| 变量 | 用途 |
|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | 浏览器请求 MiniCMS API 的地址 |
| `NEXT_PUBLIC_UPLOAD_URL` | 编辑文章时上传图片的地址 |

这两个值进入浏览器端构建结果。改地址后要重新构建并发布管理端镜像。只改服务器上的 `.env` 或重启旧容器，浏览器代码仍会使用旧值。公开变量里不要放密钥。

想顺着配置文件追踪这两个值怎样进入镜像，可以看[后端 20C：从 Mac 上的代码到服务器上的容器](../backend/backend-system-learning/20C-Docker-Compose部署链路回顾.md#2-从-mac-上的代码到服务器上的容器)。

真实 `.env` 不进入 Git。`.env.example` 只保留字段名和非敏感示例。

---

## 数据库就绪、迁移和 API 启动的顺序

容器处于 `running`，只说明进程已经启动。PostgreSQL 可能还在初始化。MiniCMS 的 `deploy/docker-compose.yml` 用下面的顺序启动 API：

```mermaid
flowchart TD
    P["启动 PostgreSQL 容器"] --> H{"pg_isready 检查通过？"}
    H -->|尚未通过| W["等待重试，持续失败查数据库日志"]
    H -->|healthy| C["启动 API 容器"]
    C --> M["执行 npm run db:migrate:deploy"]
    M --> Q{"迁移命令成功？"}
    Q -->|否| L["本次不启动 Express，查 API 日志"]
    Q -->|是| S["执行 npm run start，启动 Express"]
    S --> T["请求公开文章接口，验证数据库读取"]
```

`depends_on` 中的 `service_healthy` 让 Compose 等数据库通过健康检查。API 容器的启动命令是 `npm run db:migrate:deploy && npm run start`。前半段通过 `prisma migrate deploy` 应用已有迁移，`&&` 表示成功后才继续。没有待执行迁移也可以成功。[Compose 启动顺序](https://docs.docker.com/compose/how-tos/startup-order/)

管理端只依赖 API 容器已启动，没有等待 Express 就绪的健康检查。所以即使三个容器都在运行，也要实际请求接口。

生产环境不使用 `prisma migrate dev` 创建临时迁移。修改结构前先确认备份，迁移成功也不代表业务数据已经验证。

---

## Nginx 怎样把请求交给应用

第 08 章已经讲过[反向代理与 HTTPS](./08-云服务器网络安全组与防火墙.md#一次-https-请求怎样到达-express)。在当前项目中，Nginx 接收公网 80、443 的请求，处理 HTTPS，再按域名选择目标：`admin.example.com` 交给 Next.js，`api.example.com` 交给 Express。

Express 继续负责登录验证、业务处理和数据库读写。排错时可以分别查看 Nginx 的入口日志和 API 容器的应用日志，判断请求在哪一步失败。

---

## 宝塔、Nginx 和 Compose 各管什么

按第 20A 章的部署方式，Compose 用文件和命令启动应用，宝塔提供：

```text
容器状态与日志
Nginx 网站、反向代理和 HTTPS
防火墙
备份任务
```

网站请求实际由 Nginx 接收，宝塔管理配置与证书。新服务器使用 1Panel + OpenResty 时，按第 20B 章操作。项目仍应保留 Dockerfile、Compose、Nginx 配置示例、环境变量示例、迁移和启动命令。换一台 Linux 服务器时，不能只有原面板中的点击记录。

---

## 上线后怎样验证服务、业务和备份

先在服务器内部请求已有的公开文章接口：

```bash
curl -i http://127.0.0.1:3001/api/public/articles
```

返回 `200`，且 JSON 包含 `data`、`pagination`，说明这次请求已由 Express 处理并完成数据库查询。没有已发布文章时，`data` 可以是空数组。这与 20A 的验证方式一致。

你当前工程的 `/api/health` 只返回服务运行状态，没有查询数据库。因此它能检查 API 是否响应，公开文章接口还能检查数据库读取；两者都不能替代登录、保存和重新打开文章的业务验证。

日志至少回答：

- 哪个方法和路径被请求。
- 返回什么状态码。
- 花了多长时间。
- 未知错误在服务器内部是什么。

当前 Mini CMS 的文章、标签、管理员和会话保存在 PostgreSQL 中，使用数据库逻辑备份导出结构和数据；Dockerfile、Compose、示例配置和恢复步骤保存在 Git 与 README 中。

数据卷保存正在使用的数据，备份提供能够恢复的历史副本。按[20A 第 9 步](../backend/backend-system-learning/20A-用宝塔和Docker-Compose部署MiniCMS.md#第-9-步配置数据库备份和恢复验证)完成导出、恢复到测试库、查询文章，再设置每日备份和服务器之外的副本。

---

## 首次部署与更新有什么不同

**首次部署**按[后端 20A](../backend/backend-system-learning/20A-用宝塔和Docker-Compose部署MiniCMS.md)进行：

1. 确认服务器架构、资源和域名。在 Mac 构建两个应用镜像，准备同架构的 PostgreSQL 镜像，验证后通过公网上传阿里云 ACR。
2. 在宝塔上传运行配置。服务器上的 `.env` 使用 ACR 的 VPC 地址，同地域 ECS 通过内网拉取三个镜像。
3. 用 Compose 启动服务。API 按上图执行迁移，随后启动 Express。确认接口能查询数据库，再创建管理员账号。
4. 配置 Nginx 和 HTTPS，从浏览器验证登录、保存和读取。配置数据库备份，做一次恢复测试。

**更新应用**时，先确认变更和数据库兼容性。Mac 构建并上传两个应用的新版本，PostgreSQL 镜像版本单独管理。服务器先备份数据，再更新镜像标签，拉取新镜像。

`docker compose up -d` 会替换需要更新的容器。**新 API 容器启动 → 运行迁移 → 启动 Express**。如果只有管理端被替换，API 容器没有重新启动，就不会因此再执行它的启动命令。最后检查日志、接口和本次修改涉及的业务。

回滚代码不一定能回滚数据库结构。发布前要判断迁移是否向后兼容。

---

## 上线前的口头彩排

不看图，从浏览器开始讲一遍：

```text
HTTPS 请求怎样从 443 到达 Next.js 或 Express？
Express 为什么用 postgres:5432，而不是 localhost？
哪些公开变量必须在 Next.js 构建前确定？
数据库启动、迁移、备份和恢复分别发生什么？
如果页面突然打不开，去哪里看第一条线索？
```

能把这段故事讲顺，进入面板实操后就不会只剩下一串点击；你会知道一套 Web 应用为什么能在线上活着。

## 接下来去哪里完成部署

这套 Linux 路线的完成标准是：你能看懂服务器环境，并能判断一次部署中的文件、用户、进程、端口、容器与网络分别出了什么问题。

真实上线属于 Mini CMS 项目的最终阶段，按这个顺序继续：

1. 阅读[后端第 20 章：从本地到服务器，上线前需要改什么](../backend/backend-system-learning/20-从开发环境到线上运行.md)，补齐启动与迁移脚本，整理项目 README。
2. 使用[后端第 20A 章：用宝塔和 Docker Compose 部署 Mini CMS](../backend/backend-system-learning/20A-用宝塔和Docker-Compose部署MiniCMS.md)，在已有宝塔服务器配置 Compose、Nginx、HTTPS 和备份。以后在新服务器使用 1Panel 时选读 [20B](../backend/backend-system-learning/20B-用1Panel和Docker-Compose部署MiniCMS.md)。
3. 从外部浏览器打开正式域名，完成登录、保存和重新打开文章，再检查公开接口、容器状态与日志。

```text
Linux 00～10
-> 看懂和掌控运行环境

后端 20 / 20A
-> 把已经完成的 Mini CMS 真正部署上去
```

当 HTTPS 页面能打开、文章管理和公开阅读可用、数据库备份也完成一次恢复验证，这趟“从 Mac 出发，去 Linux 里跑一个网站”的旅程才算真正抵达。
