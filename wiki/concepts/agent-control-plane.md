---
type: concept
created: 2026-11-29
updated: 2026-11-29
---
# Plano de control de agentes

*Agent control plane.* La capa que gobierna una flota de agentes desde fuera de los agentes mismos: hace cumplir las reglas y recoge lo que pasa.

> [!note] Sus siete funciones mínimas
> Ciclo de vida, políticas, permisos, evaluación, coordinación, observabilidad y escalada a personas.

![[projects/factory-agents/wiki/assets/agent-control-plane-architecture.excalidraw]]

## Definiciones

**Nishant Gupta, Meta** — [[projects/factory-agents/wiki/sources/gupta-agent-control-plane-talk|gupta-agent-control-plane-talk]] · [[projects/factory-agents/raw/The Agent Control Plane Managing Thousands of AI Agents  Nishant Gupta at Agent Conf 2026#Defining the agent control plane|transcripción]] · [video](https://www.youtube.com/watch?v=6qchRcjga38)

> «it's kind of a governing layer which is separate from the agents themselves»

- Hacia abajo, hace cumplir las restricciones sobre el plano de datos (*enforces*) ([13:02](https://www.youtube.com/watch?v=6qchRcjga38&t=777s)).
- Hacia arriba, recoge las trazas y los datos y los entrega (*instruments*) ([13:02](https://www.youtube.com/watch?v=6qchRcjga38&t=777s)).
- Encima están operadores, SRE, *compliance* y producto: observan a través de él y toman decisiones ([13:15](https://www.youtube.com/watch?v=6qchRcjga38&t=790s)).
- Es el mismo paso que dio el cómputo, de hipervisores al plano de control de Kubernetes ([3:57](https://www.youtube.com/watch?v=6qchRcjga38&t=232s)).

| Función | Qué hace | Minuto |
| --- | --- | --- |
| Ciclo de vida | Inventario único de la flota y etapas de cada agente. Ver [[projects/factory-agents/wiki/concepts/agent-lifecycle\|agent-lifecycle]] | [5:40](https://www.youtube.com/watch?v=6qchRcjga38&t=335s) |
| Políticas | Reglas como código, fuera del prompt, que el sistema hace cumplir; por ejemplo, topes de costo con *circuit breakers* | [7:02](https://www.youtube.com/watch?v=6qchRcjga38&t=417s) |
| Permisos | La identidad del agente se trata como una cuenta privilegiada: mínimo privilegio e identidades efímeras | [8:18](https://www.youtube.com/watch?v=6qchRcjga38&t=493s) |
| Evaluación | Fuera de línea, con un conjunto fijo de casos; en línea, sobre una muestra del tráfico real | [9:09](https://www.youtube.com/watch?v=6qchRcjga38&t=544s) |
| Coordinación | Los agentes se hablan con un protocolo explícito, no en lenguaje libre; por ejemplo, A2A | [10:03](https://www.youtube.com/watch?v=6qchRcjga38&t=598s) |
| Observabilidad | Trazas completas con OpenTelemetry: cada llamada a modelo, herramienta, dato y permiso | [10:42](https://www.youtube.com/watch?v=6qchRcjga38&t=637s) |
| Escalada | Una persona revisa lo que la automatización no cubre; los disparadores se definen de antemano | [11:18](https://www.youtube.com/watch?v=6qchRcjga38&t=673s) |

Gupta aclara que son el mínimo y que hay decenas más ([4:51](https://www.youtube.com/watch?v=6qchRcjga38&t=286s)).

## En qué coinciden y en qué difieren

Por ahora hay una sola definición.

## Relaciones

- gobierna → [[projects/factory-agents/wiki/concepts/data-plane|data-plane]] — según [[projects/factory-agents/wiki/sources/gupta-agent-control-plane-talk|gupta-agent-control-plane-talk]]

## Preguntas abiertas

- ¿Qué parte de esto hace falta con pocos agentes? Gupta propone llegar por etapas (*crawl, walk, run*), aún sin extraer.
- La charla de Kong (sin integrar) podría dar otra definición.
