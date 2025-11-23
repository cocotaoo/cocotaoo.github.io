# 词组学习助手 - 部署指南

这是一个基于React和TypeScript开发的词组学习助手网站，可以帮助用户高效学习和记忆英语词组。本指南将详细说明如何在GitHub上部署这个网站。

## 前提条件

- [Node.js](https://nodejs.org/) (v16或更高版本)
- [npm](https://www.npmjs.com/)、[yarn](https://yarnpkg.com/) 或 [pnpm](https://pnpm.io/)
- [Git](https://git-scm.com/)
- GitHub账号

## 本地开发

1. 克隆仓库

```bash
git clone <your-repository-url>
cd vocabulary-learning-assistant
```

2. 安装依赖

使用npm:
```bash
npm install
```

使用yarn:
```bash
yarn install
```

使用pnpm:
```bash
pnpm install
```

3. 启动开发服务器

```bash
npm run dev
# 或
yarn dev
# 或
pnpm dev
```

应用将在 http://localhost:3000 启动。

## 构建项目

在部署前，确保项目可以正常构建：

```bash
npm run build
# 或
yarn build
# 或
pnpm build
```

构建后的文件将生成在`dist`目录中。

## GitHub Pages 部署方法

### 方法1：使用GitHub Pages手动部署

1. 确保项目使用了HashRouter（当前项目已配置）

2. 修改`package.json`，添加`homepage`字段：

```json
"homepage": "https://<your-username>.github.io/<your-repository-name>"
```

3. 构建项目

```bash
npm run build
```

4. 将`dist`目录部署到GitHub Pages：

可以使用`gh-pages`包简化这个过程：

```bash
npm install -g gh-pages
gh-pages -d dist
```

### 方法2：使用GitHub Actions自动部署

1. 在项目根目录创建`.github/workflows/deploy.yml`文件：

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [ main ]  # 或 master，根据您的主分支名称调整

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v3

      - name: Set up Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '16'

      - name: Install dependencies
        run: npm install

      - name: Build the project
        run: npm run build

      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./dist
```

2. 提交并推送这个 workflow 文件到GitHub

3. 在GitHub仓库的设置中，启用GitHub Pages：
   - 转到Settings > Pages
   - 在Source选项中，选择`gh-pages`分支和`/(root)`目录
   - 点击Save按钮

## 验证部署

部署完成后，等待几分钟，然后访问以下URL检查您的网站是否正常运行：

```
https://<your-username>.github.io/<your-repository-name>
```

## 常见问题及解决方案

### 问题1：页面加载后为空白

**解决方案**：
- 确保使用了HashRouter而不是BrowserRouter（当前项目已正确配置）
- 检查`vite.config.ts`中的`base`配置是否正确设置为相对路径
- 确认`index.html`中的`base`标签设置正确

### 问题2：资源文件加载失败

**解决方案**：
- 确保所有资源URL使用相对路径
- 检查构建配置中的`base`选项

### 问题3：路由不能正常工作

**解决方案**：
- 确保使用了HashRouter（当前项目已正确配置）
- 检查路由定义是否正确

## 功能特点

- 词组学习卡片系统
- 多样化学习模式（选择题、填空题、拼写题）
- 基于记忆曲线的智能复习
- 学习进度跟踪和统计
- 学习集管理
- 支持导入/导出词组
- 深色/浅色主题切换
- 响应式设计，适配不同设备

## 技术栈

- React 18+
- TypeScript
- Tailwind CSS
- Framer Motion (动画效果)
- Recharts (数据可视化)
- React Router (路由)
- Sonner (通知组件)
- Vite (构建工具)

## 许可证

MIT