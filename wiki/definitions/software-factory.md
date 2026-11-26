---
type: concept
created: 2026-11-25
updated: 2026-11-25
---
# Fábrica

*Software factory.* Un ciclo en el que personas y agentes hacen trabajo juntos: las personas meten el trabajo, los agentes lo llevan por etapas y el sistema se mide para mejorar. Su definición completa vive en código.

> [!note] En una mirada
> - **Entra trabajo:** una issue, un mensaje, una alerta o un horario lo dispara.
> - **Un agente central lo reparte** a agentes especializados: triage, especificación, implementación, revisión.
> - **Cada agente corre aislado**, con su propio modelo, herramientas y permisos.
> - **Todo se registra y se puntúa.**
> - **La fábrica se corrige a sí misma:** propone cambios a su propia definición.

## En palabras

**Zach Lloyd, Warp** — [[projects/factory-agents/wiki/sources/lloyd-self-improving-software-factory-talk|lloyd-self-improving-software-factory-talk]] · [video, 3:07](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=182s)

> «Every company is going to set up a loop in the cloud where a combination of humans and agents do work.»

- Las personas ponen el trabajo; los agentes hacen las partes del ciclo: triage, especificación, implementación y verificación ([3:07](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=182s)).
- Se piensa como infraestructura, no como un producto ni un compañero de equipo. Debe ser abierta, adaptable y estar definida en código ([4:02](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=237s)).
- Estar definida en código significa tener una definición estricta: qué flujos, qué skills, qué MCP y dónde corre todo. Versionada, se pueden probar versiones distintas y los agentes pueden cambiarla ([4:45](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=280s)).

## En código

**Documentación de Warp** — [[projects/factory-agents/wiki/sources/warp-factory-definition-docs|warp-factory-definition-docs]]

> «A factory definition is a versioned tree of YAML and Markdown files rooted at `factory.yaml`.»

| Pieza | Qué define |
| --- | --- |
| `factory.yaml` | La fábrica: nombre, repositorios, secretos, herramientas, integraciones y valores por defecto de los agentes. |
| `agents/` | Cada agente: arriba su configuración (modelo, entorno, herramientas), abajo sus instrucciones. Uno es el *foreman*, que recibe todo primero y reparte. |
| `automations/` | Los disparadores: qué evento o qué horario pone a trabajar a un agente. |
| `runners/` | Dónde corre cada agente: sistema operativo, tamaño de máquina e imagen. |
| `skills/` | Skills que comparten todos los agentes. |
| `webhooks/` | Fuentes de eventos externas. |
| `scorers/` | Agentes que puntúan de 0 a 1 cada conversación terminada. |
| `benchmarks/` | Tareas propias, repetibles, para comparar modelos y configuraciones. |

Fuentes de la tabla: [[projects/factory-agents/wiki/sources/warp-factory-definition-docs|warp-factory-definition-docs]] y [[projects/factory-agents/wiki/sources/warp-factory-as-code-blog|warp-factory-as-code-blog]]. La definición guarda configuración; el entorno de ejecución y los datos de cada ejecución viven aparte ([[projects/factory-agents/wiki/sources/warp-factory-definition-docs|warp-factory-definition-docs]]).

El manifiesto mínimo, tal como lo muestra la documentación:

```yaml
schemaVersion: v1alpha1
name: payments-factory
repositories:
  - owner: acme
    name: payments-service
agentDefaults:
  model: auto
```

Hay configuraciones completas para copiar en [[projects/factory-agents/wiki/sources/warp-factory-examples-repo|warp-factory-examples-repo]].

## En qué coinciden y en qué difieren

Las cuatro fuentes son de Warp, así que por ahora hay una sola voz. Falta contrastarla con otra empresa.

## Relaciones

- se mide con → [[projects/factory-agents/wiki/definitions/measurement-strategies|measurement-strategies]] — según [[projects/factory-agents/wiki/sources/lloyd-self-improving-software-factory-talk|lloyd-self-improving-software-factory-talk]]
- está hecha de → [[projects/factory-agents/wiki/definitions/domain-specific-agent|domain-specific-agent]] (los agentes especializados a los que reparte el *foreman*) — según [[projects/factory-agents/wiki/sources/warp-factory-as-code-blog|warp-factory-as-code-blog]]

## Preguntas abiertas

- ¿Cómo define una fábrica alguien que no sea Warp?
- Estas fuentes hablan de fábricas de software. ¿Qué cambia en una fábrica de agentes para otro tipo de trabajo?
