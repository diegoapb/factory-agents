---
type: source
raw: "raw/Can Jev Be a Better Agent Evaluator?.md"
url: https://www.langchain.com/blog/jev-agent-evals-langsmith
author: Daniel Shea y Seán Roche
published: 2026-09-20
created: 2026-11-29
updated: 2026-11-29
---
# Can Jev Be a Better Agent Evaluator?

Blog de LangChain, firmado por D. Shea y S. Roche. [[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?|Texto original]].

## Resumen

El blog pregunta si Jev, un modelo «System One» de TypeSafe AI, puede ser un tercer tipo de evaluador de agentes, además del de código y del LLM como juez. En una prueba con cinco trazas fijas y 100 repeticiones, Jev coincidió con el revisor humano en todas las decisiones, tuvo la menor varianza y costó 0,00035 dólares por llamada. Los autores dicen que los resultados son tempranos y de una prueba estrecha.

## Ideas clave

- Jev no es un LLM tradicional: no genera texto. Evalúa un estado y devuelve respuestas tipadas con probabilidades ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#What is Jev?|What is Jev?]]).
- Según TypeSafe AI, es hasta 200 veces más rápido y 400 veces más barato que LLM comparables en tareas de clasificación ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#What is Jev?|What is Jev?]]).
- Evaluar un agente es una tarea de decisión: dado su estado y su conducta, asignar una puntuación. Jev está diseñado para ese patrón ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Why might Jev be a good agent evaluator?|Why might Jev be a good agent evaluator?]]).
- Responde tres tipos de pregunta: `Choice`, `Score` y `Noul`; varias preguntas se evalúan en paralelo sobre el mismo estado ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Why might Jev be a good agent evaluator?|Why might Jev be a good agent evaluator?]]).
- Separan exactitud (coincidir con el revisor humano) de varianza (dar el mismo juicio ante la misma conducta): un juez puede ser consistente y estar equivocado ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Evaluation with Jev|Evaluation with Jev]]).
- Exactitud en aprobado o reprobado: Jev 100 % de 500 decisiones, Terra 99,8 %, Luna 96,4 %, Claude 80,0 % ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Accuracy|Accuracy]]).
- Varianza media por caso de Jev: 0,0000149. Luna 433 veces más, Terra 913 y Claude 92 ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Precision|Precision]]).
- El experimento no explica por qué Jev varía menos; el resultado es observacional ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Precision|Precision]]).
- Un juez barato permite evaluar más trazas de producción y repetir juicios ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Cost and latency|Cost and latency]]).
- Definen «valor de señal» como coincidencia con el revisor por repetibilidad ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#Online evals unlocked at scale|Online evals unlocked at scale]]).
- Avisos: falta ver si se sostiene con otros agentes; un evaluador barato y equivocado produce mala retroalimentación a escala ([[projects/factory-agents/raw/Can Jev Be a Better Agent Evaluator?#A new type of agent evals|A new type of agent evals]]).

## Conceptos que toca

- [[projects/factory-agents/wiki/entities/jev|jev]]
- [[projects/factory-agents/wiki/entities/daniel-shea|daniel-shea]]
- [[projects/factory-agents/wiki/entities/sean-roche|sean-roche]]

Extraído hasta ahora: qué es Jev, por qué importa, los resultados y los avisos. Leído completo. Las tablas son imágenes y no se leyeron: faltan el costo y la latencia de cada juez LLM, los cinco casos de prueba y la tabla de valor de señal. Faltan también las definiciones de «evaluación de agentes» y «LLM como juez».
