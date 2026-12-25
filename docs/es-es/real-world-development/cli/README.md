---
slug: es-es/real-world-development/cli
title: "GitHub Copilot CLI"
description: "Crea, verifica y entrega dos cambios de Tailspin Toys mientras aprendes los modos de Copilot CLI, las personalizaciones, las herramientas MCP y la automatización de solicitudes de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot CLI](https://docs.github.com/copilot/concepts/agents/about-copilot-cli)** incorpora GitHub Copilot a tu terminal como asistente de programación con agentes. Explora bases de código, genera código, ejecuta comandos y se conecta a herramientas externas, todo desde la línea de comandos, para que puedas mantener el flujo sin cambiar a un editor gráfico.

El taller sigue un flujo continuo con Tailspin Toys:

1. Prepara el proyecto en GitHub Codespaces e instala Copilot CLI.
2. Realiza un cambio pequeño con las valoraciones con estrellas y combina la primera solicitud.
3. Planifica el filtrado, lo implementa en modo Piloto automático y revísalo en modo interactivo.
4. Actualiza las instrucciones del repositorio y aplícalas al filtrado.
5. Personaliza la habilidad `quality-checks` y ejecútala.
6. Añade Playwright MCP y explora el filtrado en el navegador.
7. Crea un agente personalizado de control de calidad.
8. Revisa el cambio completo y utiliza Agent Merge.
9. Explora los comandos de barra útiles.

## Ejercicios

| Ejercicio | Tema | Descripción |
|----------|-------|-------------|
| [0. Requisitos previos][ex0] | Configuración | Crea tu repositorio y tu codespace |
| [1. Instalación de Copilot CLI][ex1] | Instalación | Instala y autentica Copilot CLI |
| [2. Añadir valoraciones con estrellas][ex2] | Primer cambio | Muestra las valoraciones existentes y combina la primera solicitud |
| [3. Modos de agente][ex3] | Modos de agente | Planifica, implementa y revisa el filtrado |
| [4. Instrucciones personalizadas][ex4] | Contexto | Añade y aplica instrucciones al filtrado |
| [5. Habilidad quality-checks][ex5] | Comprobaciones | Personaliza y ejecuta las comprobaciones |
| [6. Playwright MCP][ex6] | Herramientas externas | Añade Playwright MCP y prueba el filtrado |
| [7. Agente de control de calidad][ex7] | Agentes | Revisa requisitos, cobertura y evidencia |
| [8. Solicitud de incorporación de cambios][ex8] | Integración | Revisa y combina el cambio completo |
| [9. Herramientas avanzadas de CLI][ex9] | Funciones de CLI | Gestiona contexto, modelos y sesiones |
| [10. Repaso][ex10] | Resumen | Recapitula los conceptos y los próximos pasos |
| [Opcional: incorpora Foundry][foundry] | Agentes hospedados | Prepara un modelo, crea y despliega el concierge y conéctalo al sitio web en tres módulos |

## Requisitos previos

Antes de asistir a este taller, asegúrate de tener:

- [ ] Una cuenta de GitHub con un plan activo de **Copilot Student, Pro, Pro+, Business o Enterprise**
- [ ] Conocimientos básicos de operaciones de terminal/línea de comandos
- [ ] Git instalado y configurado

> [!TIP]
> ¿No tienes un plan de pago? Los estudiantes verificados pueden obtener GitHub Copilot gratis a través de [GitHub Education][callout-student-plan-education]. El plan **Copilot Student** incluye las funciones de agente, MCP, revisión de código y Copilot CLI que utiliza este taller, así que puedes completar con él todos los recorridos.

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Si usas Copilot Business o Copilot Enterprise, asegúrate de que tu administrador haya habilitado Copilot CLI.

## Primeros pasos

**[Empieza con el ejercicio 0: Requisitos previos →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-install-copilot-cli/
[ex2]: 2-add-star-rating/
[ex3]: 3-agent-modes/
[ex4]: 4-custom-instructions/
[ex5]: 5-agent-skills/
[ex6]: 6-mcp-playwright/
[ex7]: 7-qa-agent/
[ex8]: 8-create-pull-request/
[foundry]: 8-foundry-agent/
[ex9]: 9-cli-power-tools/
[ex10]: 10-review/
