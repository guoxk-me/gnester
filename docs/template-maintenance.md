# 模板自身维护指南（Maintainers Only）

> 本文件仅面向维护 `gnester` 模板仓库本身的作者。使用本模板开发业务与微服务请阅读 [AGENTS.md](../AGENTS.md) 与 [docs/architecture.md](architecture.md)。

## 1. 过渡期现状与演进边界

- `gnester` 当前处于原生 NestJS + NATS 微服务增量演进阶段：
  - `src/contracts/`、`src/examples/demo-greeting/` 与 `src/processes/` 展示目标微服务边界；
  - `src/features/` 下的 MySQL、MongoDB、Redis、BullMQ 与定时任务示例暂留于 Gateway，便于独立验证多数据源与中间件能力，不代表最终微服务所有权模型。
- 与 `gnester-lite` 独立演进（`gnester-lite` 采用 Native ESM + Zod + Vitest + Oxlint；本仓仍使用 `NodeNext` + Jest + ESLint + `class-validator`）。跨仓长期统一规划见 `g-cli/docs/plans/unified-g-stack-roadmap.md`。

## 2. `g-cli` 与架构守卫维护

- `g-cli` 通过 `gh:guoxk-me/gnester#dev` 拉取本模板（默认来源分支为 `dev`）。
- 调整进程入口、目录结构或打包产物路径时，同步更新并验证：
  - [scripts/verify-architecture.mjs](../scripts/verify-architecture.mjs)
  - [scripts/verify-build-artifact.mjs](../scripts/verify-build-artifact.mjs)
  - [scripts/verify-demo-service-start.mjs](../scripts/verify-demo-service-start.mjs)

## 3. 规范防漂移同步清单

| 模板变更类型                          | 必须同步检查                                                                                                                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 调整架构守卫、进程入口或 RPC 边界策略 | [AGENTS.md](../AGENTS.md) · [.agents/rules/microservice-architecture.md](../.agents/rules/microservice-architecture.md) · [.agents/rules/rpc-and-config-policy.md](../.agents/rules/rpc-and-config-policy.md) |
| 新增可复用微服务基础设施或示例模式    | [.agents/skills/feature-dev-assistant/references/capabilities.md](../.agents/skills/feature-dev-assistant/references/capabilities.md)                                                                         |
| 变更门禁脚本或 Node/pnpm 版本         | [AGENTS.md](../AGENTS.md) · [CONTRIBUTING.md](../CONTRIBUTING.md) · [.agents/rules/testing.md](../.agents/rules/testing.md)                                                                                   |
