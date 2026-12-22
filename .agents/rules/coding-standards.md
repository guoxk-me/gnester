---
description: Core coding standards for readable, maintainable NestJS TypeScript microservice code in gnester.
---

# 编码规范（可读易改、高内聚低耦合）

## 核心原则

- **可读易改优先**：优先编写清晰直观的代码。单次使用的简单逻辑就地书写，不为简单字段映射或假设的未来场景制造过度抽象。
- **高内聚、低耦合**：按进程与边界职责组织代码——契约归 `src/contracts/`、网关适配器归 `gateway/`、微服务业务归 `service/`，依赖通过调用方 Port 反转。
- **收敛修改范围**：只改当前任务需要的文件，不顺手重构无关示例模块或做大面积无关格式化。

## 命名与 TypeScript 约束

- 文件采用 `kebab-case`（如 `demo-greeting.port.ts`、`nats-demo-greeting.adapter.ts`）；类与接口 `PascalCase`（不加 `I` 前缀）；变量/方法 `camelCase`；常量 `UPPER_SNAKE_CASE`。
- 项目 `tsconfig.json` 采用 `module: nodenext` / `target: ES2023` / `strictNullChecks: true`（尽管 `noImplicitAny: false`，仍要求**严禁使用 `any`**，未知数据用 `unknown` + 显式校验）。
- Controller 方法与 Service 公开方法必须显式声明返回类型；DTO 与实体的不可变字段使用 `readonly`。
- 禁止使用 `console.log`，统一使用 NestJS `Logger`；严禁在日志中记录请求 payload、密码或凭据。
- 注释仅解释**为什么（RPC 边界、超时策略、过渡期决策、并发约束）**，不复述代码字面逻辑；删除能力时同步清理旧契约、死代码与失效测试。
