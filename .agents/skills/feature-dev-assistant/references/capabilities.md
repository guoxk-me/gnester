# Gnester 公共能力与样板速查表

新增微服务接口或基础设施能力前，先参照下表已有实现，避免破坏边界或重复设计。

| 场景 | 已有能力与源码路径 | 使用边界 |
| --- | --- | --- |
| 无框架版本化契约样板 | [src/contracts/demo-greeting.contract.ts](../../../../src/contracts/demo-greeting.contract.ts) | 仅允许依赖其他契约或 Node 内置模块；subject 显式带版本号（`v1`） |
| HTTP 启动与全局策略 | [src/bootstrap/http/configure-http-application.ts](../../../../src/bootstrap/http/configure-http-application.ts) | 统一注册 HTTP 校验、追踪头与基础策略 |
| Gateway Port 与 NATS Adapter | [demo-greeting.port.ts](../../../../src/examples/demo-greeting/gateway/demo-greeting.port.ts) · [nats-demo-greeting.adapter.ts](../../../../src/examples/demo-greeting/gateway/nats-demo-greeting.adapter.ts) | Gateway 控制器仅依赖 Port；Adapter 负责超时、白名单校验与 503 映射 |
| 独立微服务进程与引导 | [demo-greeting-service.main.ts](../../../../src/processes/demo-greeting-service.main.ts) · [configure-demo-greeting-service.ts](../../../../src/processes/configure-demo-greeting-service.ts) · [demo-greeting-service.options.ts](../../../../src/processes/demo-greeting-service.options.ts) | `NestFactory.createMicroservice(..., Transport.NATS)` + queue group，无 HTTP 端口 |
| RPC 校验 / 日志 / 脱敏异常 | [demo-greeting-rpc-validation.pipe.ts](../../../../src/examples/demo-greeting/service/demo-greeting-rpc-validation.pipe.ts) · [demo-greeting-rpc.interceptor.ts](../../../../src/examples/demo-greeting/service/demo-greeting-rpc.interceptor.ts) · [demo-greeting-rpc-exception.filter.ts](../../../../src/examples/demo-greeting/service/demo-greeting-rpc-exception.filter.ts) | 生产启动与真实 broker 测试共享同一套边界策略 |
| 隔离 NATS 测试包装脚本 | [scripts/run-with-nats-server.mjs](../../../../scripts/run-with-nats-server.mjs) | 自动启动隔离官方 `nats-server`，优先 `NATS_SERVER_BIN`，严禁复用开发 broker |
| 架构与产物自动守卫 | [scripts/verify-architecture.mjs](../../../../scripts/verify-architecture.mjs) · [scripts/verify-build-artifact.mjs](../../../../scripts/verify-build-artifact.mjs) · [scripts/verify-demo-service-start.mjs](../../../../scripts/verify-demo-service-start.mjs) | 校验 4 条架构边界规则、编译产物入口与独立服务启动 |
| 过渡期数据与中间件示例 | `src/features/`（`demo-config`、`demo-database`、`demo-mongodb`、`demo-multi-database`、`demo-multi-mongodb`） | 暂留 Gateway 装配参考，不向新微服务反向耦合 |
