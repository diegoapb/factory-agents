---
type: concept
created: 2026-11-29
updated: 2026-11-29
---
# Plano de datos

*Data plane.* Donde se hace el trabajo: todo lo que el plano de control gobierna.

> [!note] Qué contiene
> La flota de agentes, las herramientas y servidores MCP, los modelos, y los datos y sistemas de la organización.

## Definiciones

**Nishant Gupta, Meta** — [[projects/factory-agents/wiki/sources/gupta-agent-control-plane-talk|gupta-agent-control-plane-talk]] · [[projects/factory-agents/raw/The Agent Control Plane Managing Thousands of AI Agents  Nishant Gupta at Agent Conf 2026#Reference architecture|transcripción]] · [video](https://www.youtube.com/watch?v=6qchRcjga38)

- Está abajo en la arquitectura: los agentes que construyes, las herramientas y servidores MCP a los que acceden, los modelos, los datos de la organización y los sistemas tradicionales ([12:41](https://www.youtube.com/watch?v=6qchRcjga38&t=756s)).
- El plano de control le impone las restricciones y saca de él las trazas ([13:02](https://www.youtube.com/watch?v=6qchRcjga38&t=777s)).

> [!warning] Dos listas distintas en la misma charla
> Antes, en el minuto [4:21](https://www.youtube.com/watch?v=6qchRcjga38&t=256s), Gupta dice que el plano de datos tiene «task, compute, identities». En la arquitectura final ([12:41](https://www.youtube.com/watch?v=6qchRcjga38&t=756s)) la lista es otra y la identidad aparece como función del plano de control (permisos).

El dibujo de la arquitectura completa está en [[projects/factory-agents/wiki/concepts/agent-control-plane|agent-control-plane]].

## En qué coinciden y en qué difieren

Por ahora hay una sola definición.

## Relaciones

- es gobernado por el plano de control: la relación está escrita en [[projects/factory-agents/wiki/concepts/agent-control-plane|agent-control-plane]].
