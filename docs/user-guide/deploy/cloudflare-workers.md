# Cloudflare Workers 部署

NotionNext 可以通过 [Cloudflare Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) 直接部署 `yarn export` 生成的静态站点，使用 [`cf` CLI](https://developers.cloudflare.com/cf/) 或 [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) 即可完成自动化构建与上线，无需额外维护服务器。

::: tip 提示
静态导出方案（`yarn export`）适合站点访问量大、文章更新频率适中的场景。

- 每次在 Notion 修改文章后，需要重新触发部署（可通过 Git 推送或下方 **Deploy Hooks** 触发）。
- 静态导出默认不支持 NotionNext 内置动态搜索，如需全文搜索请集成 [Algolia 搜索引擎](/user-guide/config/algolia)。
- 如果需要动态服务端渲染（SSR），可参考文末的 [动态渲染与 vinext](#动态渲染与-vinext) 章节。
:::

## 方式一：Cloudflare Workers Builds 连接 Git 自动部署（推荐）

无需在本地安装命令行工具，直接将你的 NotionNext GitHub 仓库连接到 [Cloudflare Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/)：

1. 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/)，进入 **Workers & Pages**，点击 **Create application**。
2. 选择 **GitHub**（或 GitLab），授权并导入你 Fork 的 NotionNext 仓库，分支保持 `main`。
3. 填写构建与部署命令：

| 配置项 | 值 | 说明 |
| --- | --- | --- |
| Build command | `yarn export` | 执行静态导出，产物输出到 `./out` |
| Deploy command | `npx cf@latest deploy ./out` | 直接将 `./out` 部署为 Workers 静态资源 |
| Preview command（可选） | `npx cf@latest previews deploy ./out` | 为非主分支生成预览链接 |

4. 在 **Build variables and secrets**（构建环境变量）中添加以下变量：

| 变量名 | 值 | 说明 |
| --- | --- | --- |
| `NOTION_PAGE_ID` | `你的 Notion 页面 ID` | **必需**：Notion 数据库页面 ID |
| `NODE_VERSION` | `22` | Node.js 22（Workers Builds 预装 Node 22.23+，与项目 `.nvmrc` 一致） |
| `YARN_VERSION` | `1.22.22` | 保持 Yarn Classic（项目 `package.json` 已声明 `packageManager`） |
| `BUILD_MODE` | `true` | 启用构建模式 |
| `EXPORT` | `true` | 启用静态导出 |

5. 点击 **Save and Deploy**，等待构建完成后即可通过 `*.workers.dev` 域名访问。

::: info Worker 名称一致
在控制台填写的 Worker 名称需与项目名称一致：未添加配置文件时默认读取 `package.json` 中的 `name`（即 `notion-next`）；如果添加了 [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/)，则需与其中的 `worker.name` 一致。
:::

## 方式二：使用 `cf` CLI 本地构建与部署

使用官方 [`cf` CLI](https://developers.cloudflare.com/cf/)（本项目请使用 Node.js 22 或 24 的最新补丁版本，最低分别为 22.23.0 和 24.22.0）可以零配置直接部署静态导出产物：

1. 安装 `cf` 并登录 Cloudflare 账号（也可以直接使用 `npx cf@latest` 免全局安装）：

```bash
npm install --global cf@latest
cf auth login
```

2. 本地预览与静态导出，然后直接部署 `./out` 目录：

```bash
# 本地预览（可选，使用 Next.js 开发服务器；预览后请先停止服务）
yarn dev

# 静态导出到 ./out
yarn export

# 自动以纯静态资源方式部署到 Cloudflare Workers，无需手写配置文件
cf deploy ./out
```

`cf deploy ./out` 只部署静态资源，无需在 Next.js 项目中运行 `cf init .`，Worker 名称默认取自 `package.json` 的 `name` 字段。如需在未登录或部署前校验产物，可运行：

```bash
cf deploy ./out --dry-run
```

## 可选：使用 `cloudflare.config.ts` 自定义 404 页面与域名

默认情况下，`cf deploy ./out` 在访问不存在的路径时会返回空白的 404 响应。如果你希望由 Workers 返回 NotionNext 导出的自定义 `out/404.html`，或需要固定 Worker 名称与自定义域名，可以添加 [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/)。

1. 将 `cf` 添加为开发依赖，以便解析 `cf/config` 类型定义：

```bash
yarn add -D cf@latest
```

2. 在仓库根目录创建 `cloudflare.config.ts`：

```ts
import { defineConfig } from "cf/config";

export default defineConfig({
	worker: {
		name: "notion-next",
		compatibilityDate: "2026-11-27",
		assets: {
			notFoundHandling: "404-page",
		},
		// 可选：通过配置绑定自定义域名
		// domains: ["blog.example.com"],
	},
});
```

3. 将构建输出目录加入 `.gitignore`，随后继续使用 `cf deploy ./out` 部署：

```bash
echo ".cloudflare/" >> .gitignore
yarn export
cf deploy ./out
```

::: warning 注意事项
- `cloudflare.config.ts` 不包含 `assets.directory` 字段，静态导出目录仍通过位置参数传给 `cf deploy ./out`。
- **不要**在 NotionNext 的 `package.json` 中添加 `"type": "module"`（`next.config.js` 和 `blog.config.js` 依赖 CommonJS）。Node.js 会将 `cloudflare.config.ts` 识别为 ES 模块，可能会提示未指定模块类型。
:::

## 方式三：GitHub Actions 自动部署

如果你希望由 GitHub Actions 执行 `yarn export` 再部署到 Cloudflare Workers（例如组织仓库或需要定时重建），可以参考 [Use `cf` in CI](https://developers.cloudflare.com/cf/ci/)。

1. 在 Cloudflare Dashboard 创建 API Token（使用 **Edit Cloudflare Workers** 模板），并在 GitHub 仓库的 **Settings → Secrets and variables → Actions** 中添加：
   - `NOTION_PAGE_ID`
   - `CLOUDFLARE_API_TOKEN`
   - `CLOUDFLARE_ACCOUNT_ID`
2. 添加 `.github/workflows/deploy-workers.yml`。来自 Fork 的拉取请求无法访问 `NOTION_PAGE_ID`，示例会跳过这类构建：

```yaml
name: Deploy NotionNext to Cloudflare Workers

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  deploy:
    if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-latest
    env:
      CF_SEND_TELEMETRY: "false"
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-node@v6
        with:
          node-version: "22"
          cache: "yarn"
      - run: yarn install --frozen-lockfile
      - run: yarn export
        env:
          NOTION_PAGE_ID: ${{ secrets.NOTION_PAGE_ID }}
      - run: npx cf@latest deploy ./out --dry-run
      - if: github.event_name != 'pull_request'
        run: npx cf@latest deploy ./out
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

## 绑定自定义域名与 Deploy Hooks

### 自定义域名

在 Cloudflare Dashboard 进入你的 Worker → **Settings** → **Domains & Routes** → **Add** → **Custom Domain**，输入托管在 Cloudflare DNS 下的域名即可自动配置解析与证书；也可以在 `cloudflare.config.ts` 中通过 `worker.domains` 声明。

### Deploy Hooks（更新 Notion 后触发重建）

使用 Workers Builds 连接 Git 仓库后，可以创建 [Workers Builds Deploy Hooks](https://developers.cloudflare.com/workers/ci-cd/builds/deploy-hooks/)，在更新 Notion 内容后触发一次新构建：

1. 进入 Worker → **Settings** → **Builds** → **Deploy Hooks**，输入名称并选择 `main` 分支，点击 **Create** 复制生成的 URL。
2. 通过 `POST` 请求触发重新构建（支持外部定时任务或 Webhook）：

```bash
curl -X POST "https://api.cloudflare.com/client/v4/workers/builds/deploy_hooks/<DEPLOY_HOOK_ID>"
```

## 动态渲染与 vinext

NotionNext 当前基于 Next.js 15、Pages Router 以及自定义 `next.config.js`（含 Webpack 别名与动态主题加载），因此上方 **Workers Static Assets（`yarn export`）** 是最省心、开箱即用的 Cloudflare Workers 方案。

如果你希望探索在 Cloudflare Workers 上直接运行动态 Next.js 应用（支持服务端渲染、ISR 与实时更新 Notion 内容），Cloudflare 官方推荐使用 **[vinext](https://vinext.dev/)**（见 [Next.js on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)）：

```bash
# 1. 先检查当前项目与插件对 vinext 的兼容性
npx vinext check

# 2. 若兼容，非破坏式初始化（选择 Cloudflare Workers 作为部署目标）
npx vinext init

# 3. 本地开发、构建与部署
yarn dev:vinext
yarn build:vinext
npx @vinext/cloudflare deploy
```

对于升级到 Next.js 16+ 的项目，也可以直接运行 `cf init .` 自动完成 `vinext` 与 Workers 配置。

## 常见问题与相关文档

- 构建阶段遇到 Notion API 慢或 300 秒超时：参考 [构建性能调优](./build-tuning.md)（配置 `BUILD_PREFETCH_ENABLED=false`、`STATIC_PAGE_GENERATION_TIMEOUT=600`）。
- 加速并长期缓存 Notion 图片：参考 [Notion 图片反代（Cloudflare Worker）](./notion-image-proxy.md)。
- 如果你仍希望使用 Cloudflare Pages 部署：参考 [Cloudflare Pages 静态部署](./cloudflare-pages.md)。
