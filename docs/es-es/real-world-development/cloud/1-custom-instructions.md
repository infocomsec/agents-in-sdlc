---
title: "Ejercicio 1 - Instrucciones personalizadas (agente en la nube)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Ejercicio anterior: Requisitos previos][previous-lesson] · [Siguiente ejercicio: agente de GitHub Copilot en la nube →][next-lesson]

El contexto es fundamental cuando se trabaja con inteligencia artificial generativa. Los [archivos de instrucciones][instruction-files] permiten indicar no solo qué debe hacer Copilot, sino cómo debe hacerlo.

En este ejercicio:

- explorarás cómo llegan a Copilot las instrucciones del proyecto, las directrices de programación y las normas de documentación;
- añadirás un nuevo estándar global a `.github/copilot-instructions.md`.

> [!NOTE]
> A diferencia de los talleres de VS Code y CLI, aquí no compararás resultados antes y después en tiempo real. El agente en la nube trabaja de forma asincrónica en GitHub y verás la influencia de las instrucciones al revisar las solicitudes de incorporación de cambios.

## Explora los archivos de instrucciones

1. Abre `.github/copilot-instructions.md`.
2. Revisa la descripción del proyecto y las secciones de estándares de código.
3. Abre `.github/instructions/unit-tests.instructions.md` y revisa el campo `applyTo`.
4. Abre `.github/instructions/drizzle.instructions.md` y observa cómo enlaza con otros archivos de instrucciones y con archivos del proyecto.

## Añade un nuevo estándar del repositorio

Añade las siguientes reglas en la sección **Code formatting requirements** de `.github/copilot-instructions.md`:

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

Guarda el archivo y confirma los cambios en `main`; el agente en la nube leerá las instrucciones cuando trabaje en las incidencias asignadas.

## Resumen y siguientes pasos

Has explorado cómo Copilot recibe el contexto de los archivos de instrucciones y has añadido una norma global. A continuación, asignarás tu primera incidencia al agente de GitHub Copilot en la nube.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
