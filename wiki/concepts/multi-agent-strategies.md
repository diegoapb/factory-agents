---
type: concept
created: 2026-11-25
updated: 2026-11-25
---
# Estrategias multiagente

*Multi-agent strategies.* Las cinco formas básicas en que los agentes se comunican entre sí. Son piezas que se combinan para armar un sistema.

> [!note] Las cinco estrategias
> 1. **Delegación** (*delegation*): un agente crea otro, le encarga algo y recibe la respuesta. Es la más simple y la que casi todos implementan primero; el ejemplo típico son los subagentes ([2:07](https://www.youtube.com/watch?v=ow1we5PzK-o&t=122s)).
> 2. **Creador–verificador** (*creator–verifier*): un agente construye y otro revisa. El que construyó quiere que su trabajo funcione; uno con contexto limpio encuentra más fallos ([2:28](https://www.youtube.com/watch?v=ow1we5PzK-o&t=143s)).
> 3. **Comunicación directa** (*direct communication*): los agentes se hablan sin coordinador central. Es difícil de lograr: el estado se fragmenta y no hay una única fuente de verdad ([2:52](https://www.youtube.com/watch?v=ow1we5PzK-o&t=167s)).
> 4. **Negociación** (*negotiation*): los agentes se comunican por un recurso compartido, como la misma API o la misma parte del código. Funciona mejor cuando ambos pueden ganar ([3:09](https://www.youtube.com/watch?v=ow1we5PzK-o&t=184s)).
> 5. **Difusión** (*broadcast*): un agente envía información a muchos: avances, contexto nuevo, restricciones comunes. Es clave para mantener la coherencia en tareas largas ([3:23](https://www.youtube.com/watch?v=ow1we5PzK-o&t=198s)).

## Definiciones

**Luke Alvoeiro, Factory** — [[projects/factory-agents/wiki/sources/alvoeiro-multi-agent-architecture-talk|alvoeiro-multi-agent-architecture-talk]] · [[projects/factory-agents/raw/The Multi-Agent Architecture That Actually Ships — Luke Alvoeiro, Factory#Taxonomy of five frontier multi-agent frameworks|transcripción]] · [video, 2:02](https://www.youtube.com/watch?v=ow1we5PzK-o&t=117s)

> «I want to propose a simple taxonomy. There's five frontier multi-agent frameworks.»

- Las presenta como una taxonomía para ordenar un campo donde cada quien usa su propio marco y sus propios términos ([1:50](https://www.youtube.com/watch?v=ow1we5PzK-o&t=105s)).
- Son bloques de construcción: *Missions*, el sistema de Factory, combina cuatro de ellas (delegación, creador–verificador, difusión y negociación) en un solo flujo ([4:03](https://www.youtube.com/watch?v=ow1we5PzK-o&t=238s)).

**Nombre del término.** Alvoeiro las llama «frameworks» al hablar; el resumen de la charla dice «strategies», que es el nombre que se usa aquí.

## En qué coinciden y en qué difieren

Solo hay una definición por ahora.

## Relaciones

Ninguna anotada todavía.
