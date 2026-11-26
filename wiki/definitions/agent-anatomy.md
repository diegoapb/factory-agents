---
type: concept
created: 2026-11-25
updated: 2026-11-25
---
# Anatomía de un agente

*Agent anatomy.* Las piezas de las que está hecho un agente de dominio específico. El nombre es de este proyecto; Schroeder lo llama «mapa» ([15:10](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=905s)).

![[projects/factory-agents/wiki/assets/agent-map.excalidraw]]
*El mapa de Schroeder: el agente es un paquete que corre dentro de un runtime ([15:10](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=905s)).*

> [!note] Las ocho piezas
> 1. **Modelo:** el modelo exacto sobre el que corre, con modelos de respaldo ([18:04](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1079s)).
> 2. **Prompt de sistema:** es dueño de un lado de la conversación y puede incluir otros prompts ([19:30](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1165s)).
> 3. **Herramientas:** de tres clases: una función, un prompt o un agente entero ([20:22](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1217s)).
> 4. **Subagentes:** agentes completos, con sus dos lados de conversación ([23:01](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1376s)).
> 5. **Reglas del agente:** aparecen en el mapa; la charla no las explica.
> 6. **Hooks:** código determinista que corre en momentos fijos del ciclo de vida ([23:59](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1434s)).
> 7. **Efectos:** código que se programa para ejecutarse más tarde ([24:24](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1459s)).
> 8. **Hilo:** un entorno propio con mensajes, herramientas, subagentes, almacén de datos y sistema de archivos ([25:05](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1500s)).

## Definiciones

**Justin Schroeder, Standard Agents** — [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]] · [[projects/factory-agents/raw/Every Company Is Building Agents That Can't Work Together - Justin Schroeder, Standard Agents#Core principles and architecture|transcripción]] · [video, 15:10](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=905s)

> «Agents are really just packages with lots of pieces and parts […] model, system prompt, tools, sub agents, agent rules, hooks, effects, and then the thread.»

Todas las piezas se escriben como código, para poder empaquetar y distribuir el agente y para que otros agentes puedan escribirlo ([15:31](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=926s)).

## En qué coinciden y en qué difieren

Solo hay una definición por ahora.

## Relaciones

- es la composición de → [[projects/factory-agents/wiki/definitions/domain-specific-agent|domain-specific-agent]] — según [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]]
