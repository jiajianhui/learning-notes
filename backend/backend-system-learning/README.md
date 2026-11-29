# 现代后端体系与学习方法

## 这套文档解决什么问题

这不是 Express API 手册，也不是只有项目任务的操作清单。它用一条连续的文章管理主线讲后端知识，最终落地项目是独立仓库 `mini-cms`。

第一次阅读先打开 [00-阅读导引和最小实战主线.md](./00-阅读导引和最小实战主线.md)。第 00 章只提前说明数据库和 ORM 这条线里的几个新概念，不重复科普 Next.js、Express 和 CRUD。

它要帮助你建立一条连续的后端主线：

```text
浏览器怎样发出请求
-> Node.js 和 Express 怎样接住请求
-> 后端怎样校验和处理数据
-> SQL 怎样读写关系型数据库
-> 登录、测试和部署怎样让接口可以长期使用
```

整套学习只有一条项目主线，demo 和 Mini CMS 分别承担不同阶段的学习任务：

| 对象 | 作用 | 完成标志 |
|---|---|---|
| 第 09 章 CRUD demo | 跟着文档第一次集中练习 Docker、PostgreSQL、Prisma 和单表 CRUD | 能跑通 CRUD，并能用 09A 复述 Prisma 主线 |
| `mini-cms` | 先用 Ant Design 后台完成写作与公开阅读，再学习 shadcn/ui 并列后台 | 最终两套后台都能完成核心管理链路，个人网站能读取和展示正式文章 |
| 本目录的学习文档 | 讲清通用知识，并指导修改 Mini CMS | 不保存项目最终运行代码 |

第 09 章 demo 和 `mini-cms` 不是两个并行发展的项目：前者完成第一次集中练习，后者沿着同一条主线继续完善。`mini-cms` 内部的 `admin-web-antd` 与 `admin-web-shadcn` 才是两个并列交付的前端项目。第 10 章负责总结 demo 已经完成的实操、它还存在的问题，以及 Mini CMS 如何继续解决这些问题：

- [10-MiniCMS 项目总览](./10-MiniCMS项目总览.md)

---

## 先记住这一条请求链路

```text
浏览器发出 HTTP 请求
-> Node.js 运行 Express 服务器
-> Express 匹配路由和中间件
-> 后端校验输入并执行业务规则
-> 数据库访问层把代码操作转换成 SQL 并发送
-> PostgreSQL 执行 SQL，查询或修改数据
-> Express 返回状态码和 JSON
-> 前端根据结果更新页面
```

后面的章节分别解释这条链路中的某一段。

---

## 后端知识地图

```text
运行环境
Node.js / npm / module / environment

网络和接口
HTTP / method / URL / headers / body / status code

Web 框架
Express / route / middleware / request / response

接口可靠性
异步 / 错误处理 / API contract / 参数校验

关系型数据库第一轮
表结构 / 数据类型 / 约束 / SQL CRUD

数据库接入
Docker / PostgreSQL / Prisma 7 / pg adapter / migration

多表扩展
外键 / 中间表 / JOIN / 事务

项目组织
route / controller / service / repository / config

身份与安全
密码哈希 / Cookie / 认证 / 授权 / CORS / CSRF

产品和工程
Next.js 管理页面 / 测试 / 部署 / 日志 / 排错
```

这些不是互相独立的术语，而是一次请求从页面进入数据库，再返回页面时经过的不同职责。

---

## 推荐阅读顺序

### 第一部分：看懂服务器怎样接住请求

```text
00 阅读导引和请求主线
01 页面、服务器和数据库
02 Node.js 运行环境
03 HTTP 请求和响应
04 Express 路由和中间件
```

读完后应该能解释：

```text
Node.js、Express 和 HTTP 分别负责什么？
req 从哪里读取输入？
res 怎样返回状态码和 JSON？
中间件为什么需要 next？
```

### 第二部分：把接口的成功和失败说清楚

```text
05 异步流程和错误处理
06 API 设计和参数校验
```

读完后应该能区分：

```text
Promise 和真正查询结果
业务错误和未知系统错误
字段格式检查和产品规则检查
TypeScript 类型和运行时校验
```

### 第三部分：跑通单表 CRUD

```text
07 表结构、数据类型和约束
08 SQL CRUD（第一遍只读第 1～5 节）
09 Docker、PostgreSQL、TablePro、Prisma 7 和单表 CRUD
09A Prisma 从初始化到可用：一条线看懂
```

这是 PostgreSQL 入门的优先主线：

```text
先设计一张 articles 表
-> 读懂 INSERT / SELECT / UPDATE / DELETE 的最小 SQL
-> 用 Docker 启动 PostgreSQL
-> 用 Prisma Schema 和 Migrate 建立 articles 表
-> 用 TablePro 查看表，亲手执行一轮 CRUD SQL
-> 再用 Prisma Client 完成项目 CRUD
```

第 08 章负责读懂最小 SQL。第 09 章先启动 PostgreSQL 并建表，再用 TablePro 亲手执行一轮 SQL，然后才使用 Prisma Client 完成项目 CRUD。第 09A 章从目录角度收口 Prisma 的初始化、迁移、Client 生成和业务代码接入过程，适合完成练习后快速复习。

第一轮只要求单表 CRUD。多表关系不是 PostgreSQL 的入门前提，不要因为还不会 `JOIN`（把多张表中有关的数据组合起来查询）和事务（让多步修改一起成功或失败）而停下项目。

第 09 章的 demo 是一次阶段性跟练。读完 09A 后接着阅读第 10 章，先看清 demo 已经完成什么、还存在哪些问题，再了解 Mini CMS 的项目全貌和阶段 1～8。阶段 1～2 完成后，从阶段 3 起只持续完善 Mini CMS。

### 第四部分：按照 Mini CMS 阶段继续学习

```text
阶段 1：先启动 Express
阶段 2：接入 Docker、Prisma 7 和 PostgreSQL，完成基础文章 CRUD
阶段 3：阅读 11 请求校验、11A 错误处理拆解、12 项目结构
阶段 4：阅读 13 前后端衔接和 fetch，用 14 完成 admin-web-antd 跟练，再用 14A、14B 依次复习完整 CRUD 和语言机制
阶段 5：回看 06 API 设计、08 筛选分页，阅读 15 多表关系和事务，用 15A 复习关系维护，按 16 完成页面联调，再用 16A 梳理数据流，按 16B 完善普通 Ant Design 的 UI、16C 用 ProComponents 简化后台
阶段 6：阅读 17 登录与安全、17A 登录实操
阶段 7：阅读 18 测试分层、18A 接口测试实操
阶段 8：先用 19 完成富文本写作、公开内容、文章排版和预览，再用 20 理解上线时的启动、配置和迁移，20A 在已有宝塔服务器完成部署；20B 留到新服务器使用 1Panel 时选读
```

阶段 7 完成后，可以直接用已有 Ant Design 后台进入第 19 章，不以 shadcn/ui 完成为前提。当前按 `19 → 20 → 20A` 完成写作与上线；想继续改进写作交互时，在 19 之后增加 [19A-提升写作体验](./19A-提升写作体验.md)。第二套后台按第六部分后续学习；第 19 章第 6 节留到实现 shadcn/ui 文章表单时接入。

`13A` 是 Next.js 架构对比选读，完成第一轮文章 CRUD 后再看，不影响任何实操阶段。

第 11 章读到 `AppError` 和错误中间件时，先用 [11A-错误处理中间件拆解](./11A-错误处理中间件怎样接住不同错误.md) 建立“产生错误、传递错误、翻译错误”的主线，再回到第 11 章完成实现。

第 14 章先从头到尾完成 Ant Design 管理后台，不在跟练中途切换章节。完成页面和联调后，先阅读 [14A-从页面操作到数据库：一条线看懂管理后台 CRUD](./14A-从页面操作到数据库-一条线看懂管理后台CRUD.md)，从页面操作一路追到 PostgreSQL，并沿成功数据或错误返回页面；再用 [14B-管理后台里的 TypeScript、Promise 和 React 状态](./14B-管理后台里的TypeScript-Promise和React状态.md) 集中复习泛型、Swift 与 TypeScript 的类型差异、异步返回和状态快照。

完成第 15 章后，阅读 [15A-从单表 CRUD 到关系维护](./15A-从单表CRUD到关系维护.md)，串起 Article、Tag、ArticleTag 在创建、更新和返回数据时分别承担什么。随后按 [16-标签管理与页面联调](./16-标签管理与页面联调.md) 完成标签接口、管理页面和种子数据，再用 [16A-从表单到数据库再回到页面](./16A-从表单到数据库再回到页面.md) 梳理值、类型和字段在前后端之间的变化。第 15、16 章完成阶段 5 的业务链路；15A、16A 分别是两章的配套巩固，不增加新的实操任务。

读完 16A，按 [16B-用 Ant Design 完善后台 UI](./16B-用AntDesign完善后台UI.md) 理解布局、主题、组件组合与状态反馈，自主还原目标页面并记录关键选择。再按 [16C-用 ProComponents 简化管理后台](./16C-用ProComponents简化管理后台.md) 在同一个 `admin-web-antd` 中改造列表、表单和布局，保持相同的 UI 目标，完成后回到[第 10 章](./10-MiniCMS项目总览.md)验收阶段 5。普通组件版通过 Git 保留，后续登录、测试和部署沿用改造后的工程，不新增第三套后台。

两章新增的动手收口：

- [17A-管理员登录实操](./17A-管理员登录实操-用Session和Cookie保护写接口.md)：把密码哈希、数据库 Session、HttpOnly Cookie 和认证中间件连起来。
- [18A-接口测试实操](./18A-接口测试实操-用Vitest和Supertest验证API.md)：用独立测试数据库、Vitest 和 Supertest 验证核心 API。

这样每次只补当前功能需要的知识。项目逐步完成后，应该能把一条文章请求追踪成：

```text
页面操作
-> HTTP API
-> route / controller / service / repository
-> Prisma Client
-> PostgreSQL 执行 SQL
-> 当前阶段的业务和错误处理
-> 页面反馈
-> 自动化测试
```

### 第五部分：按需回看的辅助章节

```text
21 如何阅读一个后端项目
22 开始实践后怎样排错
23 数据库与 ORM 术语速查
24 练习题
```

第 19、20、20A 章共同完成 Mini CMS 必做阶段 8；第 21～24 章用于阅读、排错和复习，不要求第一次连续背完。

### 第六部分：完成 shadcn/ui 并列后台项目

```text
25 shadcn/ui 为什么不是传统组件库
26 用 Axios 建立后台骨架并复用登录 API
27 用 TanStack Table 完成文章列表
27A 从数据到表格实例
28 用 React Hook Form 和 Zod 完成文章表单
28A 表单状态和两次 Zod 校验
29 独立完成标签管理并比较两套后台
```

阅读顺序：

```text
25 -> 26 -> 27 -> 27A -> 28 -> 28A -> 29
```

Ant Design 和 shadcn/ui 是 Mini CMS 中两个并列的前端项目，两套都要掌握。实现顺序先 Ant Design、再 shadcn/ui，是为了先稳定 API contract，再把注意力集中到第二套 UI 组合方式，不代表项目有主次。

这一部分可以放在 Ant Design 写作能力与首次上线完成后。第 26、27 章先接登录和列表；开始第 28 章前确认第 19 章的 JSON 正文已能保存。第 28 章从创建第一篇草稿起复用这个编辑器和 API。

请求工具也按同一条渐进路线练习：第 13 章认识原生 `fetch`，Ant Design 项目用它完成 CRUD；shadcn/ui 项目再用 Axios 请求同一套 API。这个组合只服务于学习，不代表 Ant Design 必须用 `fetch`，或 shadcn/ui 必须用 Axios。

`admin-web-antd` 和 `admin-web-shadcn` 继续使用同一个 Express API 和 PostgreSQL。第 29 章用相同功能比较 Ant Design + ProComponents 与 shadcn/ui 组合方案。

shadcn/ui 使用了更多章节，是因为 TanStack Table、React Hook Form 等新概念需要分别解释，不代表学习重心高于 Ant Design。

### 第七部分：完成文章写作与排版，再上线

```text
18A 现有 Ant Design 后台与 API 已可用
-> 19 第 1～5、7 节：文章写作、预览与内容排版
-> 19A 提升写作体验（按需完成）
-> 20 补齐启动与迁移脚本，整理项目 README
-> 20A 用已有宝塔、Nginx 和 Docker Compose 部署
-> 20C 部署后简短回顾 Docker Compose 的构建、启动、请求与数据链路
-> 20B 在新服务器用 1Panel + OpenResty 部署（选读）
-> 后续学习 25～29；在 28 中结合 19 第 6 节接入正文编辑器
```

[19-文章写作、预览与内容排版](./19-文章写作预览与内容排版.md)是上线前的独立实操章节。当前在 Ant Design 后台按“独立写作页面 → Simple Editor 模板与表单适配 → JSON 保存与回显 → 公开阅读、统一排版与预览”完成，第 6 节的双后台接入后续再做。左侧是标题和正文，右侧放标签、slug、摘要和发布信息，新建和编辑复用布局，保存后继续写作。原理随接入过程讲解，Markdown 只做简短对照。

完成后，可以继续用 [19A-提升写作体验](./19A-提升写作体验.md)将固定工具栏改成按需出现的菜单，`/` 搜索插入作为可选练习。标题继续使用独立 `title` 字段，保存与预览流程沿用第 19 章；19A 不作为首次部署的前置条件。

第 19 章也负责公开文章 API 和个人网站接入，让内容能力在上线前形成完整链路。[第 20 章](./20-从开发环境到线上运行.md)补齐启动与迁移脚本，整理项目 README；[20A](./20A-用宝塔和Docker-Compose部署MiniCMS.md)在 Mac 构建两个应用、准备 PostgreSQL 镜像，验证后通过公网上传阿里云 ACR，再由已有宝塔的同地域 ECS 通过 VPC 拉取、迁移数据库并启动服务。[20B](./20B-用1Panel和Docker-Compose部署MiniCMS.md)复用相同镜像流程，讲解新服务器上的 1Panel + OpenResty 部署；它不是当前上线的前置任务。

完成 20A 后，用 [20C-Docker Compose 部署链路回顾](./20C-Docker-Compose部署链路回顾.md)把配置文件、镜像、容器、请求和数据串起来，不增加实操任务。

已经完成 Mini CMS，想进一步解释“程序为什么能运行、请求怎样到达、等待数据库时发生什么”，可以进入独立专题[从 MiniCMS 理解 Node.js 与网络基础](../node-network-foundations/README.md)。它用现有项目代码、原生 Node.js 小实验和费曼复述回顾底层机制，不增加项目阶段；与第 02～05 章的第一次入门衔接。

### 第 10 章怎样使用

```text
读当前阶段对应的知识章
-> 按步骤修改真实 mini-cms
-> 用 Apifox、页面或测试验证
-> 回到第 10 章对照验收
```

第 10 章负责衔接阶段性 CRUD 实操与 Mini CMS，并维护项目范围、实现顺序和完成标准。第 11～20 章和第 25～29 章负责讲清当前知识，并把它落到 Mini CMS 中。

---

## 每章怎么读

每个概念都按下面几个问题理解：

```text
它是什么？
为什么需要？
数据从哪里来？
最小写法是什么？
它在请求链路的哪一步？
```

第一次阅读只跟正常流程，不要求提前记住大量故障和工程误区。开始写代码后，再使用第 22 章排错，并对照第 10 章每个阶段的验收标准。

也不要求背下所有函数和配置。

真正重要的是能判断：

```text
问题发生在哪一层？
应该从哪个文件开始找？
数据现在走到了哪里？
下一步应该交给谁处理？
```

---

## 技术主线

```text
后端：Node.js + Express + TypeScript
本地数据库：Docker + PostgreSQL
数据库访问：Prisma 7 + @prisma/adapter-pg + pg
请求校验：Zod
管理页面 A：Next.js + TypeScript + Ant Design + Tailwind CSS + fetch
管理页面 B：Next.js + TypeScript + shadcn/ui + Axios + TanStack Table + React Hook Form
接口检查：Apifox
自动化测试：Vitest + Supertest
写作与公开内容（阶段 8）：Tiptap 3 Simple Editor 模板 + 富文本 JSON + 共享正文组件 + 个人网站 + 公开 API
当前自托管部署（阶段 8）：宝塔 + Docker Compose + 已有 Nginx
新服务器选读（20B）：1Panel + Docker Compose + OpenResty
```

---

## 当前学习深度

这套文档的目标不是让你成为数据库管理员或运维工程师，而是建立个人网站项目所需的完整后端基础。

当前第一轮先掌握：

- 能设计一张字段和防错规则清楚的文章表。
- 能读懂常见的单表 CRUD SQL，并知道 Prisma 模型方法对应什么操作。
- 能用 Docker 启动 PostgreSQL，并用 Prisma 记录表结构变化和管理数据。

读完第 09 章后，先用 09A 收口 Prisma 主线，再读第 10 章完成从 demo 到 Mini CMS 的过渡。阶段 3 先补上请求校验、统一错误处理和项目结构；阶段 4 用第 13 章完成前后端过渡，完整学完第 14 章并完成 Ant Design 后台后，再用 14A 建立完整 CRUD、数据返回和错误传播主线，用 14B 收口 TypeScript、Promise 和 React 状态机制；阶段 5～7 继续增加标签、登录和测试。阶段 8 先用已有 Ant Design 后台按 `19 → 20 → 20A` 完成富文本写作、预览、公开阅读和真实部署。之后按第 25～29 章完成 shadcn/ui 后台，并接入第 19 章的相同的正文能力。两套后台和个人网站公开阅读链路都是最终学习目标。

---

## 小结

整套文档按照下面的顺序展开：

```text
运行环境
-> HTTP 和 Express
-> 异步、错误和 API
-> 最小 SQL 基础、Docker、PostgreSQL 和 Prisma CRUD
-> 用第 09 章 demo 第一次跑通单表 CRUD
-> 用 09A 复习后结束 demo
-> 第 10 章总览 Mini CMS 和项目阶段
-> 阶段 1 启动 Mini CMS，阶段 2 接入数据库并完成基础 CRUD
-> 阶段 3 学习请求校验、统一错误处理和项目组织
-> 阶段 4 先理解前后端边界，再完成 Ant Design 后台
-> 阶段 5～7 学习多表、登录和测试
-> 阶段 8 先在 Ant Design 中用 19 完成写作、预览与公开内容，再用 20、20A 完成上线
-> 后续完成 shadcn/ui 并列后台项目，结合 19 第 6 节复用正文能力
-> 按需使用阅读、排错和复习章节
```

按这条路线边学边做：第 09 章之后就进入项目，后续知识在对应实操阶段开始前补齐。

## 官方参考

- [Node.js 文档](https://nodejs.org/docs/latest/api/)
- [Express 文档](https://expressjs.com/)
- [PostgreSQL 官方教程](https://www.postgresql.org/docs/current/tutorial.html)
- [Docker PostgreSQL 官方镜像](https://hub.docker.com/_/postgres)
- [TablePro](https://tablepro.app/)
- [Prisma 文档](https://www.prisma.io/docs/orm)
- [node-postgres 文档](https://node-postgres.com/)
- [Next.js App Router 文档](https://nextjs.org/docs/app)
- [Ant Design 文档](https://ant.design/docs/react/introduce)
- [shadcn/ui 文档](https://ui.shadcn.com/docs)
- [TanStack Table 文档](https://tanstack.com/table/latest)
- [React Hook Form 文档](https://react-hook-form.com/)
