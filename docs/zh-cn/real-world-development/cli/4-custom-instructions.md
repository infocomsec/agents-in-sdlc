---
title: "第 4 课 - 使用自定义说明指导 Copilot"
description: "了解存储库说明和路径限定说明如何为 Copilot 提供项目上下文。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

通过自定义说明，可以为 Copilot 提供项目级别的编码要求和文档约定。本课将检查现有说明文件，更新团队文档标准，并观察 Copilot 在筛选功能工作中的应用。

## 场景

Tailspin Toys 为开发实践制定了统一的指导，包括注释应说明意图、导出的函数应包含文档注释，以及项目现有的格式化和检查规则应予以保留。

## 存储库说明

`.github/copilot-instructions.md` 会影响存储库中的大多数 Copilot 请求；`.github/instructions/*.instructions.md` 可按语言、文件类型或任务提供更具体的指导。
