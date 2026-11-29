# 20C. Docker Compose 部署链路回顾

本地开发 Mini CMS 时，你在 Mac 的两个终端里分别用 `npm run dev` 启动管理端和 API，根目录的 `compose.yaml` 只负责启动 PostgreSQL。到了[第 20A 章](./20A-用宝塔和Docker-Compose部署MiniCMS.md)，管理端和 API 也各自做成了镜像。服务器拿到镜像，就有了运行应用所需的 Node.js、依赖和程序文件。

## 1. 原来手动做的事，放进了哪些文件

先按目录认文件。**一个应用怎样做成镜像，去应用目录看；三个服务怎样一起运行，去 `deploy/` 看。**

| 去哪里看 | 在 Mini CMS 里负责什么 |
|---|---|
| `server/Dockerfile` | 从 Node.js 镜像开始，安装依赖，复制后端代码和 Prisma 文件，生成 Prisma Client，执行 `tsc --noEmit` 检查类型。启动时由 `tsx` 运行 `src/server.ts`。 |
| `admin-web-antd/Dockerfile` | 安装依赖，复制前端代码，执行 `next build` 生成 `.next/`。容器启动时用 `next start` 提供页面。 |
| 两个应用目录里的 `.dockerignore` | 从各自的构建输入中排除 Mac 上的 `node_modules`、本地环境文件等。镜像里的依赖由 Dockerfile 中的 `npm ci` 安装。 |
| `deploy/docker-compose.yml` | 列出三个服务各用哪个镜像、怎样启动、开放哪些本机端口，以及数据库文件存在哪里。Mac 试跑和服务器上线都用它。 |
| `deploy/docker-compose.build.yml` | 为两个应用补上构建信息，包括去哪个目录找 Dockerfile，以及管理端构建时要用哪些地址。 |
| `deploy/.env` | 参照 `deploy/.env.example` 填入镜像版本、数据库连接地址等值，供 Compose 替换配置里的 `${变量名}`。Mac 和服务器各用自己的一份。 |

读 Dockerfile 时可以抓住两个动词。比如管理端的 `RUN npm run build` 在**制作镜像时**执行一次，把构建结果留在镜像里。`CMD` 记录默认启动命令，等**容器启动时**才执行。同一份管理端镜像可以先在 Mac 试跑，再到服务器启动，两次都使用已经生成的页面代码。

## 2. 从 Mac 上的代码，到服务器上的容器

首次上线时，镜像经过阿里云镜像仓库（ACR）交付，运行配置单独放到云服务器（ECS）。两条线在服务器启动容器时汇合。

```mermaid
flowchart TD
    A["Mac：用两个 Dockerfile 构建 API 和管理端镜像"] --> C["在 Mac 用三个镜像试跑"]
    B["Mac：下载 PostgreSQL 18 官方镜像并打上 ACR 标签"] --> C
    C -->|"公网 push"| R["ACR 镜像仓库"]
    R -->|"ECS 通过 VPC 内网 pull"| I["服务器上的三个镜像"]
    F["上传运行用的 docker-compose.yml<br/>准备服务器的 deploy/.env"] --> U["ECS：docker compose up -d"]
    I --> U
    U --> S["管理端、API 和 PostgreSQL 容器运行"]
```

**① 在 Mac 制作镜像**

在 `mini-cms` 根目录执行构建时，一条命令里会看到两个 `-f`：

```bash
docker compose --env-file deploy/.env \
  -f deploy/docker-compose.yml \
  -f deploy/docker-compose.build.yml \
  build api admin_web_antd
```

沿着一个服务名 `api` 就能读懂这条命令。第一份文件的 `api.image` 给出成品名称，例如以 `mini-cms-api:v1` 结尾。第二份文件为同一个 `api` 补上 `build.context: ../server`，让 Docker 到 `deploy/` 的上一级找到 `server/`，以它为构建目录。Compose 合并两处配置，Docker 按 `server/Dockerfile` 制作镜像并用指定名称标记它。管理端同理。两个应用都按本项目 ECS 的 `linux/amd64` 架构构建。

**② 把镜像和运行配置交给服务器**

Mac 试跑通过后，把三个镜像推到 ACR。服务器上的 `/opt/mini-cms/deploy/` 只需放运行用的 `docker-compose.yml` 和服务器自己的 `.env`。服务器用其中的 `IMAGE_PREFIX` 从同一个 ACR 仓库的 VPC 入口拉取镜像。应用代码已经在镜像里，服务器可以直接从拉取这一步开始。

**③ 在服务器启动容器**

在服务器的 `/opt/mini-cms` 目录执行：

```bash
docker compose --env-file deploy/.env -f deploy/docker-compose.yml pull
docker compose --env-file deploy/.env -f deploy/docker-compose.yml up -d
```

`pull` 把镜像下载到服务器。`up -d` 根据运行配置创建或更新容器，让服务在后台运行。PostgreSQL 通过健康检查后，API 容器按 Compose 的 `command` 执行 `npm run db:migrate:deploy && npm run start`。这样镜像里的迁移文件会先应用到服务器数据库，成功后才启动 Express。管理端沿用自己 Dockerfile 中的默认启动命令。

**同样写在 `deploy/.env`，为什么改前端地址要重新打包，改数据库地址却可以在服务器上生效？** 开发时，后端读 `server/.env`，前端读 `admin-web-antd/.env.local`。部署时，命令里的 `--env-file deploy/.env` 让 Compose 读另一份文件。可以把它想成一张填好的表单。沿着变量名看配置的哪一栏引用了它，就知道谁会拿到这个值。

| 变量 | 谁在什么时候取值 | 改值后怎样生效 |
|---|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Mac 的 Compose 通过 `build.args` 传给管理端 Dockerfile 的 `ARG`，再由 `ENV` 交给 `next build`。API 地址像印在说明书上的网址，已经写进发给浏览器的代码。`NEXT_PUBLIC_UPLOAD_URL` 同理。 | 在 Mac 改值，重新构建并部署管理端镜像。 |
| `DATABASE_URL` | 创建 API 容器时，Compose 通过 `api.environment` 把连接地址交给容器里的程序。服务器这一栏填的是正式库的连接地址。 | 修改服务器的值，再执行 `up -d`，让 Compose 按新配置重建 API 容器。 |
| `IMAGE_TAG` | Compose 把它填进两个应用的 `image` 字段。Mac 构建时用它给镜像标版本，ECS 拉取时用它选版本。 | Mac 发布新版本后，服务器改到对应标签，执行 `pull`、`up -d`。 |

所以，浏览器还在访问旧 API 地址时，应回看 **Mac 构建管理端时取的值**；线上 API 要连接哪个数据库，则看**服务器创建 API 容器时传入的值**。

## 3. 请求怎样找到容器里的程序

两个域名通过 DNS 指向同一台 ECS 的公网 IP。你在宝塔里给两个站点配置了 HTTPS 和反向代理。浏览器来访时，服务器上的 Nginx 接收请求，按域名选择本机端口，Docker 再按 `ports` 把请求送进容器。

```text
拿页面：浏览器 → admin 域名 → Nginx → 127.0.0.1:3000 → 管理端容器 → 返回页面
拿数据：浏览器里的页面 → api 域名 → Nginx → 127.0.0.1:3001 → API 容器 → postgres:5432 查询文章
```

理解这两个地址，先问“谁在连接”。Nginx 运行在 ECS 上，`127.0.0.1:3001` 指 ECS 自己的 3001 端口。Express 运行在 API 容器里，从那里访问 `localhost` 只会回到 API 容器自己，所以 `DATABASE_URL` 用 Compose 网络里的服务名 `postgres` 找数据库。

## 4. 发布新版时，程序和数据分别怎样变化

假设这次更新了文章编辑器。Mac 把 `IMAGE_TAG` 改成 `v2`，构建并上传共用这个标签的 API 和管理端镜像。服务器完成备份后改用 `v2`，先 `pull` 下载镜像，此时用户访问的仍是原来的容器。执行 `up -d` 后，Compose 才用新版镜像更新应用容器。完整操作见 [20A 第 10 步](./20A-用宝塔和Docker-Compose部署MiniCMS.md#第-10-步以后怎样更新)。

刷新后台，能看到新版编辑器，也能打开原来的文章。编辑器代码来自管理端镜像，文章记录由 PostgreSQL 写入服务器的 `postgres_data` 数据卷。这个卷挂载在数据库容器的 `/var/lib/postgresql`，更新两个应用时会继续使用。Mac 试跑用的是本机的卷，所以在 Mac 写的测试文章也只留在本机。
