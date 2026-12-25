---
slug: zh-cn/real-world-development/cli
title: "GitHub Copilot CLI"
description: "通过 GitHub Copilot CLI 的模式、自定义配置、MCP 工具和拉取请求自动化，构建、验证并交付两项 Tailspin Toys 更改。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** 将 GitHub Copilot 作为代理式编码助手带入终端。它可以探索代码库、生成代码、运行命令，并连接外部工具——全部通过命令行完成，无需切换到图形化编辑器即可保持工作流畅。

本工作坊会使用同一个 Tailspin Toys 工作流贯穿所有课程：先安装并验证 Copilot CLI，再实现星级评分并合并第一个拉取请求；然后使用计划模式和自动运行模式实现筛选功能。接着更新存储库说明、定制质量检查技能、连接 Playwright MCP，并创建质量保证智能体。最后审查完整变更、合并拉取请求，并探索可选的斜杠命令与云端委托。

## 练习

| 练习 | 主题 | 说明 |
|----------|-------|-------------|
| [0. 先决条件][ex0] | 设置 | 创建存储库和 codespace |
| [1. 安装 Copilot CLI][ex1] | 安装 | 安装并验证 Copilot CLI |
| [2. 添加星级评分：快速获得成果][ex2] | 首次变更 | 显示现有评分和空值回退，并合并第一个拉取请求 |
| [3. 智能体模式：计划与自动运行][ex3] | 智能体模式 | 使用计划模式规划功能，再通过自动运行和交互模式构建并审查 |
| [4. 使用自定义说明指导 Copilot][ex4] | 上下文 | 检查并更新说明，然后应用到筛选工作 |
| [5. 定制并使用质量检查技能][ex5] | 重复性检查 | 更新现有技能的报告格式并运行项目检查 |
| [6. 使用 Playwright MCP 验证功能][ex6] | 浏览器观察 | 在 CLI 中配置 MCP 并检查筛选行为 |
| [7. 创建并使用质量保证智能体][ex7] | 需求与覆盖率 | 创建专业智能体并汇总最终验证证据 |
| [8. 创建并合并功能拉取请求][ex8] | 审查与合并 | 审查完整变更、创建拉取请求并使用 Agent Merge |
| [9. GitHub Copilot CLI 中的高级工具][ex9] | CLI 功能 | 探索上下文、模型、共享和可选的云端委托 |
| [10. 回顾与后续步骤][ex10] | 总结 | 回顾工作流、可复用自定义项和后续资源 |
| [可选：集成 Foundry][foundry] | 托管智能体 | 准备模型、构建并部署目录型智能体，并将其连接到网站 |

## 先决条件

参加本工作坊前，请确保已具备以下条件：

- [ ] 拥有 GitHub 账户，并已启用 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 对终端/命令行操作有基本了解
- [ ] 已安装并配置 Git

> [!TIP]
> 没有付费计划？已验证学生可通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本工作坊所用的智能体、MCP、代码审查和 Copilot CLI 功能，因此可以完整完成所有路径。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 如果使用的是 Copilot Business 或 Copilot Enterprise，请确认管理员已启用 Copilot CLI。

## 开始

**[从练习 0：先决条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
[foundry]: 8-foundry-agent/
