---
name: feature-dev-assistant
description: >-
  Orchestrates HTTP Gateway and NATS microservice feature development, daily
  incremental edits, and read-only reviews in gnester. Selects the working mode,
  checks existing contracts/Port/Adapter/RPC primitives first, routes to
  add-nats-service-endpoint, and runs a final DoD audit. Use for any non-trivial
  microservice endpoint, contract, config, database, or review task in gnester.
---

# Gnester 微服务开发小助手

## 1. 先选模式

| 模式 | 触发示例 | 行为 |
| --- | --- | --- |
| **分析/审查模式** | `/plan`、review、先分析、评估拓扑方案 | 只读核查契约、进程边界与 RPC 策略，**不修改文件** |
| **日常增量模式** | 改字段、补校验、调配置、修 Bug、补单测 | 定位对应模块 → 按 [feature-delivery.md](../../rules/feature-delivery.md) 查联动项 → 实施验证；**不贴完整阶段清单** |
| **完整开发模式** | 新增跨进程 Gateway → NATS → 微服务能力或独立服务进程 | 按 [references/pipeline.md](references/pipeline.md) 分阶段推进，按需裁剪 |

## 2. 先读后写（防重复造轮子与破坏架构边界）

1. 先查阅 [references/capabilities.md](references/capabilities.md)，复用现有无框架契约结构、调用方 Port/NATS Adapter、全局 RPC 校验/拦截/异常策略与隔离 `nats-server` 测试框架。
2. 新增跨进程 NATS 接口时，按 [add-nats-service-endpoint](../add-nats-service-endpoint/SKILL.md) 逐步实施。

## 3. 确认门边界

- **直接执行**：检索代码、复用契约/Port/RPC 模板、补齐单测与 E2E、运行静态检查、架构守卫与单测。
- **先确认再写入**：破坏性契约/subject 版本变更、新增独立微服务进程、引入 `@EventPattern` 或 RPC 认证/授权 Guard、迁移过渡期 Gateway 数据库模块、或执行生产数据库迁移（生产操作必须单独确认）。

## 4. 结束前反向自查（DoD）

收尾前对照改动逐项反查（如实标出“已完成 / 不适用 / 未验证”）：

- [ ] **拓扑与边界**：`src/contracts/` 无框架且显式版本化；Gateway 与 Service 互不导入实现；通过 `pnpm run verify:architecture`
- [ ] **RPC 边界策略**：UUID v4 `x-request-id` 透传、有界超时与 503 映射、响应白名单、日志无 payload/凭据、异常不泄堆栈
- [ ] **代码质量**：无 `any`、无 `console.log`、公开方法有显式返回类型
- [ ] **质量门禁**：已运行静态检查、单测、构建、产物校验与架构守卫；如实说明隔离 NATS 门禁（`verify:demo-service-start` / `test:e2e`）执行结果或环境限制
