---
type: concept
created: 2026-11-25
updated: 2026-11-30
---
# Misión

*Mission.* La forma en que Factory organiza un trabajo largo entre varios agentes: describes un objetivo, apruebas un plan y el sistema lo ejecuta durante horas o días ([4:03](https://www.youtube.com/watch?v=ow1we5PzK-o&t=238s)). No es una sola sesión de un agente, sino un conjunto de agentes que se pasan el trabajo con relevos estructurados y un estado compartido ([4:27](https://www.youtube.com/watch?v=ow1we5PzK-o&t=262s)).

Fuente: Luke Alvoeiro, Factory — [[projects/factory-agents/wiki/sources/alvoeiro-multi-agent-architecture-talk|alvoeiro-multi-agent-architecture-talk]] · [[projects/factory-agents/raw/The Multi-Agent Architecture That Actually Ships — Luke Alvoeiro, Factory#Introducing 'Missions' The three-role architecture (Orchestrator, Workers, Validators)|transcripción]]

> [!note] La premisa de cada rol
> - **Orchestrator:** define qué significa «terminado» antes de que exista código ([4:42](https://www.youtube.com/watch?v=ow1we5PzK-o&t=277s)).
> - **Worker:** empieza cada funcionalidad con contexto limpio, sin arrastrar lo anterior ([5:17](https://www.youtube.com/watch?v=ow1we5PzK-o&t=312s)).
> - **Validator:** no ha visto el código antes, así que no tiene nada que defender ([7:59](https://www.youtube.com/watch?v=ow1we5PzK-o&t=474s)).

![[projects/factory-agents/wiki/assets/mission-roles.excalidraw]]

## Etapas

1. **Describir el objetivo.** Dices qué quieres lograr ([4:03](https://www.youtube.com/watch?v=ow1we5PzK-o&t=238s)).
2. **Acotar.** Lo afinas conversando con el orquestador, que pregunta lo que no está claro ([4:42](https://www.youtube.com/watch?v=ow1we5PzK-o&t=277s)).
3. **Aprobar el plan.** El plan trae funcionalidades, hitos y un contrato de validación ([4:42](https://www.youtube.com/watch?v=ow1we5PzK-o&t=277s)).
4. **Ejecutar.** Los trabajadores construyen una funcionalidad a la vez, en serie ([9:50](https://www.youtube.com/watch?v=ow1we5PzK-o&t=585s)).
5. **Validar.** Al cerrar cada hito, los validadores revisan; si hay fallos, se define trabajo correctivo y la misión retoma el rumbo ([6:57](https://www.youtube.com/watch?v=ow1we5PzK-o&t=412s), [8:47](https://www.youtube.com/watch?v=ow1we5PzK-o&t=522s)).

## Roles y responsabilidades

| Rol | Responsabilidad |
| --- | --- |
| **Orquestador** (*orchestrator*) | Planifica. Hace las preguntas, produce el plan y escribe el contrato de validación: qué significa «terminado», antes de que exista código ([4:42](https://www.youtube.com/watch?v=ow1we5PzK-o&t=277s)). |
| **Trabajador** (*worker*) | Implementa. Recibe una funcionalidad con contexto limpio, lee su especificación, la construye, la guarda en Git y deja un relevo escrito: qué hizo, qué faltó y qué problemas encontró ([5:13](https://www.youtube.com/watch?v=ow1we5PzK-o&t=308s), [8:19](https://www.youtube.com/watch?v=ow1we5PzK-o&t=494s)). |
| **Validador** (*validator*) | Verifica. Comprueba que el resultado funciona de punta a punta, no solo que el código se ve bien. No ha visto el código antes, así que no está comprometido con él ([5:38](https://www.youtube.com/watch?v=ow1we5PzK-o&t=333s), [7:59](https://www.youtube.com/watch?v=ow1we5PzK-o&t=474s)). |

Hay dos validadores: uno corre pruebas y revisión de código; el otro usa la aplicación como lo haría una persona ([7:03](https://www.youtube.com/watch?v=ow1we5PzK-o&t=418s)).

## Relaciones

- combina cuatro de las → [[multi-agent-strategies|multi-agent-strategies]] (delegación, creador–verificador, difusión y negociación) — según [[projects/factory-agents/wiki/sources/alvoeiro-multi-agent-architecture-talk|alvoeiro-multi-agent-architecture-talk]]
