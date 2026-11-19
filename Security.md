# 安全策略

本页整理自仓库 [SECURITY.md](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/SECURITY.md)。核心要求：

- 安全与打包审查当前适用于 **2.6.4** 源码版本。
- 报告漏洞时使用 GitHub 私密漏洞报告（若仓库已启用），或私下联系仓库所有者。**不要在公开 issue 中粘贴凭据、私有配置、针对第三方的攻击载荷或敏感个人资料。**
- 永远不要在问题报告中包含真实 API key、cookie、OAuth token、订阅信息或私有模型端点；非必要时应隐去本地路径。
- 模型授权是允许列表，不等于供应商权限或端点安全的证明。
- 保存与启用是两个动作；AI 生成的配置草稿必须先人工审阅再应用。
- 部署迁移 CLI 默认 dry-run；`--apply` 会修改 DSH 配置，必须在审阅计划与当前 revision 后使用。
- Local Host 路由面向回环地址使用，不要暴露到不可信网络。

以下为仓库 `SECURITY.md` 原文（英文）：

## Supported version

Security and packaging review currently applies to the 2.6.4 source release.

## Reporting a vulnerability

Use GitHub private vulnerability reporting when it is enabled for the repository, or contact the repository owner privately. Do not open a public issue containing credentials, private configuration, exploit payloads against third parties, or sensitive profile data.

Never include real API keys, cookies, OAuth tokens, subscription details, or private model endpoints in bug reports. Redact local paths when they are not necessary to reproduce the issue.

## Configuration safety

- Review `cordis.patch.yml` before enabling the bundle.
- Model authorization is an allowlist, not proof of provider permissions or endpoint security.
- Save and enable are separate actions; review AI-generated drafts before applying them.
- The deployment migration CLI defaults to dry-run. Its `--apply` option can modify DSH configuration and must be used only after reviewing the plan and current revisions.
- Local Host routes are intended for loopback use. Do not expose them to untrusted networks.

The release audit is a high-confidence automated review, not a guarantee that every secret or vulnerability has been found.

*本页整理自仓库 [SECURITY.md](https://github.com/SEASTone-0v0/dsh-workflow-model-routing/blob/main/SECURITY.md)；如与仓库不一致，以仓库为准。*

---

[← 构建与打包](Build-and-Package)　·　[首页](Home)
