---
name: add-nats-service-endpoint
description: >-
  Guides adding a versioned HTTP Gateway -> NATS Core -> standalone NestJS
  microservice capability in gnester with framework-free contracts, caller-owned
  Port/Adapter, x-request-id propagation, bounded timeouts, and architecture
  verification. Use when creating a new cross-process RPC endpoint or service
  subject in gnester.
---

# 新增 NATS 跨进程微服务接口（Gnester）

## Prerequisites

- 确定领域名、版本化 subject（`gnester.<domain>.v1.<action>`）、HTTP 版本化路径（如 `/v1/<domain>/...`）、入参/出参字段白名单与合理超时时间。
- 参考标准样板：[src/contracts/demo-greeting.contract.ts](../../../src/contracts/demo-greeting.contract.ts) 与 `src/examples/demo-greeting/{gateway,service}/`。

## Steps

1. **定义无框架版本化契约（`src/contracts/`）**：
   - 导出 subject 常量与请求/响应类型，严禁导入任何 NestJS 或数据库框架包。
2. **实现独立微服务侧处理器（`service/` + `src/processes/`）**：
   - 定义 `class-validator` 消息 DTO（字段白名单 + 拒绝多余字段）。
   - 使用 `@MessagePattern(SUBJECT)` 实现处理器与 Service，显式声明公开方法返回类型，禁止暴露 HTTP 端口或导入 Gateway 私有实现。
   - 若新增独立进程入口，复用 `NestFactory.createMicroservice(..., Transport.NATS)`、queue group 与统一 RPC 管道/拦截器/异常过滤器，并在 `package.json` 及构建校验脚本同步登记。
3. **实现 Gateway 侧 Port、NATS Adapter 与 HTTP 路由（`gateway/`）**：
   - 定义调用方 `Port` 抽象，HTTP Controller **只注入 Port**。
   - 实现 `Nats*Adapter`：通过 `ClientProxy.send` 发起请求，透传 UUID v4 `x-request-id` NATS header，施加有界超时，按白名单校验返回字段，并将传输/超时故障转换为稳定 HTTP 503。
4. **编写单元测试与隔离 NATS E2E**：
   - Gateway 单测替换 `Port` 验证路由与错误转换；Service 单测验证业务与 DTO 校验。
   - E2E 测试通过 `scripts/run-with-nats-server.mjs` 在隔离 broker 上验证完整 HTTP → NATS → Service 链路与 `x-request-id` 回传。

## Verification Gate

1. 静态、单测与架构守卫全过：
   ```sh
   pnpm run format:check && pnpm run lint:check && pnpm run typecheck && pnpm run test && pnpm run build && pnpm run verify:artifact && pnpm run verify:architecture
   ```
2. 本机具备 `nats-server`（或配置了 `NATS_SERVER_BIN`）时，执行隔离 broker 门禁：
   ```sh
   pnpm run verify:demo-service-start && pnpm run test:e2e
   ```

## Common Pitfalls

- 在 `src/contracts/` 导入 `@nestjs/common` 或 `class-validator`，导致 `verify:architecture` 失败。
- Gateway 控制器直接注入 `ClientProxy` 或直接导入 Service 实现，破坏 Port 边界与架构守卫。
- 在 RPC 拦截器打印整个 payload，或在异常过滤器中把原始 `Error.stack` 经 NATS 返回给调用方。
- 在本机测试时连到手工启动的 `localhost:4222` 开发 broker，而不是走 `run-with-nats-server.mjs` 隔离启动。
