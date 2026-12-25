---
title: "Lección 2 - Añadir valoraciones con estrellas"
description: "Utiliza Copilot CLI para realizar un cambio pequeño, revisarlo en un navegador reenviado y combinarlo como primera solicitud de incorporación de cambios."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ahora que has instalado Copilot CLI y probado una conversación, puedes realizar el primer cambio en el proyecto. Las tarjetas de juegos todavía no muestran la valoración que ya existe en sus datos.

En esta lección:

- crearás una conversación centrada en una rama de funcionalidad;
- pedirás al agente que realice un cambio pequeño;
- revisarás el resultado con `/diff`;
- ejecutarás la aplicación;
- abrirás y combinarás tu primera solicitud de incorporación de cambios.

## Escenario

Cada juego de Tailspin Toys puede tener una valoración con estrellas. En esta práctica, Copilot debe mostrar la valoración existente en cada tarjeta y mostrar `No rating yet` cuando `starRating` sea `null`.

## Revisa el diff

1. En Copilot CLI, introduce `/diff`.
2. Inspecciona los archivos modificados.
3. Confirma que se muestran las dos situaciones posibles.
4. Ejecuta las comprobaciones y revisa sus resultados.

> [!NOTE]
> Las herramientas de IA generativa pueden producir implementaciones distintas. Revisa el comportamiento esperado, no una solución exacta.

## Comprueba los cambios

Pide a Copilot que inicie la aplicación y comprueba las tarjetas en el navegador reenviado por Codespaces. Cuando termines, pide al agente que detenga el servidor.

## Abre y combina la solicitud

1. Pide al agente que confirme los cambios revisados.
2. Ejecuta `/pr create`.
3. Revisa la solicitud y las comprobaciones.
4. Selecciona **Merge pull request** y confirma la combinación.

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
