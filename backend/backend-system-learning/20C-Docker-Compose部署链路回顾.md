# 20C. Docker Compose 部署链路回顾

本地开发 Mini CMS 时，你在 Mac 的两个终端里分别用 `npm run dev` 启动管理端和 API，根目录的 `compose.yaml` 只负责启动 PostgreSQL。到了[第 20A 章](./20A-用宝塔和Docker-Compose部署MiniCMS.md)，管理端和 API 也各自做成了镜像。服务器拿到镜像，就有了运行应用所需的 Node.js、依赖和程序文件。

## 1. 原来手动做的事，放进了哪些文件

假设要在一台刚准备好的 Linux 机器上运行 API，你会先准备 Node.js，把后端文件放好，安装依赖，生成 Prisma Client，最后启动 Express。Docker 把这件事分成两个时间点：**在 Mac 上构建时，先把运行环境和程序文件做成镜像；在服务器上启动容器时，再运行镜像里的程序。**

下面按执行顺序读 `server/Dockerfile`。可以想象自己正在准备镜像里的 `/app` 目录，左手边是 Mac 上的 `server/`，右手边是即将交付的文件。

```dockerfile
# ① 选一个已装好 Node.js 24 和 npm 的 Linux 基础镜像。
FROM node:24-bookworm-slim
# 更新软件包索引，安装 Prisma 工具需要的 OpenSSL，最后清理下载的索引。
RUN apt-get update \
    && apt-get install -y --no-install-recommends openssl \
    && rm -rf /var/lib/apt/lists/*

# ② 在镜像里把 /app 设为工作目录。如果目录还不存在，Docker 会创建它。
# 接下来 RUN 命令都在 /app 下执行，COPY 的目标写 ./ 就表示放进 /app/。
WORKDIR /app

# ③ 把 Mac 上 server/ 里的依赖清单和锁文件复制到镜像的 /app/。
COPY package.json package-lock.json ./
# 按锁文件把依赖装到 /app/node_modules/。--include=dev 会一并装上 Prisma CLI、TypeScript 和 tsx。
RUN npm ci --include=dev

# ④ COPY 左边从 Mac 的 server/ 取文件，右边是镜像内的目标位置。
# 第一行把 server/prisma/ 复制到 /app/prisma/，模型文件和迁移文件都会随镜像交付。
COPY prisma ./prisma
COPY prisma.config.ts tsconfig.json ./
COPY src ./src
COPY scripts ./scripts

# ⑤ db:generate 读取 /app/prisma/schema.prisma，把后端查询文章等数据要用的 Prisma Client
# 生成到 /app/src/generated/prisma/。命令前的 DATABASE_URL 只供这次生成时加载配置使用。
RUN DATABASE_URL=postgresql://build:build@postgres:5432/build npm run db:generate
# 接着检查后端 TypeScript 代码，包括它对刚生成的 Client 的调用。--noEmit 表示只检查，不输出 JS 文件。
RUN npx tsc --noEmit

# ⑥ 设置容器运行时的默认值：使用生产环境，API 监听 3001 端口。
ENV NODE_ENV=production
ENV PORT=3001
# 标明容器使用 3001 端口。宿主机怎样访问这个端口，由 Compose 的 ports 配置决定。
EXPOSE 3001

# ⑦ 把 npm run start 记为默认启动命令，留到容器启动时执行。
# 它会调用 /app/package.json 里的 start 脚本，用 tsx 运行 src/server.ts，启动 Express。
CMD ["npm", "run", "start"]
```

`COPY` 从构建目录取文件，`RUN` 在镜像的构建环境里执行命令。因此 `node_modules` 是在 Linux 环境里安装的。旁边的 `server/.dockerignore` 排除了 Mac 自己的 `node_modules` 和 `.env` 等文件。`EXPOSE 3001` 只标明容器端口，第 3 节的 Compose 配置才把它接到服务器端口。

**第 ⑤ 步为什么在命令前写一个数据库地址？** 去掉 Dockerfile 指令 `RUN` 后，剩下的就是一条 shell 命令，读作“临时设一个变量，然后带着这个值执行右边的命令”。

```text
DATABASE_URL=postgresql://build:build@postgres:5432/build     npm run db:generate
└─ 仅给右边这个命令及其子进程使用的环境变量                    └─ package.json 中的 prisma generate
```

地址按 `用户名:密码@主机:端口/库名` 排列。这里的 `build` 是示例用户名、密码和库名。加载 `prisma.config.ts` 时，Prisma 可以读到这个临时值。**生成客户端只需要模型定义，这时 PostgreSQL 可以还没启动。**

以“后台要查询文章列表”为例，看看 `npm run db:generate` 为它准备了什么：

1. **读模型。** 第 ④ 步的 `COPY prisma ./prisma` 已经把 Mac 上的 `server/prisma/schema.prisma` 复制到镜像里的 `/app/prisma/schema.prisma`。`prisma generate` 打开这份文件，就能读到 `model Article`，知道文章有 `title`、`slug` 等字段。
2. **生成后端要用的 TypeScript 文件。** 同一份 schema 写了 `output = "../src/generated/prisma"`。从 schema 所在的 `/app/prisma/` 往上一级到 `/app/`，再进入 `src/generated/prisma/`，就是生成位置。其中的 `client.ts` 导出 `PrismaClient`，供后端创建数据库客户端。
3. **上线后用这份代码查文章。** API 容器启动时，`src/db/client.ts` 导入生成的 `PrismaClient`，用 Compose 传入的正式 `DATABASE_URL` 配置连接，创建 `prisma` 对象。等文章列表请求到达，后端才调用 `prisma.article.findMany(...)` 向 PostgreSQL 查询文章。

管理端在自己的 `admin-web-antd/Dockerfile` 里按类似顺序准备 Node.js 和依赖，接着用 `RUN npm run build` 生成 `.next/`。到这里，两个应用各有一份制作说明。下一步要告诉 Docker 去哪里找它们、成品叫什么，这才用到 `deploy/` 下的两份 Compose 文件。

## 2. 从 Mac 上的代码，到服务器上的容器

### 在 Mac 上，这条构建命令怎样找到两个 Dockerfile？

在 `mini-cms` 根目录执行。每行末尾的 `\` 只是换行续写，四行合起来是一条命令。先读最后一行：`build` 是动作，`api` 和 `admin_web_antd` 是要构建的两个服务名。前面三个选项告诉 Compose 从哪里取值、读哪些配置。

```bash
docker compose --env-file deploy/.env \
  -f deploy/docker-compose.yml \
  -f deploy/docker-compose.build.yml \
  build api admin_web_antd
```

```mermaid
flowchart TD
    E["--env-file deploy/.env<br/>提供镜像前缀、版本、前端地址等值"]
    Y["第一个 -f：docker-compose.yml<br/>image 给成品命名，platform 指定 linux/amd64"]
    B["第二个 -f：docker-compose.build.yml<br/>build.context 给出代码目录，args 提供构建参数"]
    E -->|"填入配置里的变量"| Y
    E -->|"填入管理端的 args"| B
    Y --> M["Compose 按相同服务名合并配置"]
    B --> M
    M -->|"build api"| A["代码目录 ../server<br/>按 server/Dockerfile 制作镜像"]
    M -->|"build admin_web_antd"| W["代码目录 ../admin-web-antd<br/>按 admin-web-antd/Dockerfile 制作镜像"]
    A --> AI["API 镜像 · mini-cms-api:v1"]
    W --> WI["管理端镜像 · mini-cms-admin:v1"]
```

这两份文件在构建时会合成一份配置，拆开是为了让 Mac 试跑和服务器上线共用 `docker-compose.yml`，只有从源码制作镜像时才需要额外读取 `docker-compose.build.yml`。

例如 `api` 的 `image` 写的是 `${IMAGE_PREFIX}/mini-cms-api:${IMAGE_TAG}`。如果 `IMAGE_TAG=v1`，成品名称就以 `mini-cms-api:v1` 结尾，前面还带着自己的仓库地址。`build.context` 指定构建镜像时从哪个项目目录取文件：API 用 `server/`，管理端用 `admin-web-antd/`，各用自己的项目根目录。

### 管理端的 API 地址在哪一步确定？

假设 Mac 上的 `deploy/.env` 写了 `NEXT_PUBLIC_API_BASE_URL=https://api.example.com`。沿着这一个值看，每个文件只做一步：

| 位置 | 这一行做了什么 |
|---|---|
| `docker-compose.build.yml` 的 `build.args` | Compose 把 `${NEXT_PUBLIC_API_BASE_URL}` 换成具体网址，作为管理端的构建参数传给 Docker。 |
| `admin-web-antd/Dockerfile` 的 `ARG NEXT_PUBLIC_API_BASE_URL` 和紧接的 `ENV` | `ARG` 接收刚传进来的值，`ENV` 让后面的构建命令能用这个名字读到它。 |
| 同一 Dockerfile 的 `RUN npm run build` | `next build` 把前端请求代码里对 `process.env.NEXT_PUBLIC_API_BASE_URL` 的引用换成这个网址。以后浏览器下载这份代码，就会向这个网址请求文章。 |

因此，如果 API 换了域名，要在 Mac 改值，重新构建并部署管理端镜像。`NEXT_PUBLIC_UPLOAD_URL` 也在这一步确定。本地开发时 Next.js 读取的 `admin-web-antd/.env.local` 已被该应用的 `.dockerignore` 排除。

### 镜像怎样交给服务器，数据库地址又从哪里来？

首次上线时，Mac 另外准备同架构的 PostgreSQL 18 官方镜像，给它加上 ACR 仓库标签。三个镜像试跑通过后，交付分两条线：

```text
程序：Mac 上的三个镜像 → push 到阿里云镜像仓库 ACR → 云服务器 ECS 通过内网 pull
配置：把运行用的 docker-compose.yml 和服务器自己的 .env 放进 /opt/mini-cms/deploy/
```

在服务器的 `/opt/mini-cms` 目录执行：

```bash
docker compose --env-file deploy/.env -f deploy/docker-compose.yml pull
docker compose --env-file deploy/.env -f deploy/docker-compose.yml up -d
```

`pull` 按服务器这份 `.env` 里的仓库前缀和版本下载镜像。`up -d` 才用镜像创建或更新容器，让服务在后台运行。这里用到的数据库地址来自运行配置中的这一行：

```yaml
# deploy/docker-compose.yml 节选
services:
  api:
    environment:
      DATABASE_URL: ${DATABASE_URL}
```

从右往左读：右边的 `${DATABASE_URL}` 由 Compose 用服务器 `deploy/.env` 中的连接串填好；左边的 `DATABASE_URL` 是传进 API 容器的变量名。容器里的迁移命令和后端 `src/db/client.ts` 都通过这个名字读取正式地址。要把 API 改连到另一个已准备好的数据库，只需在服务器更新这个值，再用上面的 `up -d` 重建受影响的 API 容器。前端地址在 **Mac 生成浏览器代码**时已经写入，数据库地址在**服务器创建 API 容器**时才传入，这就是两种修改生效方式不同的原因。

### API 启动时，为什么先执行迁移？

第 1 节里的 `CMD ["npm", "run", "start"]` 给 API 镜像留了一个默认命令。上线还需要保证表结构是新版程序需要的样子，所以 `docker-compose.yml` 在 `api` 服务下写了 `command`，**用下面整条命令替换镜像的默认命令**：

```yaml
# deploy/docker-compose.yml 节选
services:
  api:
    depends_on:
      postgres:
        condition: service_healthy
    command: ["sh", "-c", "npm run db:migrate:deploy && npm run start"]
```

1. `api` 下的 `depends_on` 表示 API 启动前要等 `postgres`。等到什么时候？同一文件里，`postgres` 服务用 `healthcheck` 运行 `pg_isready`，检查数据库能否接受连接。检查通过后，`service_healthy` 这个条件就满足了，Compose 才启动 API。
2. API 容器启动后，`sh -c` 让 shell 执行引号里的命令。左半句调用 `prisma migrate deploy`，使用刚传入的正式地址连接数据库，应用 `/app/prisma/migrations/` 中尚未执行的迁移。这些文件早在第 1 节就由 `COPY prisma ./prisma` 放进了镜像。
3. `&&` 表示左半句成功才运行右半句。`npm run start` 最终执行 `tsx src/server.ts`，Express 开始监听 3001。若迁移失败，这次启动就停在迁移这一步。

管理端的 Compose 服务没有填写 `command`，因此使用其 Dockerfile 的 `CMD ["npm", "run", "start", "--", "-H", "0.0.0.0"]`，由 Next.js 提供已经构建好的页面。

## 3. 请求怎样找到容器里的程序

假设你已经登录管理后台，现在打开文章列表。浏览器先从 `admin.example.com` 取得页面，页面里的代码再向 `https://api.example.com/api/articles` 请求数据。两个域名都解析到同一台 ECS；宝塔里配置的 Nginx 根据域名选择转发目标。

```mermaid
flowchart TD
    B["你的浏览器"]
    subgraph ECS["云服务器 ECS"]
        N["宿主机上的 Nginx"]
        H["宿主机 127.0.0.1:3001"]
        subgraph NET["Compose 网络"]
            A["api 容器 · Express 监听 3001"]
            P["postgres 容器 · PostgreSQL 监听 5432"]
            W["admin_web_antd 容器 · Next.js 监听 3000"]
        end
        N -->|"admin 域名，经本机 3000 端口映射"| W
        N -->|"api 域名，转发 HTTP"| H
        H -->|"Docker 端口映射"| A
        A -->|"数据库连接：postgres:5432"| P
    end
    B -->|"HTTPS：先取页面，再请求文章"| N
```

**第一段，Nginx 怎么把文章请求交给 Express？** Nginx 装在云服务器上，Express 运行在 API 容器里。`docker-compose.yml` 在 `api` 服务下配置了端口映射：

```yaml
ports:
  - "127.0.0.1:3001:3001"
```

前两段合起来是 `127.0.0.1:3001`，即宿主机的回环地址和端口。这正是宝塔里给 Nginx 填的转发目标 `http://127.0.0.1:3001`。最后一个 `3001` 是 API 容器内 Express 监听的端口。Nginx 把请求发到宿主机的 3001，Docker 再转到容器的 3001，Express 就收到了 `GET /api/articles`。

**第二段，Express 怎么查到数据库？** Express 需要另外建立一条数据库连接。`DATABASE_URL` 中 `@` 后面的 `postgres:5432` 就是目的地：`postgres` 对应 Compose 里的服务名，Docker 在这组容器共用的网络中把它解析为数据库容器的地址；`5432` 是 PostgreSQL 在那个容器里监听的端口。这段连接直接从 API 容器到数据库容器。

可以把 `localhost`（本机回环地址，IPv4 通常是 `127.0.0.1`）读成“我自己这里”。在宿主机上访问 `127.0.0.1:3001`，能找到 Docker 发布的 API 端口。若在 **API 容器**的数据库连接串里写 `localhost:5432`，它会在 **API 容器自己**的 5432 端口找 PostgreSQL；数据库实际住在隔壁的 `postgres` 容器，这就是连接串里要写服务名的原因。

## 4. 发布新版时，程序和数据分别怎样变化

假设这次更新了文章编辑器。Mac 把 `IMAGE_TAG` 改成 `v2`，构建并上传共用这个标签的 API 和管理端镜像。服务器完成备份后改用 `v2`，先 `pull` 下载镜像，此时用户访问的仍是原来的容器。执行 `up -d` 后，Compose 才用新版镜像更新应用容器。完整操作见 [20A 第 10 步](./20A-用宝塔和Docker-Compose部署MiniCMS.md#第-10-步以后怎样更新)。

刷新后台，能看到新版编辑器，也能打开原来的文章。编辑器代码来自管理端镜像，文章记录由 PostgreSQL 写入服务器的 `postgres_data` 数据卷。这个卷挂载在数据库容器的 `/var/lib/postgresql`，更新两个应用时会继续使用。Mac 试跑用的是本机的卷，所以在 Mac 写的测试文章也只留在本机。
