---
description: Rules for Jest unit tests, isolated NATS server E2E, ESLint/Prettier formatting, and the 9 quality gates in gnester.
---

# 测试、检查与 9 项质量门禁

## 9 项质量门禁顺序

| 类别 | 命令 | 说明 |
| --- | --- | --- |
| 静态格式与规范 | `pnpm run format:check` · `pnpm run lint:check` · `pnpm run typecheck` | Prettier + ESLint + `tsconfig.build.json` 校验 |
| 单测与构建产物 | `pnpm run test` · `pnpm run build` · `pnpm run verify:artifact` | Jest 单测（`*.spec.ts`）与编译产物校验 |
| 架构依赖守卫 | `pnpm run verify:architecture` | 强制校验 `contracts`/`gateway`/`service`/`platform` 边界 |
| 隔离 NATS 门禁 | `pnpm run verify:demo-service-start` · `pnpm run test:e2e` | 通过 `scripts/run-with-nats-server.mjs` 启动隔离官方 broker 验证 |

## 测试编写与环境约定

- **聚焦单测**：Gateway 控制器与业务单测通过替换 Port 隔离 NATS 网络，运行单个用例：`pnpm run test -- src/path/to/file.spec.ts`。
- **隔离 Broker 原则**：所有依赖 NATS 的验证必须通过 [scripts/run-with-nats-server.mjs](../../scripts/run-with-nats-server.mjs) 启动独立临时 `nats-server`（优先读取 `NATS_SERVER_BIN`，否则查 `PATH`），**严禁连接开发者手工启动的 broker**。
- **精准格式化**：新增或修改 `docs/**/*.md` 或源码后，可用 `pnpm exec prettier --write <变更文件>` 精准格式化，再运行 `pnpm run format:check` 核实全量通过。
- 提交信息遵循 Conventional Commits（首行 ≤ 100 字符，`<type>(<scope>): <subject>`）。
