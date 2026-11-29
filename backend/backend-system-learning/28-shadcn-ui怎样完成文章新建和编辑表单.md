# 28. shadcn/ui 怎样完成文章新建和编辑表单

第 27 章已能列出文章。这次先完成一次连续写作：新建草稿，保存后打开它的编辑页，改一处正文，再保存并刷新。两次保存复用同一个 `ArticleForm`，浏览器发送的 `content` 始终是 Tiptap 文档对象。

开始前，按[第 19 章第 6 节](./19-文章写作预览与内容排版.md#6-后续接入-shadcnui学习第二套后台时再做)在第二套后台装好同一套编辑器依赖，同步 Ant Design 工程中已适配的 Simple Editor、正文辅助函数、扩展、上传回调和样式。若现有 API 还接收字符串，先完成第 19 章的正文接入，再开始本章。后文的路径都相对于 `admin-web-shadcn/`。

## 1. 先创建并保存一篇草稿

在 `admin-web-shadcn` 安装：

```bash
npm install react-hook-form @hookform/resolvers zod
npx shadcn@latest add checkbox
```

Field、Input、Button、Select、Toast 已由前面章节加入。下面先完成标题、slug、摘要、正文四个字段；状态暂时使用后端已有的默认草稿，标签在下一步接入。

### 1.1 定义表单值和保存请求

新建 `features/articles/article-form-schema.ts`：

```ts
import { z } from "zod";
import { emptyContent, hasArticleText, hasImageUpload, type ArticleContent } from "./content/article-content";

export const articleFormSchema = z.object({
  title: z
    .string()
    .trim()
    .min(1, "标题不能为空")
    .max(200, "标题不能超过 200 个字符"),
  slug: z
    .string()
    .trim()
    .toLowerCase()
    .min(1, "slug 不能为空")
    .max(200, "slug 不能超过 200 个字符")
    .regex(
      /^[a-z0-9]+(?:-[a-z0-9]+)*$/,
      "slug 只能包含小写字母、数字和连字符",
    ),
  summary: z
    .string()
    .trim()
    .max(500, "摘要不能超过 500 个字符"),
  content: z.custom<ArticleContent>(hasArticleText, { message: "正文不能为空" })
    .refine((value) => !hasImageUpload(value), {
      message: "请等待图片上传完成，或移除上传占位块",
    }),
});

export type ArticleFormValues = z.infer<
  typeof articleFormSchema
>;

export const emptyArticleFormValues: ArticleFormValues = {
  title: "",
  slug: "",
  summary: "",
  content: emptyContent(),
};
```

`emptyContent()` 来自已有工程的 `features/articles/content/article-content.ts`，生成带空段落的 `doc`，供编辑器首次显示。输入文字后才通过 `hasArticleText`。前端检查文字和上传状态，服务端还会逐个检查收到的节点、属性和大小。若沿用第 19 章示例里的 `features/articles/article-content.ts` 和 `emptyDocument()`，按实际路径导入，并用 `emptyDocument as emptyContent` 对齐这个名字。

在 `features/articles/api.ts` 中增加 `ArticleFormValues` 类型导入和 `createArticle()`；保留第 27 章的请求函数及导入：

```ts
import type { ArticleFormValues } from "./article-form-schema";

export function createArticle(values: ArticleFormValues) {
  const { summary, ...input } = values;
  const normalizedSummary = summary.trim();
  return apiRequest<{ id: number }>("/api/articles", {
    method: "POST",
    data: {
      ...input,
      ...(normalizedSummary ? { summary: normalizedSummary } : {}),
    },
  });
}
```

空摘要不进入创建请求；返回类型只声明当前需要的 id，不改变后端实际返回的文章数据。

### 1.2 让字段值通过校验后交给页面

新建 `features/articles/article-form.tsx`：

```tsx
"use client";

import { useRouter } from "next/navigation";
import { Controller, useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { Button } from "@/components/ui/button";
import { Field, FieldError, FieldGroup, FieldLabel } from "@/components/ui/field";
import { Input } from "@/components/ui/input";
import { SimpleEditor as ArticleEditor } from "@/components/tiptap-templates/simple/simple-editor";
import { ApiError } from "@/lib/api";
import { articleFormSchema, type ArticleFormValues } from "./article-form-schema";

type ArticleFormProps = {
  initialValues: ArticleFormValues;
  submitLabel: string;
  onSubmit: (values: ArticleFormValues) => Promise<ArticleFormValues | void>;
};

export function ArticleForm({ initialValues, submitLabel, onSubmit }: ArticleFormProps) {
  const router = useRouter();
  const form = useForm<ArticleFormValues>({
    resolver: zodResolver(articleFormSchema),
    defaultValues: initialValues,
    mode: "onSubmit",
  });

  async function handleValidSubmit(values: ArticleFormValues) {
    form.clearErrors("root");
    try {
      const savedValues = await onSubmit(values);
      if (savedValues) form.reset(savedValues);
    } catch (error) {
      if (error instanceof ApiError && error.status === 401) {
        router.replace("/login");
        return;
      }
      form.setError("root.server", {
        message: error instanceof Error ? error.message : "保存失败，请稍后重试",
      });
    }
  }

  function textField(name: "title" | "slug" | "summary", label: string) {
    return (
      <Controller name={name} control={form.control} render={({ field, fieldState }) => (
        <Field data-invalid={fieldState.invalid}>
          <FieldLabel htmlFor={name}>{label}</FieldLabel>
          <Input {...field} id={name} aria-invalid={fieldState.invalid} />
          {fieldState.invalid && <FieldError errors={[fieldState.error]} />}
        </Field>
      )} />
    );
  }

  return (
    <form onSubmit={form.handleSubmit(handleValidSubmit)} className="space-y-6">
      {form.formState.errors.root?.server && (
        <p role="alert">{form.formState.errors.root.server.message}</p>
      )}
      <fieldset disabled={form.formState.isSubmitting}
        className="grid items-start gap-6 lg:grid-cols-[minmax(0,1fr)_18rem]">
        <FieldGroup>
          {textField("title", "标题")}
          <Controller
            name="content"
            control={form.control}
            render={({ field, fieldState }) => (
              <Field data-invalid={fieldState.invalid}>
                <FieldLabel>正文</FieldLabel>
                <ArticleEditor value={field.value} onChange={field.onChange}
                  onBlur={field.onBlur} disabled={form.formState.isSubmitting} />
                {fieldState.invalid && <FieldError errors={[fieldState.error]} />}
              </Field>
            )}
          />
        </FieldGroup>
        <FieldGroup>
          {textField("slug", "slug")}
          {textField("summary", "摘要")}
        </FieldGroup>
      </fieldset>
      <Button type="submit" disabled={form.formState.isSubmitting}>
        {form.formState.isSubmitting ? "保存中…" : submitLabel}
      </Button>
    </form>
  );
}
```

左栏写标题与正文，右栏填写设置。`textField` 复用三个文本输入的标签和错误显示。正文要用独立的 `Controller`，因为编辑器交出的是 JSON 对象。

例如把一个词加粗，编辑器调用 `onChange(editor.getJSON())`，`field.onChange` 将含 `bold` 标记的对象写入 `content`。点击保存才由 `handleSubmit` 调用前端校验，通过后 Axios 把完整表单对象交给 Express。

表单等待父页面的 `onSubmit`。请求失败留在本页并保留输入；`isSubmitting` 管理等待期间的按钮状态。后端字段错误在第 3 节细化，目前先显示整表错误。

### 1.3 先接好编辑页，接住新建后返回的 id

在 `features/articles/types.ts` 增加详情类型。它保留列表已有的 `articleTags` 结构，再补完整正文和摘要：

```ts
import type { ArticleContent } from "./content/article-content";

export type ArticleDetail = ArticleListItem & {
  summary: string | null;
  content: ArticleContent;
  updatedAt: string;
};
```

在 `api.ts` 增加 `ArticleDetail` 类型导入，追加两个函数，已有 `getTags()`、`createArticle()` 保留：

```ts
export function getArticle(articleId: number) {
  return apiRequest<ArticleDetail>(`/api/articles/${articleId}`);
}

export function updateArticle(articleId: number, values: ArticleFormValues) {
  return apiRequest<ArticleDetail>(`/api/articles/${articleId}`, {
    method: "PATCH",
    data: { ...values, summary: values.summary.trim() || null },
  });
}
```

创建时空摘要省略，编辑时清空摘要提交 `null`，沿用后端已有语义。

把 API 返回的数据转换成表单初始值。在 `features/articles/article-form-schema.ts` 增加：

```ts
import type { ArticleDetail } from "./types";

export function toFormValues(article: ArticleDetail): ArticleFormValues {
  return {
    title: article.title,
    slug: article.slug,
    summary: article.summary ?? "",
    content: article.content,
  };
}
```

新建 `app/(admin)/admin/articles/[id]/edit/page.tsx`：

```tsx
"use client";

import { useEffect, useState } from "react";
import { useParams, useRouter } from "next/navigation";
import { toast } from "@/components/ui/toast";
import { ArticleForm } from "@/features/articles/article-form";
import { toFormValues, type ArticleFormValues } from "@/features/articles/article-form-schema";
import {
  getArticle,
  updateArticle,
} from "@/features/articles/api";
import type {
  ArticleDetail,
} from "@/features/articles/types";
import { ApiError } from "@/lib/api";
import { Button } from "@/components/ui/button";

export default function EditArticlePage() {
  const params = useParams<{ id: string }>();
  const router = useRouter();
  const articleId = Number(params.id);
  const [article, setArticle] = useState<ArticleDetail | null>(null);
  const [loading, setLoading] = useState(true);
  const [loadError, setLoadError] = useState("");
  const [loadVersion, setLoadVersion] = useState(0);

  useEffect(() => {
    let active = true;
    setLoading(true);
    setLoadError("");
    if (!Number.isInteger(articleId) || articleId <= 0) {
      setLoadError("文章 id 不合法");
      setLoading(false);
      return;
    }

    getArticle(articleId)
      .then((nextArticle) => {
        if (!active) return;
        setArticle(nextArticle);
      })
      .catch((error) => {
        if (!active) return;
        if (error instanceof ApiError && error.status === 401) {
          router.replace("/login");
          return;
        }

        if (error instanceof ApiError && error.status === 404) {
          setLoadError("文章不存在");
          return;
        }

        setLoadError("文章加载失败");
      })
      .finally(() => { if (active) setLoading(false); });

    return () => { active = false; };
  }, [articleId, loadVersion, router]);

  async function handleSubmit(values: ArticleFormValues) {
    const saved = await updateArticle(articleId, values);
    setArticle(saved);
    toast.add({
      type: "success",
      title: "文章保存成功",
    });
    return toFormValues(saved);
  }

  if (loading || (!loadError && article && article.id !== articleId)) {
    return <p>正在加载文章…</p>;
  }
  if (loadError || !article) {
    return (
      <div role="alert">
        <p>{loadError || "文章不存在"}</p>
        <Button onClick={() => setLoadVersion((current) => current + 1)}>重试</Button>
      </div>
    );
  }

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-semibold">编辑文章</h1>
      <ArticleForm
        key={articleId}
        initialValues={toFormValues(article)}
        submitLabel="保存修改"
        onSubmit={handleSubmit}
      />
    </div>
  );
}
```

详情返回后才挂载表单，`defaultValues` 在第一次渲染时就能读到文章。编辑成功后，页面把服务器确认过的值交回 `ArticleForm`，它调用 `reset(savedValues)`，让下次修改从刚保存的版本开始计算。失败走 `catch`，当前输入仍在。

在第 27 章的操作列中，用 `<div className="flex gap-2">` 包住编辑和删除按钮。导入 `Link` 和 `Button`，在原删除按钮旁增加：

```tsx
<Button variant="outline" render={<Link href={`/admin/articles/${row.original.id}/edit`} />}>
  编辑
</Button>
```

### 1.4 新建成功后，用返回的 id 进入编辑页

新建 `app/(admin)/admin/articles/new/page.tsx`：

```tsx
"use client";

import { useRouter } from "next/navigation";
import { toast } from "@/components/ui/toast";
import { ArticleForm } from "@/features/articles/article-form";
import { createArticle } from "@/features/articles/api";
import { emptyArticleFormValues, type ArticleFormValues } from "@/features/articles/article-form-schema";

export default function NewArticlePage() {
  const router = useRouter();

  async function handleSubmit(values: ArticleFormValues) {
    const article = await createArticle(values);
    toast.add({ type: "success", title: "文章创建成功" });
    router.replace(`/admin/articles/${article.id}/edit`);
  }

  return (
    <div className="space-y-6">
      <h1 className="text-2xl font-semibold">新建文章</h1>
      <ArticleForm initialValues={emptyArticleFormValues} submitLabel="创建文章" onSubmit={handleSubmit} />
    </div>
  );
}
```

在列表页导入 `Link`，用 `<Button render={<Link href="/admin/articles/new" />}>新建文章</Button>` 打开新建页。

**验证**　在标题、slug 和正文填入内容，给一个词加粗。保存时查看 Network，`POST /api/articles` 的 `content.type` 是 `doc`；响应为 201 后地址变成带真实 id 的编辑页。改一处文字再保存，应看到 PATCH 返回 200、页面仍在同一个地址。刷新后检查文字和加粗格式。空标题或空正文应在浏览器拦住。

## 2. 接入状态和标签

### 2.1 扩展同一份 Schema 和初始值

在原 `articleFormSchema` 的 `z.object()` 中增加：

```ts
status: z.enum(["draft", "published"]),
tagIds: z.array(z.number().int().positive()).max(20, "最多选择 20 个标签"),
```

在 `emptyArticleFormValues` 中增加 `status: "draft"`、`tagIds: []`。同时在 `toFormValues()` 的返回对象中加入 `status: article.status` 和 `tagIds: article.articleTags.map(({ tag }) => tag.id)`。类型由 Schema 推导，请求函数的 `...input` 会把这两个新字段一并提交。

### 2.2 新建页先取得标签选项

在新建页从 `@/features/articles/api` 补充导入 `getTags`，从 React 导入 `useEffect`、`useState`，从 `@/features/articles/types` 导入 `TagSummary` 类型，并从已有请求层和 UI 目录导入 `ApiError`、`Button`。在 `NewArticlePage` 中加入以下状态和 Effect：

```tsx
const [tags, setTags] = useState<TagSummary[]>([]);
const [loading, setLoading] = useState(true);
const [loadError, setLoadError] = useState("");
const [loadVersion, setLoadVersion] = useState(0);

useEffect(() => {
  let active = true;
  setLoading(true);
  setLoadError("");
  getTags()
    .then((nextTags) => { if (active) setTags(nextTags); })
    .catch((error) => {
      if (!active) return;
      if (error instanceof ApiError && error.status === 401) {
        router.replace("/login");
        return;
      }
      setLoadError("标签加载失败");
    })
    .finally(() => { if (active) setLoading(false); });
  return () => { active = false; };
}, [loadVersion, router]);
```

在原页面 `return` 之前增加加载与重试分支：

```tsx
if (loading) return <p role="status">正在加载标签…</p>;
if (loadError) return (
  <div role="alert">
    <p>{loadError}</p>
    <Button onClick={() => setLoadVersion((current) => current + 1)}>重试</Button>
  </div>
);
```

给表单调用增加 `tags={tags}`。同时在 `ArticleFormProps` 增加 `tags: TagSummary[]`，组件参数中解构 `tags`；`TagSummary` 从已有 `./types` 导入。

编辑页也传 `tags={tags}`：导入 `getTags` 和 `TagSummary`，增加 `const [tags, setTags] = useState<TagSummary[]>([])`，将原来 Effect 中的 `getArticle(articleId).then(...)` 换成下面这段，接上已有的 `catch` 和 `finally`。两项都取到后才显示表单。

```tsx
Promise.all([getArticle(articleId), getTags()])
  .then(([nextArticle, nextTags]) => {
    if (!active) return;
    setArticle(nextArticle);
    setTags(nextTags);
  })
```


### 2.3 将 Select 和 Checkbox 连接到表单

在表单文件导入 `@/components/ui/select` 中的 `Select`、`SelectContent`、`SelectItem`、`SelectTrigger`、`SelectValue`。在右栏 slug、摘要所在的 FieldGroup 中加入状态控件：

```tsx
<Controller
  name="status"
  control={form.control}
  render={({ field, fieldState }) => (
    <Field data-invalid={fieldState.invalid}>
      <FieldLabel htmlFor="article-status">
        状态
      </FieldLabel>
      <Select
        name={field.name}
        value={field.value}
        items={[{ label: "草稿", value: "draft" }, { label: "已发布", value: "published" }]}
        onValueChange={field.onChange}
      >
        <SelectTrigger
          id="article-status"
          aria-invalid={fieldState.invalid}
        >
          <SelectValue placeholder="选择状态" />
        </SelectTrigger>
        <SelectContent>
          <SelectItem value="draft">草稿</SelectItem>
          <SelectItem value="published">
            已发布
          </SelectItem>
        </SelectContent>
      </Select>
      {fieldState.invalid && (
        <FieldError errors={[fieldState.error]} />
      )}
    </Field>
  )}
/>
```

`value` 和 `onValueChange` 将 Select 的值交给 React Hook Form，`items` 对应值与显示文案。前端只提交状态，发布时间仍由 Express 决定。

再导入 `Checkbox`，并从 `@/components/ui/field` 补充导入 `FieldSet`、`FieldLegend`。在同一 FieldGroup 中加入标签控件：

```tsx
<Controller
  name="tagIds"
  control={form.control}
  render={({ field, fieldState }) => (
    <FieldSet data-invalid={fieldState.invalid}>
      <FieldLegend variant="label">标签</FieldLegend>
      <FieldGroup
        data-slot="checkbox-group"
        className="grid gap-3 sm:grid-cols-2"
      >
        {tags.map((tag) => {
          const checked = field.value.includes(tag.id);

          return (
            <Field
              key={tag.id}
              orientation="horizontal"
            >
              <Checkbox
                id={`tag-${tag.id}`}
                checked={checked}
                onCheckedChange={(nextChecked) => {
                  field.onChange(
                    nextChecked
                      ? [...field.value, tag.id]
                      : field.value.filter(
                          (tagId) => tagId !== tag.id,
                        ),
                  );
                }}
              />
              <FieldLabel htmlFor={`tag-${tag.id}`}>
                {tag.name}
              </FieldLabel>
            </Field>
          );
        })}
      </FieldGroup>
      {fieldState.invalid && (
        <FieldError errors={[fieldState.error]} />
      )}
    </FieldSet>
  )}
/>
```

勾选时把数字 id 加入数组，取消时移除。`tags` 是全部可选项，`tagIds` 是本次提交的选择；保存后的关联仍由后端维护。

**验证：** 新建草稿和已发布文章各一篇；选择两个标签，列表正确显示名称；不选标签也能保存。重新打开已有文章，已选标签正确回填；清空标签和摘要后保存、刷新，确认两处都已清空。

## 3. 把后端错误显示到对应位置

正常保存与编辑已经可用，现在细化 `ArticleForm` 中的提交失败处理。Axios 拦截器已经把响应转换成 `ApiError`，不再重新解析 HTTP。

从 `react-hook-form` 增加导入 `FieldPath` 类型，并在组件外定义允许映射的字段：

```ts
const articleFieldNames = new Set(["title", "slug", "summary", "content", "status", "tagIds"]);
```

只替换 `handleValidSubmit()` 的 `catch` 内容，原来的 `try`、`onSubmit` 和控件保留：

```ts
if (!(error instanceof ApiError)) {
  form.setError("root.server", { message: "网络异常，请稍后重试" });
  return;
}

if (error.status === 401) {
  router.replace("/login");
  return;
}

if (error.code === "SLUG_CONFLICT") {
  form.setError("slug", { message: error.message });
  return;
}

let hasFieldError = false;
for (const detail of error.details ?? []) {
  const fieldName = detail.field?.split(".")[0];
  if (fieldName && articleFieldNames.has(fieldName)) {
    form.setError(fieldName as FieldPath<ArticleFormValues>, {
      message: detail.message,
    });
    hasFieldError = true;
  }
}

if (!hasFieldError) {
  form.setError("root.server", { message: error.message });
}
```

三类结果现在有不同去处：前端校验自动进入字段错误；后端 422 的 `details` 和 409 的 `SLUG_CONFLICT` 映射到字段；网络或其他业务失败进入 `root.server`。不属于当前字段的错误仍作为整表提示。

**验证：** 重复 slug 显示在 slug 旁；后端返回带 `details` 的 422 时，对应字段显示错误；断开后端再保存，正文仍保留；会话失效时跳转登录。失败时不调用 `reset()`。

## 4. 用尚未保存的内容预览文章

把第一套后台的 `features/articles/article-page.tsx`、它使用的正文渲染组件和正文 CSS 同步到第二套。预览要显示刚输入的内容，可以在点击“预览”时从表单读取一次快照。在 `ArticleForm` 导入 React 的 `useState` 和已有的 `ArticlePage`，增加状态：

```tsx
const [preview, setPreview] = useState<ArticleFormValues | null>(null);
```

在编辑页把 `article.publishedAt` 作为可选属性 `publishedAt?: string | null` 传给表单，新建页可省略。给表单组件解构这个属性，在保存按钮旁加入下列内容。编辑器在预览期间保持挂载，回到编辑时可以继续撤销上一次输入。

```tsx
<Button type="button" onClick={() => setPreview(form.getValues())}>
  预览
</Button>
{preview && (
  <section aria-label="文章预览">
    <Button type="button" onClick={() => setPreview(null)}>关闭预览</Button>
    <ArticlePage
      title={preview.title}
      summary={preview.summary}
      status={preview.status}
      publishedAt={publishedAt}
      tagNames={tags.filter((tag) => preview.tagIds.includes(tag.id)).map((tag) => tag.name)}
      content={preview.content}
    />
  </section>
)}
```

**验证**　给一段未保存的文字加粗，打开预览。应能看到加粗效果，Network 中没有新的文章保存请求。关闭预览，编辑器保留同一处修改。再对照[第 19 章第 6 节](./19-文章写作预览与内容排版.md#6-后续接入-shadcnui学习第二套后台时再做)检查与第一套后台相同的上传、写作布局和返回列表体验。

完整操作一次“新建 → 选择标签 → 编辑 → 清空摘要 → 发布 → 返回列表”，再执行：

```bash
npm run lint
npx tsc --noEmit
npm run build
```

通过后阅读 [28A](./28A-React-Hook-Form和两次Zod校验怎样配合.md)，复习字段值、校验和错误如何流动，再进入第 29 章独立完成标签管理。

## 官方参考

- [shadcn/ui React Hook Form](https://ui.shadcn.com/docs/forms/react-hook-form)
- [shadcn/ui Field](https://ui.shadcn.com/docs/components/base/field)
- [shadcn/ui Select](https://ui.shadcn.com/docs/components/base/select)
- [React Hook Form](https://react-hook-form.com/docs)
