---
title: "Lección 6 - Validar la funcionalidad con Playwright MCP"
description: "Inspecciona o configura Playwright MCP en Copilot CLI y úsalo para explorar la función de filtrado en un navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ya hemos explicado, programar implica mucho más que escribir código. Hay que trabajar con datos y servicios externos, y quizá quieras poner otras automatizaciones a disposición de Copilot. Para ello sirven los servidores MCP: permiten ampliar las herramientas y los servicios integrados en la CLI.

En esta lección:

- aprenderás qué es Model Context Protocol (MCP) y cómo lo usa Copilot CLI;
- añadirás el servidor MCP de Playwright si todavía no está disponible;
- pedirás al agente que controle un navegador y explore la función de filtrado.

## Escenario

Las pruebas unitarias y de extremo a extremo son importantes, pero para validar cambios en la interfaz hay que interactuar con ella. Quieres que Copilot use el sitio web como lo haría una persona usuaria y automatice más comprobaciones, lo que te dará confianza en que los cambios funcionan como se espera.

## ¿Qué es Model Context Protocol (MCP)?

El [Model Context Protocol (MCP)][mcp-blog-post] permite a los agentes de IA comunicarse con herramientas y servicios externos en tiempo real, consultar información actualizada y realizar acciones en tu nombre.

Los agentes acceden a estas herramientas y recursos mediante un servidor MCP, que hace de puente entre el agente y las herramientas o servicios externos. Cada servidor MCP proporciona un conjunto de herramientas y recursos.

Algunos servidores MCP conocidos:

- **[Servidor MCP de GitHub][github-mcp]**: proporciona acceso a API para administrar repositorios, incidencias y solicitudes de cambios.
- **[Servidor MCP de Playwright][playwright-mcp-server]**: ofrece automatización de navegador con Playwright.

Hay muchos otros servidores MCP. GitHub aloja un [registro MCP][mcp-registry] para facilitar su búsqueda y las contribuciones al ecosistema.

> [!CAUTION]
> Trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de usar uno, revisa su código fuente, verifica quién lo publica y considera las implicaciones de seguridad.

## Añade el servidor MCP de Playwright

Si el servidor MCP de Playwright todavía no está disponible, añádelo para que Copilot pueda interactuar con el sitio web.

> [!NOTE]
> Si Playwright MCP ya está configurado en Copilot CLI, omite estos pasos y continúa en la siguiente sección.

1. Vuelve al codespace.
2. En Copilot CLI, abre el cuadro para añadir servidores MCP:

   ```plaintext
   /mcp add
   ```

3. Escribe `playwright` como nombre y pulsa <kbd>Tab</kbd>.
4. Confirma el tipo de servidor **STDIO** pulsando <kbd>Enter</kbd> y, después, pulsa <kbd>Tab</kbd>.
5. Pega lo siguiente en el cuadro **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pulsa <kbd>Control</kbd>+<kbd>S</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para guardar el nuevo servidor MCP.
7. Pulsa <kbd>Esc</kbd> para salir del cuadro MCP.

## Pide a Copilot que explore la función con Playwright

Antes has comprobado manualmente que la función se comporta como esperabas. Ahora usarás el servidor MCP de Playwright disponible en Copilot para repetir la comprobación.

1. Pide a Copilot que use el servidor MCP de Playwright para validar la función:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Normalmente no hace falta indicar expresamente que use el servidor MCP: Copilot suele elegirlo por su cuenta. Aun así, mencionarlo ayuda a orientar la tarea, obtener resultados más coherentes y ahorrar algunos tokens.

2. Observa los pasos que sigue Copilot en el navegador para confirmar el funcionamiento.
3. Lee el informe y comprueba que todo funcione como esperabas.

Copilot iniciará el servidor, usará Playwright para interactuar con el sitio, detendrá el servidor y te presentará un informe.

## Resumen y siguientes pasos

Enhorabuena: has usado el servidor MCP de Playwright para explorar la función en un navegador real desde Copilot CLI. En esta lección:

- has aprendido qué es MCP y cómo lo usa Copilot CLI;
- has añadido el servidor MCP de Playwright si todavía no estaba disponible;
- has pedido al agente que controle un navegador y explore la función de filtrado.

A continuación, [crearás un agente personalizado de control de calidad][next-lesson] que combine las aptitudes y las herramientas del navegador.

## Recursos

- [Qué es MCP y por qué todo el mundo habla de ello][mcp-blog-post]
- [Servidor MCP de Playwright de Microsoft][playwright-mcp-server]
- [Añadir servidores MCP a Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
