# 项目入口指针

## 产品定位与开发依据

SunMoon 是一个以人为客户、以 Agent 为核心生产能力的专业智能体平台。遵循[项目架构总纲](../sunmoonun/docs/总纲/项目架构总纲.md)与[Agent 架构总纲](../sunmoonun/docs/总纲/agent架构总纲.md)。

- 从已确定的用户任务出发，前端、后端与实际调用方同批设计、开发和验收。业务规则由服务端执行。新增接口须说明具体调用方和用途。
- 区分人员岗位与 AI 执行职责。按事项核对权限、资源、交付和费用，派工或服务凭据不赋予客户权益。需本人决定时回原业务办理。
- 本期只运行默认 Agent。长期配置、多 Agent 分工和按需 A2A 协作遵循已定范围。按实际业务验证权限撤回、失败恢复、重复请求和费用记录。

本仓与项目文档仓 `sunmoonun` 并列放置。项目总入口为 [sunmoonun/AGENTS.md](../sunmoonun/AGENTS.md)。

**先读这一份**——我们在建什么、做到哪了：

`../sunmoonun/docs/process/pipeline.md`

**动代码前必读**——代码必须符合的规则（按主题分组）：

`../sunmoonun/docs/design/rules/constraints.md`

违反其中任一条的方案不进入讨论。用法见该文件「怎么用」。

要先了解项目长什么样，读项目总览：

`../sunmoonun/docs/project-guide/overall-architecture.md`

要建什么（需求的真源）：

`../sunmoonun/docs/design/PRD/requirement.md`

任何开发任务都要遵守的通用开发规范：

`../sunmoonun/docs/process/turn/README.md`

开发 Agent 接任务前必须读取通用开发规范里自己那一类的规则：

`../sunmoonun/docs/process/turn/`（PRD、SDD、IMP、UAT 各一份）

涉及人的批准、裁量或终审时，同时读取（人介入、权力表、审批档位）：

`../sunmoonun/docs/process/turn/approvals.md`

不在此复述其中规则。
