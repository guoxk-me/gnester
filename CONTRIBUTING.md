# Contributing / 参与贡献

使用 Node.js 24、pnpm 11，以及官方 `nats-server` 二进制（当前过渡期 Gateway 装配还需要本地 MySQL 与 Redis）。

## Local Development / 启动运行拓扑

```sh
pnpm install --frozen-lockfile
# 终端 1：启动 NATS broker
nats-server -a 127.0.0.1 -p 4222
# 终端 2：启动独立微服务进程
pnpm run start:demo-service:dev
# 终端 3：启动 HTTP Gateway
pnpm run start:dev
```

## Quality Gates / 提交前检查

```sh
pnpm run format:check
pnpm run lint:check
pnpm run typecheck
pnpm run test
pnpm run build
pnpm run verify:artifact
pnpm run verify:architecture
pnpm run verify:demo-service-start   # 需本机可用 nats-server
pnpm run test:e2e                    # 需本机可用 nats-server
```

## Conventions / 开发与提交规范

- 遵循 [AGENTS.md](AGENTS.md) 与 `.agents/` 下的微服务规则及 Skills；模板维护说明见 [docs/template-maintenance.md](docs/template-maintenance.md)。
- 跨进程契约必须无框架且版本化（`src/contracts/`），Gateway 与微服务实现禁止互相导入。
- 提交信息使用 Conventional Commits（首行 ≤ 100 字符），如 `feat(contracts): add v1 billing summary subject`。支持类型：`feat`、`fix`、`docs`、`style`、`refactor`、`perf`、`test`、`build`、`ci`、`chore`、`revert`。
