---
title: "Lección 7 - Crear y usar un agente de control de calidad"
description: "Crea un agente personalizado que combine requisitos, pruebas y Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

El agente de control de calidad (QA) puede coordinar la revisión de requisitos, cobertura, comprobaciones automatizadas y comportamiento en el navegador.

1. Pide al agente predeterminado que cree `.github/agents/qa.agent.md`.
2. Revisa el frontmatter y las responsabilidades.
3. Confirma que debe pedir permiso antes de modificar código de implementación.
4. Activa el agente con `/agent QA`.
5. Pídele que revise la funcionalidad de filtrado frente a la incidencia y el plan.

El agente debe informar cada requisito como aprobado, fallido o bloqueado y proporcionar evidencia.

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
