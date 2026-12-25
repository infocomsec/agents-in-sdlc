---
title: "Ejercicio 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

GitHub Copilot cloud agent puede realizar tareas en segundo plano de manera autónoma y generar una solicitud de incorporación de cambios que el equipo revisará.

## Importancia de las tareas bien definidas

[Asigna una incidencia a Copilot][cloud-agent-start] con una descripción clara, resultados esperados y criterios de aceptación. Divide el trabajo en pasos verificables y limita el alcance para evitar cambios innecesarios.

## Configura el entorno

Copilot cloud agent utiliza GitHub Actions. El repositorio puede personalizar el entorno mediante `.github/workflows/copilot-setup-steps.yml`.

> [!CAUTION]
> Revisa cualquier flujo de trabajo, dependencia o herramienta a la que el agente vaya a tener acceso.

## Crea una incidencia

1. Abre **Issues** en tu repositorio.
2. Crea una incidencia en blanco.
3. Describe el problema, los requisitos y cómo comprobar el resultado.
4. Selecciona **Assign to Copilot**.
5. Revisa la sesión y la solicitud de incorporación de cambios que genere.

## Resumen y siguientes pasos

Has aprendido a asignar trabajo asincrónico a Copilot cloud agent y a supervisar su solicitud de incorporación de cambios. A continuación, crearás y utilizarás agentes personalizados.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-start]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
