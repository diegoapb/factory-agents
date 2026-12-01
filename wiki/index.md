---
type: index
---
# Índice — factory-agents

El mapa de la wiki: qué hay y dónde va cada cosa nueva.

## Dónde va cada cosa

| Si una fuente trae… | Va en | Nombre del archivo |
| --- | --- | --- |
| La fuente misma: su resumen y sus ideas clave | `sources/` | el título de la fuente |
| Un término y lo que significa | `definitions/` | el término, p. ej. `domain-specific-agent.md` |
| Algo con nombre propio: un framework, un producto, una empresa, una persona, un proyecto | `entities/` | el nombre propio |
| Cómo se relacionan dos cosas | La página de la que parte la relación, en su sección «Relaciones» | — |

- Si el término o la entidad ya tiene página, lo nuevo se agrega ahí. No se crea otra.
- Si algo no encaja en ninguna carpeta, se anota en «Por ubicar» y se pregunta antes de crear una carpeta nueva.
- Las secciones Diseñar, Implementar y Operar se abren cuando el foco del proyecto llegue a ellas.

## Cómo es cada página

Las páginas de `definitions/` y `entities/` llevan `type: concept`; la carpeta dice cuál de las dos es.

**Definición** — una página por término.

- `## Definiciones`: la definición de cada fuente por separado, con su enlace. No se funden en una sola.
- `## En qué coinciden y en qué difieren`: la comparación entre ellas.
- `## Relaciones`
- `## Preguntas abiertas`

**Entidad** — una página por cosa con nombre propio.

- Primera línea: qué es y de qué clase (framework, producto, empresa, persona, proyecto).
- `## Qué se sabe`: cada afirmación con su fuente.
- `## Relaciones`

**Relaciones** — una por línea, escrita una sola vez, en la página de la que parte:

`- <verbo> → <enlace a la otra página> — según <enlace a la fuente>`

Verbos de ejemplo: *es un tipo de*, *es parte de*, *usa*, *crea*, *coordina*, *se opone a*.

## Fuentes

- [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]] — charla de Justin Schroeder: por qué estandarizar los agentes y qué propone la *Standard Agent Specification*. Extraída solo la definición.
- [[projects/factory-agents/wiki/sources/alvoeiro-multi-agent-architecture-talk|alvoeiro-multi-agent-architecture-talk]] — charla de Luke Alvoeiro: taxonomía multiagente y arquitectura de *Missions*. Extraídas la taxonomía y la validación.
- [[projects/factory-agents/wiki/sources/reyes-agent-ready-codebases-talk|reyes-agent-ready-codebases-talk]] — charla de Eno Reyes: *agent readiness*, o la verificación como límite de los agentes. Extraído lo de medición.
- [[projects/factory-agents/wiki/sources/lloyd-self-improving-software-factory-talk|lloyd-self-improving-software-factory-talk]] — charla de Zach Lloyd: fábrica de software que se mejora sola. Extraído lo de medición.
- [[projects/factory-agents/wiki/sources/warp-factory-as-code-blog|warp-factory-as-code-blog]] — blog de Warp: cada parte de la definición de su fábrica.
- [[projects/factory-agents/wiki/sources/warp-factory-definition-docs|warp-factory-definition-docs]] — referencia de Warp: archivos y campos de una definición. Leída en parte.
- [[projects/factory-agents/wiki/sources/warp-factory-examples-repo|warp-factory-examples-repo]] — repo de Warp con fábricas de ejemplo.
- [[projects/factory-agents/wiki/sources/roche-jev-as-judge-talk|roche-jev-as-judge-talk]] — charla de Seán Roche: Jev probado como juez de evaluaciones de agentes frente a tres jueces LLM. Leída completa.
- [[projects/factory-agents/wiki/sources/shea-roche-jev-agent-evaluator-blog|shea-roche-jev-agent-evaluator-blog]] — blog de LangChain, de Shea y Roche: qué es Jev y los resultados del experimento. Leído completo; las tablas en imagen, no.
- [[projects/factory-agents/wiki/sources/gupta-agent-control-plane-talk|gupta-agent-control-plane-talk]] — charla de Nishant Gupta: plano de control para flotas de agentes. Extraídos los dos planos, las siete funciones y el ciclo de vida.

## Definiciones

- [[domain-specific-agent|domain-specific-agent]] — agente acotado a un solo proceso; incluye la definición de Schroeder y sus cinco principios.
- [[projects/factory-agents/wiki/concepts/general-purpose-agent|general-purpose-agent]] — modelo grande con herramientas y skills para cualquier tarea; por qué Schroeder lo considera insuficiente.
- [[agent-anatomy|agent-anatomy]] — las ocho piezas de las que está hecho un agente, según el mapa de Schroeder.
- [[measurement-strategies|measurement-strategies]] — 22 patrones para definir «terminado», validar, medir y mejorar una fábrica, en cuatro fases.
- [[multi-agent-strategies|multi-agent-strategies]] — las cinco formas en que los agentes se comunican, según Alvoeiro.
- [[mission|mission]] — cómo Factory organiza un trabajo largo: etapas y tres roles (orquestador, trabajador, validador).
- [[software-factory|software-factory]] — qué es una fábrica, en palabras y en código, según Warp.
- [[agent-lifecycle|agent-lifecycle]] — las etapas de un agente, de aprovisionar a retirar, según Gupta.
- [[projects/factory-agents/wiki/concepts/agent-control-plane|agent-control-plane]] — la capa que gobierna una flota de agentes y sus siete funciones, según Gupta; incluye el dibujo de la arquitectura.
- [[projects/factory-agents/wiki/concepts/data-plane|data-plane]] — lo gobernado: agentes, herramientas, modelos y datos, según Gupta.

## Entidades

- [[projects/factory-agents/wiki/entities/jev|jev]] — producto de TypeSafe AI: un modelo «System One» que decide en vez de escribir texto; qué es, por qué importa y sus límites.
- [[projects/factory-agents/wiki/entities/daniel-shea|daniel-shea]] — persona: ideó e hizo el experimento de Jev como juez.
- [[projects/factory-agents/wiki/entities/sean-roche|sean-roche]] — persona: presentó la charla y escribió el blog del experimento.

## Por ubicar
