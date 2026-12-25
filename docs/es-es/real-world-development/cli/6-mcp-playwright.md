---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Configura Playwright MCP en Copilot CLI y úsalo para explorar la funcionalidad de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El Model Context Protocol (MCP) permite a Copilot acceder a herramientas externas. El servidor MCP de Playwright permite controlar un navegador.

1. Ejecuta `/mcp add`.
2. Usa `playwright` como nombre.
3. Selecciona el tipo **STDIO**.
4. Añade el comando `npx -y @playwright/mcp@latest --headless --no-sandbox`.
5. Pide a Copilot que inicie la aplicación y pruebe el filtrado sin realizar cambios.

> [!CAUTION]
> Antes de utilizar un servidor MCP, revisa su origen y sus implicaciones de seguridad.

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
