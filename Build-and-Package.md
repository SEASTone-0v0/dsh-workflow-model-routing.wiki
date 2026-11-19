# 构建、测试与打包

本页整理自仓库 [README.md](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/README.md) 与 `package.json`，说明如何在本地构建、验证和打包这个插件。面向使用者与贡献者，不替代仓库中的实际脚本。

## 环境要求

- 兼容的 DeepSeek Harness 安装，包含 Cordis bundle patch、Web 客户端支持和官方子代理模型选择集成。
- Node.js **22.12+** 或 **24+**，用于构建与测试本仓库。
- 自行配置的模型供应商与凭据。**本仓库不包含任何供应商凭据。**

历史源码基线引用 DSH `0.2.2-rc.3`。其他 DSH 版本在启用插件前必须自行验证兼容性；本仓库不宣称宽泛的版本范围。

## 构建与验证

```bash
npm install
npm run build
npm test
npm run audit
npm run pack:check
```

| 命令 | 作用 | 边界 |
| --- | --- | --- |
| `npm run build` | 生成可加载的客户端/运行时产物 | 生成结果需按部署流程重新加载 |
| `npm test` | 运行本地测试套件 | 使用本地 fakes 与 jsdom，不发起真实模型调用 |
| `npm run audit` | 重复执行高置信度的发布审查 | 检查密钥形状、本地路径、会话 ID、符号链接、禁用文件与包入口；不是专业安全审计的替代品 |
| `npm run pack:check` | 检查 npm 打包文件列表 | 必须包含当前 `runtime-*` 文件；缺少 runtime 入口的包不可安装 |

## 打包与安装

```bash
npm run build
npm pack --ignore-scripts
```

安装生成的 tarball 时，应使用支持本地 bundle 安装的 DSH 版本，然后审阅并启用该 bundle。

- 包保持 `private: true`，避免误发布到 npm；预期的分发产物是 GitHub 源码归档与经过验证的 release tarball。
- 安装前请审阅 [`cordis.patch.yml`](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/cordis.patch.yml)。其中模型列表是可编辑的初始预设，不代表这些路线在你的账号中一定可用。

## 可选模型分层来源

不提供外部文件时，分层徽章仍可使用内置回退数据。要提供自己的 Markdown 分层来源：

```text
DSH_WORKFLOW_MODEL_ROUTING_TIERS_FILE=/path/to/your/model-tiers.md
```

变量未设置或文件不可用时，插件使用内置回退分层。不要提交私有配置快照或凭据文件。

## 目录结构

| 路径 | 内容 |
| --- | --- |
| `lib/` | 插件源码 |
| `runtime-*/` | 内容寻址的生成运行时，用于避免插件重新激活后的旧 Node ESM 模块问题 |
| `scripts/` | 构建、迁移与发布审查脚本 |
| `test/` | 离线测试脚本 |
| `docs/user-manual/` | 十一章中文使用说明书（本 Wiki 的来源） |
| `cordis.patch.yml` | 可编辑的初始模型预设与 bundle patch |
| `release-notes.json` | 版本说明数据 |

## 兼容性与验证边界

- 测试套件不证明干净环境安装、GUI 工作流、供应商连接、模型授权或生产派工成功。
- `npm run audit` 只报告文件位置与规则 ID，不输出匹配到的密钥值；它是高置信度的发布卫生检查，不是完整安全评估。
- 插件版本、配置 revision 与会话冻结快照版本是三种不同的“版本”，排查时不要混用。

## License

[MIT](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/LICENSE) — Copyright (c) 2026 dsh-workflow-model-routing contributors.

*本页整理自仓库 [README.md](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/README.md) 与 `package.json`。如与仓库不一致，以仓库为准。*

---

[← 第 11 章 · 速查与检查表](Reference)　·　[首页](Home)　·　[安全策略 →](Security)
