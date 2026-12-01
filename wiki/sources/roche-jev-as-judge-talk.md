---
type: source
raw: "raw/How We Tested Jev as an Agent Eval Judge with LangSmith + Deep Agents.md"
url: https://www.youtube.com/watch?v=9mNnoPdT0q0
author: Seán Roche
published: 2026-11-25
created: 2026-11-29
updated: 2026-11-29
---
# How We Tested Jev as an Agent Eval Judge

Charla de Seán Roche (LangChain) en el LangChain SF Meetup con TypeSafe AI, publicada en el canal de LangChain. [[projects/factory-agents/raw/How We Tested Jev as an Agent Eval Judge with LangSmith + Deep Agents|Transcripción original]].

## Resumen

Roche cuenta cómo él y Daniel Shea probaron Jev, de TypeSafe AI, como juez de evaluaciones de agentes. Puntuaron 100 veces cinco trazas fijas con Jev y con tres jueces LLM: Jev fue el más consistente, el más rápido y el más barato. El propio Roche avisa de que la prueba es pequeña y de que no midieron si Jev se puede alinear con el criterio humano.

## Ideas clave

- Una evaluación de agentes tiene entradas, la salida del agente y una puntuación que asigna un evaluador; sirve para probar antes de producción y para monitorear en producción ([1:23](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=78s)).
- Hasta ahora había dos tipos de evaluador. El de código es barato, rápido y determinista, pero poco versátil ([2:49](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=164s)).
- El otro, un LLM como juez, es versátil pero cuesta más, es más lento y obliga a preguntar quién evalúa al evaluador ([4:14](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=249s)).
- Las primitivas de Jev (elegir una categoría, puntuar en una escala continua, responder verdadero o falso) se parecen a evaluadores ([5:13](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=308s)).
- El experimento: cinco trazas fijas de un agente del clima hecho con Deep Agents, guardadas en LangSmith y puntuadas 100 veces por cada juez ([6:42](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=397s)).
- Separan exactitud (¿coincidimos con su decisión?) de precisión (¿decide siempre lo mismo?) y miden sobre todo la precisión ([8:27](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=502s)).
- En puntuación continua, la varianza media de los jueces LLM fue 92, 433 y 913 veces la de Jev ([10:44](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=639s)).
- Jev fue el juez más rápido y el más barato ([11:18](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=673s)).
- El costo importa sobre todo al monitorear: con un aparato de pruebas de 8.000 dólares al mes hay que elegir qué porcentaje de las trazas se evalúa ([12:38](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=753s)).
- Límites que declara: la prueba es pequeña, no saben por qué Jev es más preciso y no midieron la alineabilidad ([13:21](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=796s)).

> [!warning] Nombres y modelos mal transcritos
> La transcripción escribe «Sean Roach» y «Daniel Shay»; la descripción del video dice Seán Roche y Daniel Shea. También dice «GPT-4.6» en el minuto 7:21, donde la descripción dice GPT-5.6 Luna y GPT-5.6 Terra.

## Conceptos que toca

- [[projects/factory-agents/wiki/entities/jev|jev]]
- [[projects/factory-agents/wiki/entities/daniel-shea|daniel-shea]]
- [[projects/factory-agents/wiki/entities/sean-roche|sean-roche]]

Extraído hasta ahora: qué es Jev según la charla, el experimento y sus autores. Leída completa. Faltan una definición de «evaluación de agentes» y de «LLM como juez», y las entidades LangChain, LangSmith, Deep Agents y TypeSafe AI.
