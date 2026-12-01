---
type: concept
created: 2026-11-29
updated: 2026-11-29
---
# Jev

Producto: un modelo de TypeSafe AI que no genera texto. Recibe un estado y una pregunta tipada, y devuelve una respuesta tipada con su probabilidad. TypeSafe AI llama a esta clase «System One».

> [!note] Por qué importa
> Evaluar un agente es decidir, no redactar. Jev sería un tercer tipo de evaluador, entre el de código (barato pero rígido) y el LLM como juez (versátil pero caro e inconsistente). En la única prueba que hay fue el juez más exacto, más consistente, más rápido y más barato. Es una prueba de cinco casos.

## Qué es

**Daniel Shea y Seán Roche, LangChain** — [[projects/factory-agents/wiki/sources/shea-roche-jev-agent-evaluator-blog|shea-roche-jev-agent-evaluator-blog]] · [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#What is Jev?|texto]] · [blog](https://www.langchain.com/blog/jev-agent-evals-langsmith)

> «Jev is actually not a traditional LLM; it doesn’t generate text.»

> «System One models are a class of AI models built to make fast, structured decisions that software can use directly.»

La segunda cita es de TypeSafe AI, tal como la reproduce el blog.

| Tipo de pregunta | Qué devuelve | Ejemplo del blog |
| --- | --- | --- |
| `Choice` | Una opción entre varias, con probabilidades y confianza | ¿Qué resultado describe mejor esta búsqueda? |
| `Score` | Una puntuación en una rúbrica ordenada, con probabilidades y confianza | ¿Qué tan útil es la respuesta, de 1 a 5? |
| `Noul` | La probabilidad, de 0,0 a 1,0, de que un sí o no sea verdadero | ¿La respuesta final se apoya en la evidencia? |

- Varias preguntas se evalúan en paralelo sobre el mismo estado — [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Why might Jev be a good agent evaluator?|texto]].
- Roche cree que salió el 15 de septiembre; LangSmith lo ofreció como evaluador seis días después ([6:14](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=369s)) — [[projects/factory-agents/wiki/sources/roche-jev-as-judge-talk|roche-jev-as-judge-talk]].

## Por qué importa

- Evaluar un agente es una tarea de decisión, y Jev está diseñado para ese patrón: «Agent evaluation is a decision task» — [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Why might Jev be a good agent evaluator?|texto]].
- El evaluador de código no cubre lo abierto; el LLM como juez es lento, caro y no determinista — [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Why might Jev be a good agent evaluator?|texto]].
- Un juez barato permite evaluar más trazas en producción en vez de muestrear el 10 % ([12:38](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=753s)) — [[projects/factory-agents/wiki/sources/roche-jev-as-judge-talk|roche-jev-as-judge-talk]].

| Medida | Jev | Jueces LLM | Fuente |
| --- | --- | --- | --- |
| Exactitud en aprobado o reprobado | 100 % de 500 decisiones | Terra 99,8 %, Luna 96,4 %, Claude 80,0 % | [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Accuracy\|texto]] |
| Varianza media en puntuación continua | 0,0000149 | Claude 92 veces más, Luna 433, Terra 913 | [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Precision\|texto]] |
| Costo por llamada | 0,00035 dólares | En una tabla que es imagen; sin leer | [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Cost and latency\|texto]] |
| Velocidad | El más rápido | — | [11:18](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=673s) |

## Límites

- La prueba es estrecha: cinco peticiones del clima a un agente de ejemplo — [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Evaluation with Jev|texto]].
- No se sabe por qué varía menos; el resultado es observacional — [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Precision|texto]]. Roche lo dice así: «we have no idea why Jev is more precise» ([13:36](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=811s)).
- Un evaluador barato y equivocado produce mala retroalimentación a escala; siguen haciendo falta revisión humana y alineación del juez — [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#A new type of agent evals|texto]].
- No midieron la alineabilidad. Que Jev no dé texto ni razones lo hace más difícil de alinear ([14:27](https://www.youtube.com/watch?v=9mNnoPdT0q0&t=862s)) — [[projects/factory-agents/wiki/sources/roche-jev-as-judge-talk|roche-jev-as-judge-talk]].
- Las cifras de 200 veces más rápido y 400 veces más barato son de TypeSafe AI, para tareas de clasificación — [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#What is Jev?|texto]].

## Relaciones

- es un ejemplo de evaluador para → [[measurement-strategies|measurement-strategies]] — según [[projects/factory-agents/wiki/sources/shea-roche-jev-agent-evaluator-blog|shea-roche-jev-agent-evaluator-blog]]

## Preguntas abiertas

- No hay ninguna fuente de TypeSafe AI en el proyecto: lo que se sabe del modelo viene de LangChain.
- ¿Se sostienen los resultados con otros agentes y con trazas de producción?
- ¿Se puede alinear un juez que no explica sus decisiones?
