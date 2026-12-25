---
title: "第 12 课 - 使用 GitHub Pages 部署站点"
description: "使用 GitHub Copilot 应用配置 Pages 工作流、审查拉取请求并验证已发布的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 为 Space Quiz 提供公开访问地址。Copilot 可准备部署工作流，但由你负责审查变更并确认站点已上线。

## 准备部署

> [!WARNING]
> 创建拉取请求可能会提交并推送代码。发送提示前，请审查审批设置和目标存储库。

在 `space-quiz` 会话中，让 Copilot 创建 GitHub Actions 工作流、必要的 README 和部署拉取请求。不要在审查前合并或启用自动合并。

## 验证部署

审查工作流、部署分支、触发条件和权限。等待必需检查通过，再授权合并并启用 GitHub Pages。部署成功后，打开最终 URL 并确认 Space Quiz 可以加载。
