# 09. 打开 Docker 套娃：容器不是一台迷你云服务器

Docker Desktop 图标一点，PostgreSQL 就跑起来了。看起来像是 Mac 直接变出了一个 Linux 小服务器。

打开这只套娃，里面其实藏着不同层：

```text
我已经在用 Linux 了吗？
Docker 容器是不是一台小服务器？
```

先猜一次，再看答案：

```text
Mac 上：macOS -> Docker Desktop 的 Linux 虚拟机 -> 容器
Linux 上：Ubuntu -> Docker Engine -> 容器
```

这一章的第一轮练习回到 Mac，并使用已经熟悉的 Docker Desktop。原因很简单：现在只需要看清 Mac、Docker Desktop 隐藏的 Linux 虚拟机与容器之间谁包着谁，不顺便增加一套会随版本变化的 Docker Engine 安装流程。

先在 Mac 确认：

```bash
docker version
docker compose version
```

等 Mini CMS 进入真实部署阶段，后端第 20A 章会在已有宝塔服务器运行 Docker Compose，第 20B 章再讲新服务器的 1Panel 路线。届时可以在服务器重复本章的 Nginx 实验；容器、镜像和端口映射的含义不会改变，只是少了一层 Docker Desktop 维护的隐藏 Linux 虚拟机。

## 镜像、容器、卷、网络与 Compose

| 对象 | 作用 |
|---|---|
| Image | 创建容器的只读模板 |
| Container | 从镜像启动的隔离进程 |
| Volume | 独立于容器生命周期保存数据 |
| Network | 同一 Compose 网络内的容器可以通过服务名互相通信 |
| Compose | 用一份配置组织多个服务 |

删除容器会一并删除它的可写层。MiniCMS 用命名卷保存数据库文件，另外做备份。

---

## `127.0.0.1:5432:5432` 到底有几个 5432

```yaml
ports:
  - "127.0.0.1:5432:5432"
```

从左到右：

```text
主机监听地址
:
主机端口
:
容器端口
```

这个映射把宿主机入口绑定到 IPv4 回环地址。它约束的是从宿主机端口进入的路径，同一 Compose 网络里的 API 还可以直接连接数据库容器。

```yaml
ports:
  - "5432:5432"
```

通常会监听主机所有网络接口，是否可从公网进入还取决于防火墙和安全组。数据库不应该使用这种方式公开到互联网。

在 Linux 服务器上还要多记一件事：Docker 发布的端口可能绕过部分 UFW 规则。不能因为 UFW 没有放行 5432，就放心写成 `5432:5432`；数据库继续绑定 `127.0.0.1` 或只放进 Compose 内部网络，并同时检查云安全组与 Docker 规则。

---

## 两个容器都说 localhost，指的却不是对方

MiniCMS 的 Compose 配置里，`api` 和 `postgres` 是同一网络里的两个服务。从哪儿发起连接，决定了数据库地址怎么写。

```mermaid
flowchart TD
    H["宿主机上的数据库客户端"] --> L["宿主机 127.0.0.1:5432"]
    L -->|Docker 端口映射| P["PostgreSQL 容器的 5432"]
    A["API 容器中的 Express"] --> N["Compose 网络中的 postgres:5432"]
    N -->|按服务名直接连接| P
```

在 `api` 里，`localhost` 指 API 容器自己。`DATABASE_URL` 中的主机名要写成 `postgres`，例如：

```text
postgresql://user:password@postgres:5432/database
```

试着只改图上的一个数字。如果宿主机映射改成 `127.0.0.1:15432:5432`，宿主机客户端要改用 `15432`。API 仍然连接 `postgres:5432`，因为它没有经过宿主机入口。

---

## Compose 怎样组织三个服务

```text
Next.js 容器
Express 容器
PostgreSQL 容器
```

Compose 可以统一声明：

- Node.js 和 PostgreSQL 镜像版本。
- 环境变量来自哪里。
- 哪些端口只绑定在主机本地。
- PostgreSQL 数据卷。
- 服务依赖和健康检查。
- 重启策略。

面板可以启动和观察 Compose，但项目的运行关系仍然应该保存在 Compose 文件中。

---

## 练习：从 Mac 的 8080 访问容器的 80

```bash
docker run --rm -d --name linux-port-demo -p 127.0.0.1:8080:80 nginx
docker ps
curl http://127.0.0.1:8080
docker logs linux-port-demo
```

数据流：

```text
curl 访问主机 127.0.0.1:8080
-> Docker 转发到容器 80
-> Nginx 返回页面
```

`--rm` 让停止后的练习容器自动删除。

---

## 查看映射，再停止练习容器

```bash
docker ps
docker images
docker volume ls
docker network ls
docker port linux-port-demo
docker stop linux-port-demo
docker ps -a --filter name=linux-port-demo
```

`docker port` 应显示 `80/tcp -> 127.0.0.1:8080`。先核对这条映射，再停止。因为启动时使用了 `--rm`，`docker stop` 后练习容器会被删除，最后一条命令不应该再找到它。

等真实项目目录中已经有 `compose.yaml` 或 `docker-compose.yml`，才在那个目录执行：

```bash
docker compose ps
docker compose logs -f
```

本章没有创建 Compose 文件，所以这两条只负责预告第 10 章和后端部署实操，不属于当前 Nginx 练习。卷可能包含数据库数据，不根据“当前没挂载”就随意清理。

---

## Docker 再能干，也管不到这些事

容器不能替代：

- 云服务器实例。
- 云安全组和主机防火墙。
- 域名和 HTTPS。
- 数据库迁移和备份。
- 宿主机更新和磁盘监控。
- SSH 或其他救援入口。

容器里通常也不运行完整 systemd。容器的长期运行由 Docker 和 Compose 的重启策略管理。

## 套娃拆完以后

现在把这个地址从右往左读一遍：

```text
127.0.0.1:8080:80
```

容器中的 Nginx 监听 80，Docker 把它接到主机 8080，而且只让主机自己从 `127.0.0.1` 进入。

能顺手画出 `macOS → Linux 虚拟机 → 容器`，并让 API 使用 `postgres:5432` 找数据库，这只 Docker 套娃就不再神秘了。

下一站进入[第 10 章](./10-Nodejs-Nextjs-PostgreSQL怎样运行在线上.md)，把容器、反向代理、环境变量、迁移和备份拼成一张真正能指导部署的总装图。

## 路边资料

- [Docker：发布端口](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/)
- [Docker：多容器应用](https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/)
- [Docker Engine 与防火墙注意事项](https://docs.docker.com/engine/install/ubuntu/#firewall-limitations)
