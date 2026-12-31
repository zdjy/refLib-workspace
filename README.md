# refLib

**refLib：裁判学习资源、资料共享的平台**

本仓为 `refLib` 项目的知识空间，集中维护需求、设计、技术方案、开发规则和任务进度。业务源码放在同级独立仓库 `reflib-app`，本仓前端仅服务于知识资料展示与编辑。

先读 [项目介绍](src/content/00-开始阅读/01-项目介绍.md)。在本目录启动 Agent，可说：**“我刚加入 refLib，带我开始。”**

## 当前状态

- **项目定位**：主要面向篮球裁判的学习资源与资料共享平台，支持篮球裁判随时随地打开平台访问学习资料，进行文档在线阅读与下载、在线视频与音频查看。
- **工程结构**：知识空间 `reflib-workspace` 与同级独立业务仓库 `reflib-app` 分离；`reflib-app` 当前为空仓挂载，尚未开始业务功能编码。
- **范围与选型状态**：首期范围暂未定，等待后续需求确认流程。技术偏好已登记（前端 Vue，HTTP 请求倾向 `axios`、`alova` 或 `ofetch`；后端 Java 或 Node.js 框架，中间件倾向 Drizzle 或 Prisma；数据库 MySQL 或 PostgreSQL），偏好不等于最终选型确认。
- **品牌素材**：站点文字标识已更新为 `refLib`，`public/brand/` 与 `public/favicon.svg` 品牌图片素材待提供后替换并运行 `npm run media:manifest`。
- **推进模式**：采用 Spec 模式（`Doc → Tasks → Changes → Preview → Verify → Summary`），详见 [project-workflow.md](harness/rules/project-workflow.md)。

## 本地打开知识站

需要 Node.js 22.12+（兼容 Vite 7）。只读查阅 Markdown 资料无需启动服务。

```sh
npm ci
npm run workspace:init
npm run dev
```

打开终端显示的本机回环地址。网页端“空间配置 → 配置中心”用于管理本机工程路径与角色（写入 `code/projects.local.json`，不入库）；文档与媒体编辑需通过“本地编辑 → 授权连接当前空间”或浏览器文件夹授权。详见 [连接与授权说明](src/content/06-空间配置/02-连接与授权说明.md) 与 [本地编辑与媒体](src/content/00-开始阅读/03-Workspace指南/02-本地编辑与媒体.md)。

## 开发与验证入口

从 [AGENTS.md](AGENTS.md) 读取规则；阶段与授权边界见 [project-workflow.md](harness/rules/project-workflow.md)，协作与技能路由见 [harness/README.md](harness/README.md)。

| 命令 | 用途 |
| --- | --- |
| `npm run knowledge:find -- 关键词` | 定位当前权威正文 |
| `npm run knowledge:catalog` | 内容更新后生成知识目录 |
| `npm run check:content` | 内容、链接与目录检查 |
| `npm run knowledge:lint` | 只读知识健康巡检 |
| `npm run workspace:check` | 本机工程引用路径与配置校验 |
| `npm run template:check` | 检测模板拥有路径相对基础版本的本地漂移 |
| `npm run check` | 空间结构、模板漂移、规则、内容、媒体与构建综合检查 |
| `npm run build` | 类型检查并输出静态站点 `dist/` |

## 模板来源与维护

基于官方模板 <https://gitee.com/panda-ai/ai-workspace-v2> 基础版本 `v0.2.81`（本地只读模板仓导入提交 `0ef132b`）初始化，模板自带的示例资料与历史记录不作为 `refLib` 的项目事实。

`.template-version.json` 登记官方模板地址与基础标签 `v0.2.81`；本机通过环境变量 `AI_WORKSPACE_TEMPLATE_REPO` 读取只读本地模板源完成漂移检查。项目资料维护在 `src/content/`，项目专属规范在 `harness/rules/project-*.md`，任务卡在 `harness/tasks/`，自有技能在 `.agents/skills/`，定制脚本在 `tools/`，不直接修改模板受管代码与 `package.json`。业务工程引用说明见 [code/README.md](code/README.md)。
