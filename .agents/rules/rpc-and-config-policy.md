---
description: Rules for global RPC boundary policy, x-request-id tracing, ValidationPipe, YAML config validation, and TypeORM migrations in gnester.
---

# RPC 边界、配置与数据库策略

## 全局 RPC 边界策略（生产启动与真实 broker 测试保持一致）

参考 [configure-http-application.ts](../../src/bootstrap/http/configure-http-application.ts) 与 [configure-demo-greeting-service.ts](../../src/processes/configure-demo-greeting-service.ts)：

1. **请求追踪（`x-request-id`）**：Gateway 仅接受合法 UUID v4 格式的入站 `x-request-id`，否则生成新 UUID v4；同时写入 HTTP 响应头并作为 NATS header 透传至微服务。
2. **有界超时与故障映射**：每次远端 NATS 请求必须配置明确超时、校验响应白名单，并将 broker/传输故障映射为稳定 HTTP 503。
3. **严格输入校验**：`ValidationPipe` 开启 DTO 转换、字段白名单与拒绝未知字段（`forbidNonWhitelisted`），校验失败抛出稳定 RPC 校验错误。
4. **最小日志与脱敏异常**：RPC 拦截器仅记录 subject、outcome、request ID 与耗时，**绝不记录 payload 或凭据**；RPC 异常过滤器仅返回白名单错误对象，**绝不通过 NATS 泄漏错误堆栈**。

## 配置与持久化规范

- 配置存放在 `config/*.yaml`，通过配置加载器读取并经 `class-validator` 校验；业务代码统一注入 `ConfigService` 读取，不散落裸读 `process.env`。
- TypeORM 实体字段标注清晰 `comment`，使用 `@InjectRepository(Entity)`；表结构变更使用显式迁移命令（主库 `pnpm migration:*`、副库 `pnpm migration:secondary:*`），不在生产启用自动同步。
- 业务异常优先使用标准 NestJS 异常或白名单 RPC 错误；所有 `async/await` 路径确保无未处理 Promise rejection。
