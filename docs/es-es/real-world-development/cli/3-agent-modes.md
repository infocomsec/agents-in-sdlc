---
title: "Lección 3 - Modos de agente: Plan y Piloto automático"
description: "Utiliza Plan para acordar un enfoque, Piloto automático para implementar el filtrado y el modo interactivo para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Los cambios grandes requieren un proceso robusto. Copilot CLI puede trabajar dentro del flujo existente de tu organización y ayudarte a generar una funcionalidad a partir de una incidencia.

En esta lección:

- empezarás una conversación desde una incidencia de GitHub;
- definirás los requisitos en el modo Plan;
- implementarás la funcionalidad con el modo Piloto automático;
- revisarás el código;
- validarás el resultado en un navegador reenviado.

## Modos de conversación

- **Interactive**: tú y el agente trabajáis juntos.
- **Plan**: el agente crea un plan sin editar archivos del proyecto.
- **Autopilot**: el agente escribe código, ejecuta pruebas y continúa hasta completar la tarea.

## Empieza desde la incidencia

1. Actualiza `main` y crea una rama para el trabajo de filtrado.
2. Inicia Copilot CLI.
3. Añade la incidencia titulada **Allow users to filter games by category and publisher** al contexto.

## Planifica la funcionalidad

1. Cambia a **Plan** con <kbd>Shift</kbd>+<kbd>Tab</kbd>.
2. Pide a Copilot que cree un plan para implementar la funcionalidad.
3. Revisa el plan y resuelve las decisiones pendientes.

## Revisa e verifica

Cambia al modo **Interactive**, ejecuta `/diff`, compara el resultado con la incidencia y ejecuta las comprobaciones del proyecto.

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
