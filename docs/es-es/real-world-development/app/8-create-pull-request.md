---
title: "Lección 8 - Crear y fusionar la PR de la funcionalidad"
description: "Revisa conjuntamente el filtrado, las instrucciones, la actualización de la habilidad, el perfil QA y las pruebas; después, crea una PR y utiliza Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

La implementación del filtrado, las actualizaciones de instrucciones y de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una sola rama. Es hora de revisarlos juntos y abrir una solicitud de cambios. Ya fusionaste personalmente la solicitud de cambios (PR) de valoración por estrellas; esta vez permitirás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente, separaríamos la función, las actualizaciones de instrucciones y de la habilidad, y el agente QA en varias PR. Para agilizar el taller, has mantenido todo el flujo de filtrado y calidad en una sesión y una rama, y todo ese trabajo se incluirá en esta PR.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión;
- examinarás la PR completa de la función y las pruebas de verificación;
- autorizarás Agent Merge solo después de revisar el trabajo y confirmar que la PR se ha fusionado.

## Escenario

A lo largo del flujo de filtrado, has utilizado Copilot para planificar, implementar y verificar una función. Ahora Tailspin Toys quiere automatizar el trabajo restante de la PR y mantener la autorización para fusionar bajo el control del desarrollador.

## Introducción a Agent Merge

**Agent Merge** automatiza el trabajo restante necesario para incorporar una solicitud de cambios en la aplicación GitHub Copilot. Cuando lo habilitas, la sesión de la aplicación lee la PR y resuelve los bloqueos —corrige las comprobaciones de integración continua (CI) fallidas, responde a los comentarios de revisión y actualiza la rama mediante rebase cuando es necesario—, y la fusiona en cuanto GitHub lo permite. Se ejecuta en segundo plano, continúa tras reiniciar la aplicación y se desactiva cuando se fusiona la PR.

Hasta ahora, has seleccionado **Merge pull request** personalmente. Agent Merge puede asumir esa responsabilidad, pero su capacidad para editar código y fusionar sigue necesitando tu autorización explícita. Revisa sus acciones permitidas y el trabajo antes de conceder permiso para fusionar.

## Utiliza Agent Merge para gestionar la PR

Con todo el código creado y revisado, permitamos que Agent Merge gestione el proceso de la PR.

1. Utiliza el selector de agentes para seleccionar **Default agent**.
2. Selecciona el menú desplegable junto a **Create PR**.
3. Selecciona **Agent Merge**. El botón cambia a **Agent Merge**.
4. Selecciona el botón **Agent Merge** para iniciar el proceso. Elegir la opción del menú desplegable por sí sola no lo inicia.

Se iniciará el proceso de Agent Merge. Hará lo siguiente:

- Crear la solicitud de cambios con un título y una descripción.
- Si iniciaste la sesión desde una incidencia, incluir una referencia a la incidencia relacionada en el cuerpo de la descripción.
- Rebasar la rama o resolver posibles conflictos de fusión con la rama de destino.
- Supervisar el proceso de CI para garantizar que se superen todas las comprobaciones.
- Supervisar la PR para detectar comentarios de otros desarrolladores o de la revisión de código de Copilot. Realizará actualizaciones para resolverlos.
- De forma opcional, fusionar automáticamente la PR cuando todo se haya completado correctamente.

Permitamos que Agent Merge también fusione la PR cuando se hayan superado todas las comprobaciones.

5. Revisa el diff de la PR y las pruebas de verificación antes de conceder permiso para fusionar.
6. Selecciona el menú desplegable junto a **Agent Merge**.
7. Comprueba que **Merge pull request** esté marcado.
8. Pide explícitamente al agente que la fusione:

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. Sigue el progreso y resuelve los bloqueos que se indiquen. Confirma que el estado de la PR sea **Merged** antes de continuar; el permiso de fusión habilitado o un agente en ejecución no confirman que se haya completado la fusión.

> [!IMPORTANT]
> Agent Merge no elude las protecciones del repositorio ni la falta de permisos. Resuelve esos bloqueos antes de continuar.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo, incluida la generación, las pruebas y la validación del código, y ahora también el proceso de la PR. En concreto:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la fusión;
- has examinado la PR completa de la función y las pruebas de verificación;
- has autorizado Agent Merge solo después de revisar el trabajo y has confirmado que la PR se ha fusionado.

A continuación, [utilizarás un lienzo existente y crearás uno de triaje][next-lesson] para explorar una forma más completa de examinar, planificar y visualizar el trabajo con el agente.

## Recursos

- [Gestionar incidencias y solicitudes de cambios con la aplicación GitHub Copilot][managing-issues-prs]
- [Acerca de la aplicación GitHub Copilot][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
