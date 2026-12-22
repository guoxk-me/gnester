---
description: Change-impact delivery checklist and confirmation gates for daily and full-feature microservice work in gnester.
---

# 关联交付与确认门

## 按改动类型自动检查（存在影响才同步，尊重用户限定范围）

| 当你修改了 | 必须同时检查 |
| --- | --- |
| `src/contracts/` 契约或 subject | Gateway Port、NATS Adapter（响应白名单与超时）、微服务 `@MessagePattern` handler、对应 DTO 与单测/E2E |
| 新增或调整微服务进程入口 | `src/processes/*.main.ts`、`package.json` 启动脚本、构建产物校验（`verify:artifact`）与 `verify:architecture` |
| 修改 RPC 管道、拦截器或异常过滤器 | 生产进程配置（`configure-*-service.ts`）与真实 broker 测试保持注册同一套策略 |
| 修改配置结构或环境变量 | `config/*.yaml`、配置 loader 与 `class-validator` 校验类、`docs/configuration.md` |
| 修改 TypeORM 实体或数据库结构 | 对应主/副数据源显式迁移脚本（`migration:*` / `migration:secondary:*`）与回退验证 |
| 调整跨目录导入或模块封装 | `pnpm run verify:architecture` 依赖方向守卫 |

## 确认门（默认执行 vs 必须先确认）

| 操作类型 | 行为 |
| --- | --- |
| 检索源码、复用契约/Port/RPC 策略模式、补齐单测与 E2E、运行静态检查与架构守卫 | **直接执行** |
| 破坏性 NATS subject / 契约版本变更、新增独立可部署进程或引入新中间件依赖 | **先确认** |
| 新增 `@EventPattern` 事件流、RPC 认证/授权 Guard，或迁移过渡期 Gateway 数据库模块归属 | **先确认**（当前实现仅在具体需求明确后引入） |
| 对生产数据库执行迁移或变更 | **必须单独取得用户明确确认** |

## 禁止默默省略

- 交付汇报必须明确区分：**已运行的门禁**与**因环境缺少 `nats-server` / MySQL / Redis 而未执行的门禁**，不可把单测当成真实 broker E2E 结论。
