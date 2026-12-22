# Gnester 完整微服务开发流程

仅在**完整开发模式**（新增跨进程微服务能力或独立可部署进程）下按此流程推进，按需裁剪。

```text
阶段 1 拓扑与契约设计 ─► 阶段 2 无框架契约定义 ─► 阶段 3 微服务 Handler 实现
  ─► 阶段 4 Gateway Port/Adapter/HTTP ─► 阶段 5 单测与隔离 NATS E2E ─► 阶段 6 九项门禁验收
```

## 阶段 1：拓扑与契约设计
- **必读**：`AGENTS.md`、[capabilities.md](capabilities.md)、[docs/architecture.md](../../../../docs/architecture.md)。
- 明确 subject 命名（`gnester.<domain>.v1.<action>`）、请求/响应白名单结构、超时时间、错误码与 queue group。

## 阶段 2：无框架契约定义（`src/contracts/`）
- 定义纯 TypeScript 契约常量、subject 与消息结构；禁止导入 `@nestjs/*`、`typeorm`、`mongoose` 等任何框架包。

## 阶段 3：微服务 Handler 实现
- 在独立微服务模块实现 DTO（`class-validator`）与 `@MessagePattern` 控制器、Service。
- 确保进程入口注册了同一套全局 RPC 策略（`x-request-id`、`ValidationPipe`、不记 payload 的 RPC Interceptor、白名单 Exception Filter）。

## 阶段 4：Gateway Port、NATS Adapter 与 HTTP 路由
- 在 Gateway 定义调用方 `Port` 接口与 `Nats*Adapter`（传播 `x-request-id` header、有界超时、校验响应白名单、故障转 HTTP 503）。
- HTTP 控制器只注入 `Port`，暴露版本化路由并返回 `x-request-id`。

## 阶段 5：单测与隔离 NATS E2E
- Gateway 单元测试通过替换 `Port` 隔离 broker；微服务单测验证业务逻辑与校验错误。
- 端到端链路测试通过 `scripts/run-with-nats-server.mjs` 启动隔离 broker 验证 HTTP → NATS → Service。

## 阶段 6：9 项质量门禁验收
- 精准格式化变更文件并依次执行：`format:check` → `lint:check` → `typecheck` → `test` → `build` → `verify:artifact` → `verify:architecture` →（本机有 `nats-server` 时）`verify:demo-service-start` & `test:e2e`。
