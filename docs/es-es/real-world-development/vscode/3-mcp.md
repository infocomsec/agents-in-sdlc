---
title: "Ejercicio 3 - Prueba con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

El [Model Context Protocol (MCP)][mcp] permite a Copilot comunicarse con herramientas externas. Playwright MCP proporciona un navegador que el agente puede controlar.

Revisa `.vscode/mcp.json`, añade una entrada `playwright` junto a la entrada `github` y guarda el archivo. Pide a Copilot que abra la aplicación en `http://localhost:4321`, aplique filtros y compruebe los resultados.

> [!CAUTION]
> Antes de utilizar un servidor MCP, revisa su configuración y sus implicaciones de seguridad.

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
