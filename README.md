# AI 美食评价生成器（Next.js）

把 `review-generator.jsx` 改造成了一个完整的 Next.js 项目，支持本地启动与服务端安全调用 Anthropic API。

## 启动方式

1. 安装依赖：

```bash
npm install
```

2. 创建环境变量：

```bash
cp .env.example .env.local
```

把 `.env.local` 里的 `ANTHROPIC_API_KEY` 换成你自己的 key。

3. 启动开发环境：

```bash
npm run dev
```

打开 [http://localhost:3000](http://localhost:3000)。

## 项目结构

- `app/page.js`: 首页入口
- `components/ReviewGenerator.jsx`: 原组件迁移后的客户端组件
- `app/api/generate/route.js`: 服务端文案生成接口
- `app/globals.css`: 全局样式

## 一键部署到 Vercel

### 方式一：Vercel 控制台（推荐）

1. 把项目推到 GitHub/GitLab/Bitbucket。
2. 打开 [Vercel](https://vercel.com/new)，选择你的仓库并导入。
3. 在 `Environment Variables` 中添加：
   - `ANTHROPIC_API_KEY` = 你的 Anthropic Key
4. 直接点击 `Deploy`，等待构建完成即可。

首次部署成功后，后续每次推送代码会自动触发重新部署。

### 方式二：一键按钮部署

把下面链接中的 `<YOUR_REPO_URL>` 换成你的仓库 HTTPS 地址后直接打开：

```text
https://vercel.com/new/clone?repository-url=<YOUR_REPO_URL>
```

例如：

```text
https://vercel.com/new/clone?repository-url=https://github.com/yourname/review-generator-next
```

### 部署后检查

- 访问线上地址，打开首页并完整走一遍“选择菜品 -> 生成文案”流程。
- 若出现 `缺少 ANTHROPIC_API_KEY`，说明环境变量未配置或配置后未重新部署。
- 修改环境变量后可在 Vercel 项目里点击 `Redeploy` 立即生效。
