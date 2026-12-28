---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Explora los modos de agente: usa Plan para acordar un enfoque, Autopilot para crear el filtrado desde una incidencia e Interactive para revisar y comprobar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

Empezamos añadiendo una función pequeña al proyecto. Los cambios más amplios requieren un proceso más sólido. Por suerte, la aplicación GitHub Copilot se adapta al flujo de trabajo existente de una organización para que podamos crear las funciones adecuadas de la forma adecuada. Esta es la primera de varias lecciones en las que seguirás un proceso habitual de desarrollo con agentes: partirás de una incidencia para crear una función, comprobarás que el código sea válido y que la función se comporte como se espera y, finalmente, la fusionarás en el proyecto.

> [!NOTE]
> Usarás la misma sesión durante todo el flujo de trabajo de la función. Normalmente utilizarías sesiones o PR distintas para diferentes tipos de archivos, pero aquí simplificaremos el proceso para centrarnos en los conceptos principales.

En esta lección:

- iniciarás una sesión de agente a partir de una incidencia de GitHub;
- definirás los requisitos en el modo **Plan**;
- implementarás la función en el modo **Autopilot**;
- revisarás el código;
- validarás manualmente la función en un lienzo de navegador.

Mientras sigues trabajando en esta función, actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks`, añadirás la validación MCP, crearás un agente QA y abrirás la PR de la función.

## Escenario

El catálogo de Tailspin Toys está creciendo y quienes lo visitan necesitan filtrar los juegos por categoría y editor. La incidencia pendiente describe la función, pero hay que acordar algunos detalles antes de programar, como la combinación de categorías. Usarás Plan para resolver esas decisiones y, después, autorizarás una implementación acotada con Autopilot.

## Contexto

Incorporar agentes de programación con IA al flujo de desarrollo no cambia los fundamentos; de hecho, los hace aún más importantes. La mayoría de los desarrolladores sigue un flujo parecido:

1. Abrir una incidencia que describa lo que hay que hacer.
2. Crear un plan de implementación.
3. Crear y revisar el código.
4. Ejecutar las pruebas para validar el código.
5. Validar manualmente la nueva función.
6. Crear una solicitud de cambios (PR).
7. Cuando se haya revisado el código y se hayan superado las comprobaciones de integración continua, fusionar el código.

> [!NOTE]
> Los detalles varían según el equipo y la organización, pero la mayoría de los procesos se parecen al que se muestra arriba.

Si sigues este enfoque, el código generado por IA cumplirá los requisitos y pasará por el mismo proceso de revisión que el código escrito manualmente.

## Modos de sesión

El **modo de sesión** controla el grado de autonomía del agente. Puedes configurarlo en el menú desplegable debajo del campo de mensaje y cambiarlo en cualquier momento:

- **Interactive**: colaboras con el agente. Este propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente prepara primero un plan. Debes revisarlo y aprobarlo antes de que el agente lo ejecute.
- **Autopilot**: el agente trabaja de forma totalmente autónoma: escribe código, ejecuta pruebas e itera sin esperar indicaciones.

Empieza en Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Inicia una sesión desde la incidencia

Antes de empezar, confirma que se haya fusionado la PR de valoración con estrellas y que tu `main` local esté actualizado.

1. En **Sessions**, en la barra lateral, selecciona la carpeta del repositorio Tailspin Toys y, después, **Issues** en la navegación superior del repositorio. Abre la incidencia **Allow users to filter games by category and publisher**. Es una incidencia existente de la plantilla; no hace falta crear otra.
2. Selecciona **New session** y elige un **new working tree** basado en `main` actualizado.

    ![Vista de una incidencia en la aplicación GitHub Copilot con una flecha que señala el botón New session](../../../_images/app-new-session-from-issue.png)

3. Confirma que la incidencia está adjunta a la sesión y selecciona **Plan** en el selector de modo.

> [!NOTE]
> Si no se encuentra Node.js o npm, pide al agente que ejecute `node --version` y `npm --version`. Si funcionan en tu terminal, pero no en la sesión, comprueba `PATH` o la configuración del administrador de versiones de la aplicación y, después, ciérrala por completo y vuelve a abrirla. Reintenta la operación y las comprobaciones fallidas; no reinstales npm solo porque el agente no lo encuentre.

## Planifica la función de filtrado

La planificación te permite revisar el enfoque antes de que Copilot escriba código. Como has iniciado la sesión desde la incidencia, Copilot ya tiene la solicitud como contexto. Envía:

```plaintext
Build this feature.
```

Responde a las preguntas de Copilot y compara el plan con los criterios de aceptación de la incidencia. Comprueba que incluya los filtros de categoría y editor, controles accesibles, cambios en el acceso a datos y pruebas. Aclara cualquier comportamiento que no esté definido, como la combinación de varias categorías o qué ocurre cuando ningún juego coincide.

El plan debe incluir lint, pruebas unitarias, pruebas E2E y comprobaciones de tipos con las herramientas existentes del proyecto. Céntralo en implementar y probar el filtrado; crearás la PR tras completar el flujo de calidad. Pide cambios al plan antes de aprobarlo y guarda la URL de la incidencia y las aclaraciones acordadas para validarlas después.

## Aprueba Autopilot explícitamente

Cuando estés conforme con el plan, selecciona **Approve and implement this plan** o la opción equivalente de tu versión. Comprueba el modo activo en lugar de suponer que la aprobación lo cambia. El indicador debe mostrar **Autopilot**.

Copilot empezará a trabajar en la implementación. Iterará siguiendo el plan establecido, generará código y ejecutará pruebas.

> [!NOTE]
> La aprobación puede iniciar la implementación de inmediato, así que revisa primero el plan. Si Copilot indica que faltan dependencias o que hay un conflicto de puertos, resuelve el problema antes de considerar completas las comprobaciones. Detén únicamente los servidores que hayas iniciado.

## Revisa y verifica la implementación

El código generado debe revisarse antes de fusionarlo, como cualquier otro código. También ejecutaremos el sitio para confirmar que funciona.

1. Abre **Changes** y revisa la implementación del filtrado y las pruebas.
2. Compara el resultado con la incidencia y las aclaraciones aprobadas, incluidas las combinaciones de categorías y editores. Comprueba que los cambios siguen las instrucciones existentes del repositorio.
3. Revisa los resultados de lint, las pruebas unitarias, las pruebas E2E y las comprobaciones de tipos. Una comprobación omitida no cuenta como superada.
4. Resuelve los fallos y vuelve a ejecutar las comprobaciones afectadas antes de aceptar la implementación. La configuración E2E de Playwright compila y sirve una vista previa, y puede reutilizar un servidor local. Comprueba que el servidor probado pertenece a este worktree y no a una lección anterior.

## Explora la nueva funcionalidad

El código parece correcto, pero ¿funciona? Inicia la aplicación como antes y abre el sitio en un lienzo de navegador.

1. Pide a Copilot que inicie la aplicación y abra la página en el lienzo:

    ```plaintext
    Start the app and open it in the browser canvas.
    ```

2. En unos instantes, la aplicación se iniciará y aparecerá una ventana del navegador dentro de la aplicación Copilot.
3. Selecciona una categoría y comprueba que los resultados coinciden. Borra el filtro, selecciona un editor y comprueba los resultados.
4. Combina los filtros de categoría y editor, y compara los resultados con la incidencia y el plan aprobado. Si se admiten varias categorías, comprueba el comportamiento acordado.
5. Prueba una combinación sin juegos coincidentes y comprueba el estado vacío. Borra o restablece los filtros y confirma que vuelve a aparecer la lista completa.
6. Cuando termines, pide a Copilot que detenga el servidor de desarrollo de esta sesión:

    ```plaintext
    Stop the dev server and close the browser canvas.
    ```

## Conserva esta sesión para las siguientes lecciones

Todavía no crees ni fusiones la PR del filtrado. Conserva esta sesión, el worktree y la rama para las lecciones 4 a 8. En la siguiente lección aplicarás instrucciones personalizadas al código del filtrado; después añadirás las mejoras de la habilidad y del agente QA, y crearás y fusionarás la PR conjunta en la lección 8. Puedes dejar la sesión inactiva después de detener el servidor y volver a ella en la siguiente lección.

## Resumen y siguientes pasos

Has usado distintos modos de agente para crear y revisar una función. En esta lección:

- has iniciado una sesión de agente desde una incidencia de GitHub;
- has definido los requisitos en el modo **Plan**;
- has implementado la función en el modo **Autopilot**;
- has revisado el código;
- has validado manualmente la función en un lienzo de navegador.

A continuación, profundizarás en cómo generar código de acuerdo con las prácticas documentadas mediante el [uso de instrucciones personalizadas][next-lesson].

## Recursos

- [Trabajar con sesiones de agente en la aplicación GitHub Copilot][agent-sessions]

[next-lesson]: ../4-custom-instructions/
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
