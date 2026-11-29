# 29. 用同一套 API 比较 Ant Design 和 shadcn/ui

## 这一章要完成什么

进入本章时，第一套后台已能管理文章和标签，第二套后台已能管理文章。最后一个独立练习，是让第二套后台也能管理标签。两边各自使用的请求工具如下。

```text
Ant Design + ProComponents 管理后台
-> 普通组件版完成基础学习后，经第 16C 章改造，继续使用 fetch

shadcn/ui 管理后台
-> 第二套前端实现，使用 Axios
```

先做 Ant Design、再做 shadcn/ui 是学习顺序，不是项目主次。本章不再提供一份标签页面完整代码。你要把文章模块练过的请求、表格、表单和错误处理迁移到标签模块，再用实际代码比较两种方案。

完成后，`mini-cms` 中有三个可以独立安装和运行的工程：

```text
mini-cms/
├── server/              Express API
├── admin-web-antd/      Ant Design 后台项目
└── admin-web-shadcn/    shadcn/ui 后台项目
```

两个后台共用同一个 `server` 和 PostgreSQL，不复制数据库，也不创建第二套接口。

---

## 1. 开始条件

进入本章前先确认：

- Ant Design 后台已经完成文章、标签、登录和主要状态。
- 已完成第 25～28A 章。
- `server` 的文章和标签 contract 已经稳定。
- `admin-web-shadcn` 能登录、查看文章列表、新建和编辑文章。

如果 Ant Design 后台还没有完成，先回到 Mini CMS 阶段 4～6。这只是实现顺序；shadcn/ui 后台同样属于 Mini CMS 的必做前端项目。

---

## 2. 独立完成标签管理

新增页面：

```text
/admin/tags
```

至少完成：

- 查看标签列表。
- 新建标签。
- 编辑标签名称和 slug。
- 删除标签，并核对已经使用它的文章。
- 正确处理重复 slug。
- 删除前要求确认。
- 操作成功后刷新列表或更新本地数据。

页面需要覆盖：

```text
loading
empty
error
success
```

不要直接复制文章页面再批量改名。先写出标签功能需要的数据：

```text
TagListItem
TagFormValues
标签列表响应
创建和更新请求
后端错误 code
```

再决定哪些部分值得复用。

---

## 3. 把前面知识迁移到新功能

### 列表

标签列表继续使用第 27 章的数据流：

```text
页面请求标签
-> 得到 data
-> columns 描述每列
-> useReactTable 生成表格实例
-> DataTable 渲染
```

如果标签数量很少，可以暂时不做分页。是否分页由 API contract 和真实数据量决定，不是因为文章表格用了分页，所有表格就必须分页。

### 表单

标签表单继续使用第 28 章的职责划分：

```text
Field
-> 组织字段结构

React Hook Form
-> 管理值、错误和提交状态

前端 Zod
-> 提交前快速反馈

Express Zod
-> 保护真实 API 边界
```

标签字段少，可以用 Dialog 承载表单。不要为了复用而把文章表单和标签表单合成一个充满条件分支的“大表单”。

### 错误

继续使用同一套 `ApiError`：

| 返回结果 | 页面处理 |
|---|---|
| 401 | 回到登录页 |
| 422 | 显示到对应字段 |
| 409 `TAG_SLUG_CONFLICT` | 在 slug 字段显示重复提示 |
| 404 `TAG_NOT_FOUND` | 提示标签已不存在，刷新列表 |
| 网络或 500 | 保留页面内容并显示整体错误 |

错误 code 以 `server` 的真实响应为准。两个后台不能为同一个失败创造不同 contract。

---

## 4. 跑通完整产品链路

在 shadcn/ui 后台完成一次连续操作：

```text
管理员登录
-> 新建标签
-> 新建一篇草稿并选择标签
-> 编辑标题、给一段文字加粗，预览未保存的修改
-> 保存后留在编辑页，再发布文章
-> 在列表中筛选到它
-> 撤回或删除
-> 退出登录
```

这一步检查的不是某个按钮，而是页面、API、认证和数据库能否连成闭环。

同时打开 Ant Design 后台，确认：

```text
在 shadcn/ui 后台创建的数据
-> Ant Design 后台能看到

在 Ant Design 后台修改同一段正文并保存
-> shadcn/ui 后台刷新后能看到修改，原有格式仍能在预览中显示
```

给练习用的草稿加一个测试标签。在 shadcn/ui 后台确认删除该标签，然后刷新 Ant Design 后台：标签列表里应少一项，原文章仍能打开，已选标签里也少了这一项。数据库通过 `onDelete: Cascade` 清理中间表的关系行。参见[第 15 章的删除关系练习](./15-数据关系JOIN和事务.md#7-删除文章和删除标签分别发生什么)。

如果两边数据不一致，先检查它们请求的 API 地址，再核对 API 连接的数据库。

---

## 5. 用同一组条件做比较

这两个项目还故意使用了不同的请求工具：

| Ant Design 项目 | shadcn/ui 项目 |
|---|---|
| 原生 `fetch` | Axios |
| 手动检查 `response.ok` | 非 2xx 响应进入统一错误处理 |
| `response.json()` 解析 JSON | 从 `response.data` 读取已解析的数据 |
| 请求对象放进 `body` 前先 `JSON.stringify()` | 请求对象直接放进 `data` |

这是学习安排，不是 UI 框架的限制。Ant Design 可以使用 Axios，shadcn/ui 也可以使用 `fetch`。两个项目仍然请求同一套 API，并把页面需要的数据和 `ApiError` 交给上层。

比较 UI 方案时，先把请求工具差异单独记下来，不要把 Axios 的便利算成 shadcn/ui 的能力。也不要只比较页面截图。两套后台视觉不同，但真正有价值的是比较“完成同一件事需要自己负责什么”。

选取四个相同功能：

1. 后台布局。
2. 文章分页表格。
3. 文章编辑表单。
4. 删除确认和结果反馈。

逐项填写：

| 比较项 | Ant Design + ProComponents | shadcn/ui 组合方案 |
|---|---|---|
| 第一版完成速度 |  |  |
| 需要自己维护的代码 |  |  |
| 默认交互是否完整 |  |  |
| 自定义样式是否直接 |  |  |
| 表格状态由谁管理 |  |  |
| 表单状态由谁管理 |  |  |
| 更新组件的方式 |  |  |
| 排错时先看哪里 |  |  |

记录具体证据，例如：

```text
文章表格涉及哪些文件？
分页状态写在哪里？
校验规则写在哪里？
为了调整一处样式改了什么？
升级组件时修改 package 还是比较本地源码？
```

不要先写“哪个更先进”。先记录代码，再形成结论。

先打开 `admin-web-antd/app/admin/articles/_components/article-table.tsx` 看 import。若仍从 `antd` 导入 `Table`，在比较表中记录当前普通 Table 的实现；完成第 16C 章后，再用改造前后的 Git 版本比较哪些逻辑由 ProTable 接管。

---

## 6. 两套方案的核心差别

做到这里，应该能够用自己的代码验证下面的差别。

### Ant Design + ProComponents

```text
安装 Ant Design 和 ProComponents
-> 完成第 16C 章改造后，文章列表使用 ProTable；第 19 章把文章写作移到独立表单页
-> 主要通过 props 和主题配置调整
```

ProComponents 在 Ant Design 基础上封装了更多请求、搜索和表单交互。接口适配、业务规则与错误文案仍由项目负责，具体减少了多少代码，以本次改造为证据。

### shadcn/ui

```text
把组件源码加入项目
-> 用 Tailwind 和底层 primitive 组成界面
-> 表格和表单状态由专门工具管理
```

它给出可修改的页面基础，但文章 DataTable、React Hook Form 连接和业务状态仍由项目负责。

因此，两种方案不是简单的“组件数量比较”：

```text
Ant Design + ProComponents
-> 更快获得统一、完整的后台能力

shadcn/ui
-> 更直接拥有组件代码和视觉控制权
```

两套方案各自承担完整项目目标：Ant Design 重点掌握高层后台组件的组合，shadcn/ui 重点掌握源码组件、headless 表格和表单状态的组合。

---

## 7. 整理项目说明

在 `mini-cms/README.md` 中补充三个工程：

```text
server
admin-web-antd
admin-web-shadcn
```

至少说明：

- 每个目录解决什么问题。
- 安装依赖的命令。
- 开发启动命令。
- 默认端口。
- 需要复制哪些 `.env.example`。
- 两个后台怎样连接同一个 API。
- 启动顺序。

开发端口保持：

```text
admin-web-antd     http://localhost:3000
server             http://localhost:3001
admin-web-shadcn   http://localhost:3002
```

`server` 的允许来源应同时包含两个后台。不要使用 `*` 配合 Cookie。

---

## 8. 最后验证

分别在三个工程运行已有检查：

```bash
# server（类型检查）
npx tsc --noEmit

# admin-web-antd
npm run lint
npm run build

# admin-web-shadcn
npm run lint
npm run build
```

后端再单独验收接口测试。查看 `server/package.json` 的 `scripts.test`。如果仍是 npm 默认的占位命令，先按[第 18A 章](./18A-接口测试实操-用Vitest和Supertest验证API.md)接入 Vitest、Supertest 和独立测试库。接好后按该章启动并迁移测试库，确认测试环境使用第 26 章的 `ADMIN_WEB_ORIGINS`，再在 `server/` 执行 `npm test`。测试实际运行并通过，才完成这一项。

再检查：

- 两个后台都能在刷新后保持登录。
- 401 会回到登录页。
- 列表筛选和分页由服务器执行。
- 提交失败不会清空长正文。
- 删除前有确认，失败时不会假装成功。
- 两个后台看到同一份数据库内容。
- 两个前端都没有数据库密码和服务端密钥。

---

## 9. 完成标准

双前端项目完成，不等于“页面长得一样”。完成标准是：

```text
能运行
-> 三个工程都有明确启动方式

能操作
-> 两个后台都能完成核心管理链路

能解释
-> 能说清 Ant Design 和 shadcn/ui 的职责差别，也能说清 fetch 和 Axios 的流程差别

能比较
-> 结论来自同一功能的真实代码
```

最终保留边界：

- `admin-web-antd` 和 `admin-web-shadcn` 是两个并列项目，都要能完成核心管理功能。
- 项目可以根据具体上线条件选择其中一套部署，但学习完成标准不偏向任何一套。
- 本轮两个后台共享 API contract，各自实现表单、表格和布局。第 19 章新增的正文编辑器、文档规则和渲染样式作为共同能力复用，不改变本轮 UI 方案的比较。
- `fetch` 和 Axios 是本轮分别练习的请求工具，不是两个 UI 方案的固定依赖。
- 不为了维持两套页面而复制后端和数据库。

完成跨后台编辑后，按[第 19 章第 6 节](./19-文章写作预览与内容排版.md#6-后续接入-shadcnui学习第二套后台时再做)核对两边的预览与排版。若要把第二套后台也上线，部署差异集中在[第 26 章第 5 节](./26-用shadcn-ui建立管理后台骨架.md#5-让-express-准确允许两个后台来源)。

## 回看导航

- 不清楚 shadcn/ui 为什么不是传统组件库：回看 [第 25 章](./25-shadcn-ui为什么不是传统组件库.md)。
- 后台骨架和登录没有跑通：回看 [第 26 章](./26-用shadcn-ui建立管理后台骨架.md)。
- 表格数据流混乱：回看 [第 27 章](./27-shadcn-ui和TanStack-Table怎样完成文章列表.md) 和 [27A](./27A-TanStack-Table从数据到表格实例.md)。
- 表单错误或回填混乱：回看 [第 28 章](./28-shadcn-ui怎样完成文章新建和编辑表单.md) 和 [28A](./28A-React-Hook-Form和两次Zod校验怎样配合.md)。
