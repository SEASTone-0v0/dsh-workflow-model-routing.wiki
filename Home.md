# 运行模式与团队路由 · 文档 Wiki

**DSH Workflow Model Routing**（中文名：**运行模式与团队路由**）是一个 DeepSeek Harness 插件，用执行模式、专业角色和显式的 primary / backup / upgrade 路线来管理多 Agent 协作中的模型选择。当前文档版本：**v2.6.4**。

> 本 Wiki 依据仓库 [`docs/user-manual/`](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/tree/main/docs/user-manual) 的十一章中文说明书整理，并补充构建、安全与项目入口。仓库源文件仍是最终依据；如果 Wiki 与仓库不一致，以仓库为准。

## 一分钟理解

- **四个执行模式**（经济、普通、性能、穷鬼）分别保存 Lead、角色与协作草稿；**授权列表是全局共享的**。
- **保存不等于启用**：保存只写草稿；启用才切换当前模式、生成活动快照，并写入今后主会话的 Lead 默认路线。
- **主用、备用、升级都是显式选择**：插件不会在失败后自动故障切换，也不会按复杂度自动升级。
- **目录可见、已授权、连接测试通过、真实生成成功**是四种不同的状态。
- **任务记录、Agent 执行、业务验收是三件事**：`completed` 不等于验收通过。

## 文档目录

| 章 | 页面 | 内容 |
| --- | --- | --- |
| 1 | [阅读指南与快速开始](Reader-Guide) | 这套配置解决什么问题、入口在哪、最短安全路径、四种模式 |
| 2 | [主会话与派工控制](Main-Control) | Lead 默认路线、`role_subagent` 入口、插件并发上限 |
| 3 | [模型与角色中心](Role-Center) | 十四个内置角色、独立审查员配对、隐私边界、协作身份与协作建议 |
| 4 | [模型配置](Model-Configuration) | 全局授权、能力缓存、推理档位、连接测试、分层 |
| 5 | [保存、启用与恢复预设](Save-and-Enable) | 页面状态、保存与启用的区别、活动快照、复制与恢复预设、409 冲突 |
| 6 | [AI 一键配置与推荐](AI-Assistant) | 一键配置/推荐的实际行为、异步任务、超时与任务丢失 |
| 7 | [故障排查](Troubleshooting) | 保存全部草稿、启用校验失败、常见故障对照与排查证据 |
| 8 | [SSS 协作网络](SSS-Network) | 从用户请求到专业角色：35 个节点、三种分层视图、交互操作 |
| 9 | [任务生命周期](Task-Lifecycle) | SCHED → ROUTE → SPAWN → CLAIM、执行位、成果回传与最终验收 |
| 10 | [操作实例](Examples) | 基础团队、两人并行、经济模式、A/B/C 分层、backup/upgrade、409 |
| 11 | [速查与检查表](Reference) | 字段速查、三种版本、故障对照、功能限制、上线与交付检查表 |

## 按场景阅读

| 你的目标 | 建议顺序 |
| --- | --- |
| 只想先开始使用 | 第 [1](Reader-Guide)、[2](Main-Control)、[4](Model-Configuration)、[5](Save-and-Enable)、[10](Examples) 章 |
| 需要配置角色和推理档位 | 第 [2](Main-Control)、[3](Role-Center)、[4](Model-Configuration)、[5](Save-and-Enable) 章 |
| 遇到保存、启用或模型错误 | 第 [7](Troubleshooting) 章 + [速查与故障对照表](Reference) |
| 理解 SSS 与多人协作 | 第 [8](SSS-Network)、[9](Task-Lifecycle)、[10](Examples) 章 |
| 负责最终验收 | 第 [9](Task-Lifecycle) 章 + [交付检查表](Reference) |

## 项目与开发

- [构建、测试与打包](Build-and-Package)
- [安全策略](Security)
- [仓库 README](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/README.md)
- [发布审核报告 v2.6.4](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/RELEASE-AUDIT.md)
- [版本说明 JSON](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/release-notes.json) · [GitHub Releases](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/releases)
- [问题反馈](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/issues) · [MIT License](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/LICENSE)

## 证据边界

本说明书依据 v2.6.4 源码、真实保存配置的只读快照与已完成的界面/回归证据编写。示例中的 SSS、A/B/C、A1/A2/A3 是讲解任务，不代表这些业务任务真实执行过；具体路线会随用户配置改变，说明书中的模型示例不是永久推荐，也不代表当前会话的冻结快照。测试使用本地 fakes 与 jsdom，不发起真实付费模型调用；真实 GUI、供应商连通性、授权额度与生产派工仍需按各自环境单独验收。
