---
type: source
raw: "raw/Making Codebases Agent Ready – Eno Reyes, Factory AI.md"
url: https://www.youtube.com/watch?v=ShuJ_CN6zr4
author: Eno Reyes
published: 2025-12-22
created: 2026-11-25
updated: 2026-11-25
---
# Making Codebases Agent Ready

Charla de Eno Reyes (CTO de Factory AI) en el canal AI Engineer. [[projects/factory-agents/raw/Making Codebases Agent Ready – Eno Reyes, Factory AI|Transcripción original]].

## Resumen

Lo que frena a los agentes de código no es el modelo, sino qué tan bien se puede verificar su trabajo en el repo: *agent readiness*. Reyes propone pasar de construir software por especificación a construirlo por verificación, e invertir en ciclos de retroalimentación automáticos que mejoren el entorno y, con él, a los agentes.

## Ideas clave

- La frontera de lo que la IA puede resolver depende de si se puede especificar un objetivo y verificar las soluciones ([1:40](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=100s)).
- Hay tareas mucho más fáciles de verificar que de resolver. Las mejores para verificar tienen verdad objetiva, son rápidas, escalan, tienen poco ruido y dan una señal continua ([2:45](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=165s)).
- Para un equipo humano basta una cobertura de tests de 50 % o 60 %; para los agentes, no ([4:51](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=291s)).
- Si una sola tarea no funciona casi el 100 % de las veces con validación automática, no tiene sentido escalar a agentes en paralelo ([8:09](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=489s)).
- El límite para un flujo autónomo, del ticket al despliegue, son los criterios de validación de la organización, no el agente ([14:20](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=860s)).
- Menciona ocho pilares de validación para medir la preparación de un repo, pero no los enumera ([9:37](https://www.youtube.com/watch?v=ShuJ_CN6zr4&t=577s)).

## Conceptos que toca

- [[projects/factory-agents/wiki/definitions/measurement-strategies|measurement-strategies]]

Extraído hasta ahora: lo que la charla dice sobre medir, validar y mejorar. Faltan las entidades (Factory AI, Droid) y sus relaciones.
