---
title: "Ejercicio 1 - Instrucciones personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Requisitos previos][previous-lesson] · [Siguiente ejercicio: modo agente →][next-lesson]

Los [archivos de instrucciones][instruction-files] permiten proporcionar a Copilot las convenciones y normas del proyecto.

1. Explora `.github/copilot-instructions.md` y revisa los estándares de código.
2. Revisa `.github/instructions/unit-tests.instructions.md` y su campo `applyTo`.
3. Revisa `.github/instructions/drizzle.instructions.md` y sus referencias.
4. Añade las siguientes reglas en la sección de formato de código:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

5. Guarda el archivo, repite la solicitud y confirma los cambios.

> [!CAUTION]
> Las respuestas de los modelos pueden variar. El objetivo es observar la tendencia hacia una mayor coherencia.

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
