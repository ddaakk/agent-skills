# Agent Skills

[English](README.md) | [한국어](README.ko.md) | **中文** | [日本語](README.ja.md)

---

AI 编程代理的技能集合。技能是扩展代理功能的打包指令和脚本。

技能遵循 [Agent Skills](https://agentskills.io/) 格式。

> **注意：** 本仓库是从 [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) fork 而来，并针对纯 React.js 项目进行了定制。

## 与原版的变更

本 fork 从 react-best-practices 技能中移除了 Next.js 相关内容。如果您的团队只使用 React.js（不使用 Next.js），混合的框架模式可能导致 AI 代理生成不一致的代码。

| 原始模式 | 转换为 |
|---------|-------|
| `next/dynamic` | `React.lazy()` + `Suspense` |
| Next.js `optimizePackageImports` | Vite 插件 (`vite-plugin-optimize-barrel-imports`) |
| Next.js `after()` API | `on-finished` 包 / Express 事件模式 |

**对 LLM 的好处：**
- 没有无关框架模式的干净上下文
- 更一致的代码生成
- 无需"不要使用 Next.js"等条件指令

## 可用技能

### react-best-practices

来自 Vercel 工程团队的 React 性能优化指南。包含 8 个类别中的 40 多条规则，按影响程度排序优先级。

**使用场景：**
- 编写新的 React 组件时
- 实现数据获取（客户端或服务器端）
- 审查代码性能问题
- 优化包体积或加载时间

**涵盖类别：**
- 消除瀑布流（Critical）
- 包体积优化（Critical）
- 服务器端性能（High）
- 客户端数据获取（Medium-High）
- 重渲染优化（Medium）
- 渲染性能（Medium）
- JavaScript 微优化（Low-Medium）

### web-design-guidelines

审查 UI 代码是否符合 Web 界面最佳实践。使用 100 多条规则检查您的代码，涵盖可访问性、性能和用户体验。

**使用场景：**
- "审查我的 UI"
- "检查可访问性"
- "审计设计"
- "审查 UX"
- "检查我的网站是否符合最佳实践"

**涵盖类别：**
- 可访问性（aria-labels、语义化 HTML、键盘处理程序）
- 焦点状态（可见焦点、focus-visible 模式）
- 表单（自动完成、验证、错误处理）
- 动画（prefers-reduced-motion、compositor 友好变换）
- 排版（弯引号、省略号、tabular-nums）
- 图片（尺寸、延迟加载、alt 文本）
- 性能（虚拟化、布局抖动、preconnect）
- 导航和状态（URL 反映状态、深度链接）
- 深色模式和主题（color-scheme、theme-color meta）
- 触摸和交互（touch-action、tap-highlight）
- 语言环境和 i18n（Intl.DateTimeFormat、Intl.NumberFormat）

### vercel-deploy-claimable

即时部署应用程序和网站到 Vercel。专为 claude.ai 和 Claude Desktop 设计，可直接从对话中进行部署。部署是"可认领的" - 用户可以将所有权转移到自己的 Vercel 账户。

**使用场景：**
- "部署我的应用"
- "部署到生产环境"
- "上线"
- "部署并给我链接"

**功能：**
- 从 `package.json` 自动检测 40 多个框架
- 返回预览 URL（在线网站）和认领 URL（转移所有权）
- 自动处理静态 HTML 项目
- 从上传中排除 `node_modules` 和 `.git`

**工作原理：**
1. 将项目打包成 tarball
2. 检测框架（Vite、Astro 等）
3. 上传到部署服务
4. 返回预览 URL 和认领 URL

**输出：**
```
部署成功！

Preview URL: https://skill-deploy-abc123.vercel.app
Claim URL:   https://vercel.com/claim-deployment?code=...
```

## 安装

```bash
npx add-skill ddaakk/agent-skills
```

## 使用方法

安装后技能自动可用。代理检测到相关任务时会使用相应技能。

**示例：**
```
部署我的应用
```
```
审查这个 React 组件的性能问题
```

## 技能结构

每个技能包含：
- `SKILL.md` - 代理指令
- `scripts/` - 自动化辅助脚本（可选）
- `references/` - 支持文档（可选）

## 许可证

MIT
