---
description: Rules for HTTP Gateway vs standalone NATS microservice ownership, framework-free contracts, Port/Adapter seams, and verify:architecture guards in gnester.
---

# 微服务拓扑与依赖方向

## 双进程职责边界

- **HTTP Gateway**（入口 [src/main.ts](../../src/main.ts)，装配根 [src/app.module.ts](../../src/app.module.ts)）：
  - 拥有对外版本化 HTTP 路由，并在 Nest 启动期连接必需的 NATS broker；
  - 调用远程能力时**只依赖调用方拥有的 Port**（参考 [demo-greeting.port.ts](../../src/examples/demo-greeting/gateway/demo-greeting.port.ts)），生产环境绑定 `Nats*Adapter`（`ClientsModule` + `ClientProxy`），单元测试直接替换 Port。
- **独立微服务进程**（入口 [demo-greeting-service.main.ts](../../src/processes/demo-greeting-service.main.ts)）：
  - 通过 `NestFactory.createMicroservice(..., Transport.NATS)` 启动，仅注册 `@MessagePattern` 处理器，**不暴露 HTTP 端口**；
  - 使用 queue group（如 `DEMO_GREETING_NATS_QUEUE_GROUP`）协调多副本竞争消费；
  - 不导入 Gateway 私有实现或其过渡期数据库/Redis 模块。

## 强制架构守卫（`pnpm run verify:architecture`）

由 [scripts/verify-architecture.mjs](../../scripts/verify-architecture.mjs) 强制校验以下 4 条规则：

1. `src/contracts/` **禁止依赖任何框架**（仅允许依赖其他 contract 或 Node 内置模块），且须显式版本化（如 `gnester.<domain>.v1.<action>`）。
2. `platform` 不得依赖 `bootstrap`、`examples` 或 `processes` 装配层。
3. Gateway 实现与 Service 实现只能共享 `contracts`，**严禁互相导入**。
4. `platform` 模块禁止使用 `@Global()`。

## 过渡期边界说明

- 现有 `src/features/` 下的 MySQL/MongoDB/Redis/Schedule 示例仍保留在 Gateway 中，属于已确认的过渡状态（详参 [docs/architecture.md](../../docs/architecture.md)）。新增微服务能力应遵循 `contracts` + `gateway Port/Adapter` + `processes` 独立进程边界，不向新服务反向耦合旧 Gateway 数据源。
