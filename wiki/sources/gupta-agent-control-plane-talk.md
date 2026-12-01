---
type: source
raw: "raw/The Agent Control Plane Managing Thousands of AI Agents  Nishant Gupta at Agent Conf 2026.md"
url: https://www.youtube.com/watch?v=6qchRcjga38
author: Nishant Gupta
published: 2026-09-22
created: 2026-11-29
updated: 2026-11-29
---
# The Agent Control Plane: Managing Thousands of AI Agents

Charla de Nishant Gupta en Agent Conf 2026, publicada en el canal de Callstack. [[projects/factory-agents/raw/The Agent Control Plane Managing Thousands of AI Agents  Nishant Gupta at Agent Conf 2026|Transcripción original]].

## Resumen

Operar un agente es una tarea de desarrollo; operar miles exige un plano de control. Gupta propone separar un plano de datos (agentes, herramientas, modelos, datos) de un plano de control que gobierna la flota con siete funciones, y aplicar prácticas de sistemas distribuidos como canary releases y kill switches.

## Ideas clave

- Así como el cómputo pasó de hipervisores al plano de control de Kubernetes, los agentes necesitan un plano de control para gestionar cientos o miles de instancias ([3:57](https://www.youtube.com/watch?v=6qchRcjga38&t=237s)).
- El plano de datos tiene las tareas, el cómputo y las identidades; el plano de control gestiona el ciclo de vida, la identidad y la observabilidad ([4:21](https://www.youtube.com/watch?v=6qchRcjga38&t=261s)).
- Inventario único de la flota, fácil de buscar: qué agente es dueño de qué datos y cuál cumple qué función ([5:54](https://www.youtube.com/watch?v=6qchRcjga38&t=354s)).
- Cada agente tiene un ciclo de vida definido: se aprovisiona, se prueba, se evalúa, se despliega y se retira ([6:23](https://www.youtube.com/watch?v=6qchRcjga38&t=383s)).
- En la arquitectura, el plano de datos abajo: agentes, herramientas y servidores MCP, modelos, datos de la organización y sistemas tradicionales ([12:41](https://www.youtube.com/watch?v=6qchRcjga38&t=761s)).
- Cualquier cambio crea una versión nueva del agente, que se despliega primero a poco tráfico y se compara por KPIs con la de producción ([13:51](https://www.youtube.com/watch?v=6qchRcjga38&t=831s), [14:15](https://www.youtube.com/watch?v=6qchRcjga38&t=855s)).
- Los kill switches con alcance apagan en segundos un agente, una herramienta o un servidor MCP, para todos los clientes o para uno ([14:44](https://www.youtube.com/watch?v=6qchRcjga38&t=884s)).
- Los grandes laboratorios convergen en la misma arquitectura: plano de datos, plano de control y siete funciones de gobierno ([18:48](https://www.youtube.com/watch?v=6qchRcjga38&t=1128s)).

> [!warning] Palabra mal transcrita
> En el minuto 6:23 la transcripción dice «duplicated»; por contexto, casi seguro es «deprecated» (retirado).

## Conceptos que toca

- [[agent-lifecycle|agent-lifecycle]]
- [[projects/factory-agents/wiki/concepts/agent-control-plane|agent-control-plane]]
- [[projects/factory-agents/wiki/concepts/data-plane|data-plane]]

Extraído hasta ahora: los dos planos, las siete funciones de gobierno, la arquitectura de referencia y el ciclo de vida. Leída completa. Faltan los modos de falla, las prácticas de operación a escala (límites de flota, detección de anomalías) y el modelo de madurez *crawl, walk, run*.
