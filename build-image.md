# tpl 三组件构建入口

按照 [构建配方](../sunmoonun/infrastructure/build/build.yaml) 从各子仓的固定提交取源码。下表路径相对于子仓根目录。

| 子仓 | 构建上下文 | Dockerfile 相对上下文路径 | 阶段 |
| --- | --- | --- | --- |
| tpl-backend | app | Dockerfile | runtime |
| tpl-web-frontend | . | mybuild/Dockerfile | run-minimal |
| tpl-admin-frontend | . | mybuild/Dockerfile | run-minimal |

API、Worker、Scheduler 和 Migration 共用后端镜像。部署只引用固定摘要。构建参数、源版本与镜像锁由平台统一管理，参见 [构建说明](../sunmoonun/infrastructure/build/README.md)。
