# Gnester

> NestJS 11 HTTP Gateway + NATS Core 独立微服务架构模板（`NodeNext` / TypeScript ES2023 / Jest / ESLint / Prettier）。
> 本文件与 `.agents/` 面向**业务与微服务开发**；模板演进与维护说明见 [docs/template-maintenance.md](docs/template-maintenance.md)。

## 不可违背红线

1. **双进程所有权与依赖方向**：
   - HTTP Gateway（`src/main.ts` / `src/app.module.ts`）拥有公共 HTTP 接口，调用远程能力时**只能依赖调用方 Port**（生产经 NATS Adapter，单测可替换 Port）；
   - 独立微服务（`src/processes/*.main.ts`）仅用 `NestFactory.createMicroservice(..., Transport.NATS)` + `@MessagePattern` + queue group，**不暴露 HTTP 端口，不导入 Gateway 或其私有数据源**；
   - `src/contracts/` 必须**无框架依赖**且显式版本化；每次结构改动须通过 `pnpm run verify:architecture`。
2. **全局 RPC 边界策略**：Gateway 仅接受合法 UUID v4 `x-request-id` 或新生成并透传为 NATS header；远端调用须有界超时、校验响应白名单并将故障映射为稳定 HTTP 503；RPC 拦截器不记录 payload/凭据；RPC 异常过滤器绝不通过 NATS 泄漏堆栈。
3. **隔离 NATS 测试门禁**：依赖 broker 的门禁必须通过 `scripts/run-with-nats-server.mjs` 自动拉起隔离官方 `nats-server`（优先 `NATS_SERVER_BIN`），**严禁复用开发环境 broker**。
4. **类型与日志底线**：`tsconfig.json` 当前 `noImplicitAny: false`，但业务代码**严禁使用 `any`**，Controller 与 Service 公开方法显式声明返回类型；禁止使用 `console.log`，统一使用 NestJS Logger。
5. **配置与数据库迁移**：YAML 配置须经 `class-validator` 校验；主/副 TypeORM 数据源走显式迁移脚本，执行生产迁移前必须取得用户明确确认。

## 先读后写（任务路由）

修改代码前，按任务类型先读取对应 `.agents/rules/` 文件（不依赖工具自动加载）：

| 当前任务 | 必须先阅读 |
| --- | --- |
| 任何代码新增、修改或重构 | [.agents/rules/coding-standards.md](.agents/rules/coding-standards.md)、[.agents/rules/feature-delivery.md](.agents/rules/feature-delivery.md) |
| 新增/调整微服务、Port/Adapter、契约或进程装配 | [.agents/rules/microservice-architecture.md](.agents/rules/microservice-architecture.md) |
| 调整 RPC 边界、配置校验、DTO 或数据库/中间件 | [.agents/rules/rpc-and-config-policy.md](.agents/rules/rpc-and-config-policy.md) |
| 编写 Jest 单测、隔离 NATS E2E 或运行质量门禁 | [.agents/rules/testing.md](.agents/rules/testing.md) |

## Skills（`.agents/skills/`）

| Skill | 触发场景 |
| --- | --- |
| [feature-dev-assistant](.agents/skills/feature-dev-assistant/SKILL.md) | 统筹分析/日常增量/完整微服务开发、查询已有能力与收尾 DoD 反查 |
| [add-nats-service-endpoint](.agents/skills/add-nats-service-endpoint/SKILL.md) | 新增版本化 HTTP Gateway → NATS → 独立微服务接口与契约 |

## 核心验证命令（9 项质量门禁）

- 静态检查：`pnpm run format:check && pnpm run lint:check && pnpm run typecheck`
- 单测、构建与架构守卫：`pnpm run test && pnpm run build && pnpm run verify:artifact && pnpm run verify:architecture`
- 隔离 NATS 门禁（需安装 `nats-server`）：`pnpm run verify:demo-service-start && pnpm run test:e2e`

## 延伸阅读

- 架构说明：[docs/architecture.md](docs/architecture.md) · 配置：[docs/configuration.md](docs/configuration.md) · 数据库：[docs/database.md](docs/database.md)
- 贡献与提交规范：[CONTRIBUTING.md](CONTRIBUTING.md) · 模板维护：[docs/template-maintenance.md](docs/template-maintenance.md)
