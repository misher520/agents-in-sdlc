---
title: "Lección 8 - Crear y fusionar la solicitud de cambios de la función"
description: "Revisa el filtrado, las instrucciones, la aptitud, el perfil QA y las pruebas; después, crea una solicitud de cambios y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las instrucciones, la actualización de la aptitud, el perfil de control de calidad y las pruebas están guardadas en una rama. Ha llegado el momento de revisarlas en conjunto y abrir una solicitud de cambios. La solicitud de cambios (PR) de la valoración con estrellas la fusionaste manualmente; esta vez dejarás que **Agent Merge** administre el proceso.

> [!NOTE]
> Normalmente separaríamos la función, las instrucciones, la aptitud y el agente de control de calidad en varias solicitudes de cambios. Para simplificar el taller, hemos mantenido todo el flujo de calidad y filtrado en una sola conversación y rama.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud de cambios;
- revisarás todos los cambios de la función y las evidencias de verificación;
- crearás la solicitud de cambios del filtrado;
- habilitarás Agent Merge solo después de revisar los cambios y confirmarás la fusión.

## Escenario

Durante el flujo de trabajo de filtrado has usado Copilot para planificar, implementar y verificar una función. Tailspin Toys quiere automatizar el trabajo pendiente de la solicitud, pero mantener el control de la autorización de fusión.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo pendiente para incorporar una solicitud de cambios. Al habilitarlo, Copilot resuelve los impedimentos: corrige fallos de integración continua (CI), responde a comentarios de revisión y vuelve a aplicar los cambios sobre la rama base cuando hace falta. Después habilita la fusión automática de GitHub, si el repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse de ese trabajo, pero antes de habilitarlo debes revisar el resultado y confirmar que está listo.

## Usa Agent Merge para administrar la solicitud

Ya has creado el código. Vamos a revisarlo, crear la solicitud y dejar que Agent Merge se encargue del resto.

1. Vuelve al codespace.
2. Abre el cuadro del agente con `/agent`.
3. Selecciona **Default** y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud nueva con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la solicitud. Cuando termine correctamente, la fusionará.
7. Comprueba que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, la protección de ramas, las colas de fusión, la configuración del repositorio ni los permisos que falten. Si la operación se bloquea, lee el motivo indicado y completa manualmente la fusión revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generar código, probar y validar los cambios, y administrar la solicitud. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una solicitud;
- has inspeccionado el cambio completo y las evidencias de verificación;
- has creado la solicitud de cambios del filtrado;
- has habilitado Agent Merge después de revisar los cambios y has confirmado la fusión.

A continuación, [explorarás otros comandos de barra de Copilot CLI][next-lesson] para administrar el contexto, los modelos y las sesiones, y para delegar trabajo en la nube de forma opcional.

## Recursos

- [Administrar solicitudes de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
