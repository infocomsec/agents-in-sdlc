---
title: "第 8 课 - 创建并合并功能拉取请求"
description: "与 Copilot 一起审查筛选功能及验证证据，然后创建拉取请求并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选功能、说明更新、技能更新、质量保证配置和测试应保存到同一个分支。审查完整变更后，可创建拉取请求，并在确认变更就绪后启用 **Agent Merge**。

## 使用 Agent Merge 管理拉取请求

1. 返回 Codespace。
2. 使用 `/agent` 打开智能体对话。
3. 选择 **Default**。
4. 使用 `/pr create` 创建拉取请求。
5. 使用 `/pr agentmerge` 启用 Agent Merge。
6. Copilot 会监控持续集成检查并在阻塞问题解决后合并拉取请求。

> [!IMPORTANT]
> Agent Merge 不会绕过必需审批、分支保护、合并队列、存储库设置或权限。遇到阻塞时，应按报告的原因完成已审查的手动合并。
