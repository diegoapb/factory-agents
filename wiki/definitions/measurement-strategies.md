---
type: concept
created: 2026-11-25
updated: 2026-11-25
---
# Estrategias de medición

*Measurement strategies.* Cómo una fábrica de agentes sabe si un resultado está bien y si ella misma está mejorando. El nombre y las cuatro fases son de este proyecto; cada patrón viene de una fuente.

> [!note] En una mirada
> 1. **Definir «terminado»** antes de construir.
> 2. **Validar** cada resultado con alguien que no lo produjo.
> 3. **Medir** la fábrica con sus propios datos.
> 4. **Mejorar**: cada falla se convierte en un cambio.
>
> Antes de todo: que una sola tarea salga bien casi siempre.

## Antes de empezar

| Patrón            | En una línea                                                                  | Fuente                                                            |
| ----------------- | ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| Primero una tarea | Si una tarea no sale bien casi siempre, no tiene sentido usar muchos agentes. | [Reyes 8:09](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=489s)  |
| Medir el entorno  | Se puntúa qué tan preparado está el repo, no solo al agente.                  | [Reyes 9:37](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=577s)  |
| Mirar quién falla | Si a los juniors no les funciona, falta validación automática, no habilidad.  | [Reyes 10:03](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=603s) |

## 1. Definir «terminado»

| Patrón | En una línea | Fuente |
| --- | --- | --- |
| Contrato de validación | Se escribe al planificar, antes del código, y define qué es correcto. | [Alvoeiro 6:34](https://www.youtube.com/watch?v=ow1we5PzK-o&t=394s) |
| Cobertura total | El contrato son aserciones; entre todas las funcionalidades deben cubrirlas todas. | [Alvoeiro 6:50](https://www.youtube.com/watch?v=ow1we5PzK-o&t=410s) |
| Especificación primero | Se fijan las restricciones, luego se genera, se verifica y se itera. | [Reyes 6:05](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=365s) · [Lloyd 18:12](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=1092s) |

## 2. Validar cada resultado

| Patrón | En una línea | Fuente |
| --- | --- | --- |
| Buen verificador | Objetivo, rápido, escalable, con poco ruido y con señal gradual, no solo sí o no. | [Reyes 2:45](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=165s) |
| Validadores exigentes | Linters y tests que obliguen al agente a escribir como un senior. | [Reyes 4:08](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=248s) |
| Quien construye no verifica | El validador no ha visto el código. | [Alvoeiro 7:59](https://www.youtube.com/watch?v=ow1we5PzK-o&t=479s) |
| Otro modelo para validar | Así no comparte los sesgos del que construyó. | [Alvoeiro 12:17](https://www.youtube.com/watch?v=ow1we5PzK-o&t=737s) |
| Dos capas | Una mecánica (tests, tipos, lint, revisión) y otra que usa la aplicación como una persona. | [Alvoeiro 7:03](https://www.youtube.com/watch?v=ow1we5PzK-o&t=423s) · [Lloyd 18:31](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=1111s) |
| Validar por hitos | Al cerrar cada hito se valida; lo que falla genera trabajo de corrección. | [Alvoeiro 8:47](https://www.youtube.com/watch?v=ow1we5PzK-o&t=527s) |
| Relevo escrito | Cada trabajador deja por escrito qué hizo, qué faltó y qué encontró. | [Alvoeiro 8:23](https://www.youtube.com/watch?v=ow1we5PzK-o&t=503s) |
| Bloquear, no confiar | El avance se detiene mientras haya problemas sin resolver. | [Alvoeiro 15:17](https://www.youtube.com/watch?v=ow1we5PzK-o&t=917s) |

## 3. Medir la fábrica

| Patrón | En una línea | Fuente |
| --- | --- | --- |
| Registrar todo | Se guardan trazas y artefactos de cada ejecución. | [Lloyd 9:00](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=540s) |
| Puntaje por ejecución | Un modelo juez busca un modo de falla concreto en cada ejecución. | [Lloyd 12:01](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=721s) |
| Benchmarks propios | Se repiten tareas reales pasadas con distintos modelos y se compara costo y calidad. | [Lloyd 14:46](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=886s) |
| No decidir con benchmarks públicos | Sirve más preparar la organización que comparar puntajes. | [Reyes 7:09](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=429s) · [Lloyd 6:01](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=361s) |
| Métricas operativas | Cuánto está automatizado, tiempo de ciclo, gasto y costo por PR. | [Lloyd 8:09](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=489s) · [Alvoeiro 10:29](https://www.youtube.com/watch?v=ow1we5PzK-o&t=629s) |

## 4. Mejorar

| Patrón | En una línea | Fuente |
| --- | --- | --- |
| Cada falla es una oportunidad | Agentes agrupan las fallas y proponen un cambio a la fábrica. | [Lloyd 13:06](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=786s) |
| La fábrica en código | Versionada, se puede comparar y los agentes pueden cambiarla. | [Lloyd 4:45](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=285s) |
| Los agentes cierran sus brechas | Se les pide encontrar dónde la validación es blanda y reforzarla. | [Reyes 11:14](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=674s) |

## Definiciones

Cada fuente mide en un nivel distinto:

- **Eno Reyes, Factory AI — el entorno.** «The limiter is not the capability of the coding agent. The limit is your organization's validation criteria.» [Reyes 14:20](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=860s) · [[projects/factory-agents/wiki/sources/reyes-agent-ready-codebases-talk|reyes-agent-ready-codebases-talk]]
- **Luke Alvoeiro, Factory — cada resultado.** «It's written during planning before any code and it defines correctness independently of implementation.» [Alvoeiro 6:34](https://www.youtube.com/watch?v=ow1we5PzK-o&t=394s) · [[projects/factory-agents/wiki/sources/alvoeiro-multi-agent-architecture-talk|alvoeiro-multi-agent-architecture-talk]]
- **Zach Lloyd, Warp — el sistema completo.** «Once you can truly measure in a closed-loop system, you can do all of these things in a way that's just never been possible before.» [Lloyd 19:11](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=1151s) · [[projects/factory-agents/wiki/sources/lloyd-self-improving-software-factory-talk|lloyd-self-improving-software-factory-talk]]

## En qué coinciden y en qué difieren

**Coinciden:** lo que limita es la verificación, no el modelo; «terminado» se define antes de construir; los benchmarks públicos no alcanzan.

> [!warning] ¿Sirven los tests escritos después?
> - **Reyes:** sí; «un test basura es mejor que ninguno», porque otros lo mejoran ([Reyes 11:28](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=688s)).
> - **Alvoeiro:** no; solo confirman decisiones y el sistema se desvía ([Alvoeiro 6:23](https://www.youtube.com/watch?v=ow1we5PzK-o&t=383s)).
>
> Ninguna fuente lo resuelve.

> [!warning] ¿Quién juzga?
> - **Lloyd** usa un modelo juez y aún no tiene calificación humana ([Lloyd 20:50](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=1250s)).
> - **Alvoeiro** exige un validador independiente ([Alvoeiro 12:17](https://www.youtube.com/watch?v=ow1we5PzK-o&t=737s)).

## Relaciones

- usa → [[projects/factory-agents/wiki/definitions/multi-agent-strategies|multi-agent-strategies]] (creador–verificador) — según [[projects/factory-agents/wiki/sources/alvoeiro-multi-agent-architecture-talk|alvoeiro-multi-agent-architecture-talk]]
- se aplica mejor a → [[projects/factory-agents/wiki/definitions/domain-specific-agent|domain-specific-agent]] — según [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]]

## Preguntas abiertas

- ¿Cuáles son los ocho pilares de *agent readiness* que menciona Reyes?
- ¿Cómo se escribe un test que falle cuando entra código de mala calidad?
- ¿Quién valida al modelo juez?
- ¿Cómo se escribe un contrato de validación para tareas que no son código?
