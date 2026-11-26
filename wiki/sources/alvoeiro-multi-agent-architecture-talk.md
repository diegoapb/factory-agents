---
type: source
raw: "raw/The Multi-Agent Architecture That Actually Ships — Luke Alvoeiro, Factory.md"
url: https://www.youtube.com/watch?v=ow1we5PzK-o
author: Luke Alvoeiro
published: 2026-05-06
created: 2026-11-25
updated: 2026-11-25
---
# The Multi-Agent Architecture That Actually Ships

Charla de Luke Alvoeiro (Factory) en el canal AI Engineer. [[projects/factory-agents/raw/The Multi-Agent Architecture That Actually Ships — Luke Alvoeiro, Factory|Transcripción original]].

## Resumen

Propone una taxonomía de cinco estrategias multiagente y muestra cómo Factory las combina en una arquitectura de tres roles: orquestador, trabajadores y validadores.

## Ideas clave

- Cinco estrategias: delegación, creador–verificador, comunicación directa, negociación y difusión.
- *Missions* combina cuatro de ellas en un solo flujo.
- El orquestador escribe un contrato de validación antes de que haya código: define qué es «terminado» sin depender de la implementación ([6:34](https://www.youtube.com/watch?v=ow1we5PzK-o&t=394s)).
- Los validadores no han visto el código y revisan también el comportamiento de punta a punta, no solo el código ([5:45](https://www.youtube.com/watch?v=ow1we5PzK-o&t=345s), [7:59](https://www.youtube.com/watch?v=ow1we5PzK-o&t=479s)).
- Los trabajadores entregan un traspaso estructurado, y el sistema se corrige solo en cada hito ([8:23](https://www.youtube.com/watch?v=ow1we5PzK-o&t=503s)).

## Conceptos que toca

- [[projects/factory-agents/wiki/definitions/multi-agent-strategies|multi-agent-strategies]]
- [[projects/factory-agents/wiki/definitions/measurement-strategies|measurement-strategies]]
- [[projects/factory-agents/wiki/definitions/mission|mission]]

Extraído hasta ahora: la taxonomía (minutos 1:50 a 4:16) y lo relativo a validación (4:42 a 8:47, 12:17, 13:23 y 15:17). También la misión, con sus etapas y roles (4:03 a 10:15). Faltan la selección de modelo por rol y las entidades.
