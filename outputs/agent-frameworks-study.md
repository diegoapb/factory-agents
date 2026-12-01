---
type: output
format: document
created: 2026-11-30
---
# Frameworks para agentes de dominio específico

> Cuándo usar un framework para construir un agente, y cuándo no. Compara el Claude Agent SDK, Google ADK, la Standard Agent Specification y la opción de no usar framework. Termina con una recomendación para la fábrica de QA ([[projects/factory-agents/outputs/qa-factory-validation-design|qa-factory-validation-design]]).

**Origen de lo que hay aquí.**
- El concepto de agente de dominio específico sale de la wiki: [[projects/factory-agents/wiki/definitions/domain-specific-agent|domain-specific-agent]] y [[projects/factory-agents/wiki/definitions/agent-anatomy|agent-anatomy]].
- Los datos de cada framework salen de su documentación oficial, leída el 2026-11-30 (ver «Fuentes»). Todavía no están en la wiki.
- Los criterios y la recomendación son análisis de este proyecto.

## 1. Qué tiene que dar un framework a un agente de dominio específico

Un agente de dominio específico es un harness con alcance cerrado (Schroeder, 9:32 y 13:53). Para construirlo hacen falta:

| Pieza | Qué es |
| --- | --- |
| **Loop** | Llamar al modelo, ejecutar herramientas y repetir, con un límite de pasos. |
| **Herramientas cerradas** | Solo las que necesita, con permisos que impone el runtime y no el modelo. |
| **Modelo fijo** | El que mejor rinde en esa tarea, con modelos de respaldo. |
| **Hooks** | Código determinista en momentos fijos: antes y después de cada herramienta o del modelo. |
| **Estado** | La conversación y los datos, que sobreviven a errores. |
| **Composición** | Usar a otros agentes como subagentes. |
| **Evaluación** | Correr casos de prueba y medir cuántos pasan. |

Un framework vale la pena cuando te da varias de estas piezas resueltas. Si solo necesitas una o dos, es peso de más.

## 2. Criterios para decidir

### ¿Hace falta un framework?

```mermaid
flowchart TD
    A["¿La tarea es una sola llamada al modelo<br/>con entrada y salida fijas?"] -- sí --> N1["Sin framework:<br/>API directa + salida estructurada"]
    A -- no --> B["¿Necesita varios pasos<br/>y herramientas?"]
    B -- "pocas herramientas propias,<br/>sin archivos ni shell" --> N2["Sin framework:<br/>tool runner del SDK de la API"]
    B -- "archivos, shell, MCP,<br/>subagentes o permisos" --> F["Framework"]
```

### Si hace falta, ¿cuál?

| # | Criterio | Pregunta |
| --- | --- | --- |
| 1 | **Modelos** | ¿Siempre Claude, o necesito otros proveedores? Por ejemplo, un validador de otra marca. |
| 2 | **Lenguaje** | ¿En qué lenguaje trabaja el equipo que lo va a mantener? |
| 3 | **Dónde corre** | ¿En local, en la nube de un proveedor o en contenedores propios? |
| 4 | **Herramientas listas** | ¿Necesito leer y escribir archivos, correr comandos o usar MCP sin programarlo? |
| 5 | **Control de permisos** | ¿Puedo impedir, no solo pedir, que use una herramienta o lea una ruta? |
| 6 | **Flujos deterministas** | ¿Necesito pasos fijos (secuencia, paralelo, bucle) además de los que decide el modelo? |
| 7 | **Evaluación incluida** | ¿Trae cómo correr casos de prueba y medir resultados? |
| 8 | **Portabilidad** | ¿Otro equipo tiene que poder instalar y reusar el agente tal cual? |
| 9 | **Madurez** | ¿Versión estable, más de un runtime, comunidad y soporte? |
| 10 | **Peso y costo** | ¿Cuánta memoria y cuántos procesos consume cada agente? |
| 11 | **Licencia y términos** | ¿Qué permite y qué exige? |

## 3. Las opciones

### Claude Agent SDK (Anthropic)

Una librería en Python y TypeScript que corre el mismo motor de Claude Code como subproceso.

| Pros | Contras |
| --- | --- |
| Trae listas las herramientas de archivos, shell, búsqueda y web, además de MCP, subagentes, skills y sesiones. | **Solo modelos Claude**: la API de Anthropic, Bedrock, Vertex y Foundry. |
| El control de permisos más fino de los tres. El orden es hook → reglas de denegar → reglas de preguntar → modo → reglas de permitir → `canUseTool`. Una regla de denegar se cumple en cualquier modo. | Sin evaluación incluida: hay que armar los casos de prueba a mano. |
| Más de 30 eventos de hook. `PreToolUse` puede bloquear o reescribir una llamada. | Cada sesión es un subproceso. Como punto de partida se sugiere 1 GiB de RAM por agente. |
| Subagentes con sus propias herramientas, modelo y límites de turnos y de costo. | Parte del motor de Claude Code, un agente general. Hay que cerrarlo bien (herramientas, modo y configuración que carga) para que sea de dominio específico. |
| Corre igual en una Mac local que en un contenedor. | Términos comerciales de Anthropic; no es código abierto. |
| TypeScript, el mismo lenguaje del equipo de React Native. | Sin timeout total por sesión ni plazo por subagente: hay que ponerlos desde afuera. |

### Google ADK (Agent Development Kit)

Un framework de código abierto en Python, TypeScript, Go, Java y Kotlin. Va por la versión 2.x.

| Pros | Contras |
| --- | --- |
| **Multimodelo:** Gemini, Claude, OpenAI, Ollama, vLLM y LiteLLM. | **En TypeScript, Claude solo funciona a través de Google Cloud**, sin la API de Anthropic directa. En Python sí funciona directo. |
| **Evaluación incluida:** archivos de prueba, eval sets, `adk eval` y criterios de trayectoria y de respuesta. | Los criterios de evaluación que juzga un modelo necesitan el servicio de evaluación de Vertex. |
| **Flujos deterministas:** Sequential, Parallel y Loop, grafos y flujos dinámicos. | No trae herramientas de archivos ni de shell como el Agent SDK: hay que programarlas o tomarlas de un MCP. |
| Callbacks antes y después del agente, del modelo y de cada herramienta. Sirven de guardas. | El control de permisos se arma con callbacks; no hay un sistema de reglas. |
| Interfaz de desarrollo (`adk web`) con trazas y evaluaciones. Soporta MCP y A2A. | El ecosistema y el despliegue gestionado empujan hacia Google Cloud. Igual se puede correr en local o en Docker. |
| Licencia Apache 2.0 (por confirmar en el repo). | Algunas piezas siguen experimentales, como el ruteo de agentes y Claude en Go. |

### Standard Agent Specification

Una especificación abierta (licencia MIT, versión 0.2.0) que define el agente como un paquete npm en TypeScript y fija lo que debe cumplir el runtime que lo ejecuta. Es la propuesta de Schroeder.

| Pros | Contras |
| --- | --- |
| **La más alineada con el concepto:** agentes de dominio específico, portables y componibles (los cinco principios de la wiki). | **Inmadura:** versión 0.2.0 y un solo runtime listado (Standard Agents Builder, sobre Cloudflare Workers). |
| Proveedor neutral: el modelo se conecta con `defineProvider`. | No encontré en la documentación un proveedor oficial para Claude ni soporte de MCP. Hay que verificarlo. |
| Hilos durables por especificación: los mensajes se guardan antes de seguir. | Sin evaluación ni pruebas en la especificación. |
| Hooks, subagentes como hilos hijos y ejecución de código aislada. | Correrlo en una Mac local con Maestro, emuladores y Figma no está resuelto: el runtime de referencia vive en la nube de Cloudflare. |
| El agente se empaqueta y se reusa como un paquete npm. | Comunidad pequeña: unas 150 estrellas en GitHub al 2026-11-30. |

### Sin framework

La API de Claude directamente, o el tool runner de su SDK para un loop con pocas herramientas.

| Pros | Contras |
| --- | --- |
| Lo más simple y liviano: un proceso y una llamada. | Todo lo que no sea el loop se programa a mano: permisos, estado, reintentos y subagentes. |
| Control total y nada que entender de más. | No escala bien si el agente crece. |
| Ideal para un juez: entrada fija, salida estructurada y fácil de evaluar. | |

## 4. Comparación

| Criterio | Agent SDK | ADK | Standard Agents | Sin framework |
| --- | --- | --- | --- | --- |
| Modelos | Solo Claude | Muchos | Muchos (por diseño) | El que llames |
| TypeScript con Claude | Sí, directo | Solo por Google Cloud | Por verificar | Sí |
| Corre en una Mac local | Sí | Sí | No resuelto | Sí |
| Herramientas listas (archivos, shell) | Sí | No | No | No |
| MCP | Sí | Sí | No encontrado | A mano |
| Control de permisos | Reglas + hooks | Callbacks | Hooks | A mano |
| Flujos deterministas | Por código | Sí, incluidos | Por código | Por código |
| Evaluación incluida | No | Sí | No | No |
| Portabilidad del agente | Media | Media | Alta | Baja |
| Madurez | Alta | Alta | Baja | — |
| Peso por agente | Alto (subproceso) | Medio | Medio | Bajo |
| Licencia | Comercial de Anthropic | Apache 2.0 (por confirmar) | MIT | — |

## 5. Recomendación para la fábrica de QA

La fábrica tiene estas restricciones:
- Corre en la Mac del desarrollador, junto a los emuladores.
- Usa modelos Claude.
- El equipo trabaja en TypeScript.
- Necesita MCP (Azure DevOps y Figma) y la CLI de Maestro.
- El validador funcional **no puede** leer el código.

| Agente | Usar | Por qué |
| --- | --- | --- |
| Orquestador de contrato | Agent SDK | MCP de Azure DevOps y Figma, conversación con el PO y un subagente. |
| Lector de Figma | Agent SDK (subagente) | Solo el MCP de Figma y escribir en la carpeta del contrato. |
| Validador de contrato | Agent SDK, solo lectura | Lee el contrato y escribe el reporte. Modelo distinto del orquestador. |
| Validador mecánico | Script + Agent SDK solo lectura | Lint, `tsc` y Jest son comandos fijos. El agente solo revisa el cambio. |
| Coordinador funcional | Agent SDK | Lanza a los ejecutores como subagentes y escribe el reporte. |
| Ejecutores Android / iOS | Agent SDK | Necesitan shell (Maestro, `adb`, `simctl`) con permisos cerrados y hooks que bloqueen rutas. |
| Juez visual | **Sin framework** | Una llamada con dos imágenes y una salida estructurada. Es el más fácil de evaluar. |

**Por qué no ADK:** con TypeScript, Claude solo funciona a través de Google Cloud, y la fábrica es local. Tendría sentido si la fábrica pasara a Python o si se quisiera un validador de otro proveedor.

**Por qué no Standard Agents todavía:** la idea es la correcta, pero hoy no corre en local junto a Maestro y los emuladores, y no encontré soporte para Claude ni para MCP. Conviene usarla como guía de diseño: describir cada agente con su anatomía (modelo, prompt, herramientas, subagentes, reglas, hooks, efectos e hilo). Así migrarlo después cuesta menos.

### Qué hay que cuidar con el Agent SDK

Estas son las reglas para que un agente del SDK sea de dominio específico y no un Claude Code con instrucciones:

1. **Prompt propio** en lugar del de Claude Code.
2. **Lista cerrada de herramientas** con `tools`, más `disallowedTools` para lo que nunca debe correr.
3. **Modo `dontAsk`:** lo que no está permitido se niega, sin preguntar.
4. **Un hook `PreToolUse`** que bloquee cualquier ruta fuera de la carpeta de la corrida. Es la garantía de que el validador funcional no lee el código.
5. **Que no cargue la configuración personal** del desarrollador (`~/.claude`). Por defecto carga skills de ahí, igual que Claude Code.
6. **Límites desde afuera:** `maxTurns`, `maxBudgetUsd` y un timeout total.
7. **Casos de prueba por agente**, porque el SDK no trae evaluación. Se pueden imitar los de ADK: entrada, herramientas esperadas y salida esperada.

**El costo de esta elección:** el patrón «otro modelo para validar» queda limitado a modelos Claude distintos (Opus y Sonnet). Si más adelante se quiere un validador de otro proveedor, ese agente puede ir sin framework o en ADK.

## 6. Preguntas abiertas

- ¿La Standard Agent Specification tiene, o tendrá, un proveedor para Claude, soporte de MCP y un runtime local?
- ¿Cuánta memoria usan cinco agentes del SDK en una Mac con dos emuladores encendidos?
- ¿Bastan modelos Claude distintos para que el validador no comparta los sesgos del creador, o hace falta otro proveedor?

## Fuentes

Leídas el 2026-11-30. Son externas a la wiki: para integrarlas habría que capturarlas en el inbox.

- Claude Agent SDK: [visión general](https://code.claude.com/docs/en/agent-sdk/overview) · [permisos](https://code.claude.com/docs/en/agent-sdk/permissions) · [hooks](https://code.claude.com/docs/en/agent-sdk/hooks) · [subagentes](https://code.claude.com/docs/en/agent-sdk/subagents) · [hosting](https://code.claude.com/docs/en/agent-sdk/hosting) · [MCP](https://code.claude.com/docs/en/agent-sdk/mcp)
- Google ADK: [inicio](https://adk.dev/) · [Claude en ADK](https://adk.dev/agents/models/anthropic/) · [evaluación](https://adk.dev/evaluate/) · [flujos](https://adk.dev/workflows/) · [MCP](https://adk.dev/tools-custom/mcp-tools/) · [callbacks](https://adk.dev/callbacks/types-of-callbacks/) · [despliegue](https://adk.dev/deploy/)
- Standard Agent Specification: [repositorio](https://github.com/standardagents/spec) · [agentes](https://standardagentspec.org/0.2.0/specification/agents) · [proveedores](https://standardagentspec.org/0.2.0/specification/providers) · [runtime](https://standardagentspec.org/0.2.0/infrastructure/runtime) · [empaquetado](https://standardagentspec.org/0.2.0/distribution/packaging) · [runtimes](https://standardagentspec.org/runtimes)
- Justin Schroeder, la charla: [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]]
