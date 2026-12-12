# 实解智能官网项目规则

## 工作入口

- 续作、核对产品状态或准备验收时，查 `docs/PROJECT-STATE.md` 的相关章节，核实现有分支、源码和实际入口。
- 涉及界面、品牌、内容结构或视觉时，以 `DESIGN.md` 的适用规范为准。
- 修改前检查 Git 状态，保护 `.codegraph/`、`.playwright-cli/`、`output/` 及其他已有未跟踪证据，不为整理工作清理或提交它们。
- 跨模块排查可借助 CodeGraph，按需核对调用点。运行与部署状态以当前配置、命令、浏览器和实际部署证据为准。

## 当前权威

- `DESIGN.md` 是唯一品牌与视觉设计合同。
- `docs/PROJECT-STATE.md` 是当前产品状态、验收摘要与常用验证入口。
- `config/public-identity.ts`、`config/service-method.ts`、
  `config/public-project-cases.json`、`config/public-content.ts` 是公开身份、
  服务方法、项目事实与共享内容的源代码权威。
- Git 提交、构建或 HTTP 200 不单独证明线上页面、爬虫可见性、表单投递、
  Vercel 发布或真实客户路径可用；相关结论必须绑定对应真实入口和回执。

## 改动与完成边界

- 只修改当前任务需要的最小路径；不恢复已退役的 DevfolioX、摄影、主题、
  配置编辑器或历史内容系统。
- 不发明客户身份、项目结果、指标、评价、Logo 或公开事实；公开内容必须来自
  已审核配置，或先经过单独事实与隐私确认。
- UI 改动按 `DESIGN.md` 的桌面/移动规则做真实浏览器检查；后台、发布、联系
  表单、外部消息、Git push 和部署分别需要明确授权。
- 状态变化只更新 `docs/PROJECT-STATE.md` 的当前快照，不把逐次命令日志和历史
  过程继续堆入启动入口；详细证据保留在测试、浏览器产物、部署记录或 Git 中。

<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
