---
type: concept
created: 2026-11-25
updated: 2026-11-25
---
# Agente de dominio específico

*Domain-specific agent.* Un agente acotado a un solo proceso, con sus propias herramientas y su propio modelo. No todo agente lo es: un agente general, al que se le suman herramientas y skills, queda fuera de este término ([5:15](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=310s), [7:20](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=435s)).

> [!note] Los cinco principios
> 1. **Independiente del proveedor:** se aloja donde uno quiera y usa los modelos que necesite.
> 2. **Específico de un dominio:** hace un solo trabajo.
> 3. **Acoplado a un modelo:** rinde mejor emparejado con un modelo concreto.
> 4. **Componible:** se ensambla con otros para formar algo mayor.
> 5. **Portable:** se empaqueta y se entrega a otro.
>
> Schroeder, [14:03](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=838s) — [[projects/factory-agents/raw/Every Company Is Building Agents That Can't Work Together - Justin Schroeder, Standard Agents#Core principles and architecture|transcripción]]

## Definiciones

**Justin Schroeder, Standard Agents** — [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]] · [[projects/factory-agents/raw/Every Company Is Building Agents That Can't Work Together - Justin Schroeder, Standard Agents#Core principles and architecture|transcripción]] · [video, 13:38](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=813s)

> «Agents are deterministic software that harness the non-deterministic results produced by models in pursuit of a desired objective.»

En español: un agente es software determinista que encauza los resultados no deterministas de los modelos para alcanzar un objetivo.

- **Un buen agente es un buen harness.** Se puede pensar en un agente como una instancia de un harness ([13:53](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=828s)).
- **Por dentro es un paquete de código** ([15:10](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=905s)): modelo, prompt de sistema, herramientas, subagentes, reglas, hooks, efectos y el hilo de conversación.
- **Corre en un runtime**, igual que un lenguaje corre en el suyo ([14:57](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=892s)).
- **Standard agent** es el agente de dominio específico escrito según la *Standard Agent Specification* ([13:02](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=777s)).

**Alcance del término.** Schroeder presenta la cita como su definición de «agents», sin más. En este proyecto se aplica solo a los agentes de dominio específico, que son el tema de su charla; es una decisión del proyecto, anotada en la ficha.

## En qué coinciden y en qué difieren

Solo hay una definición por ahora.

## Relaciones

Ninguna anotada todavía: faltan las páginas de las entidades con las que se relaciona.
