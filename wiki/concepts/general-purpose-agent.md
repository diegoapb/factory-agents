---
type: concept
created: 2026-11-30
updated: 2026-11-30
---
# Agente de dominio general

*General-purpose agent.* Un agente con un modelo muy capaz al que se le suman herramientas, skills y archivos de documentación para que haga cualquier tarea. Es lo contrario de un [[projects/factory-agents/wiki/concepts/domain-specific-agent|agente de dominio específico]] ([0:23](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=23s), [7:20](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=440s)).

> [!note] Por qué no basta, según Schroeder
> 1. **Integración:** una empresa son sus procesos, y entregárselos a un agente general es demasiado riesgo, aunque funcione ([2:50](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=170s), [3:29](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=209s)).
> 2. **Confianza:** si un agente puede hacer cualquier cosa, puede que haga cualquier cosa. Tener las herramientas basta para que las use fuera de la tarea ([4:19](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=259s), [5:03](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=303s)).
> 3. **Eficacia:** un modelo grande se evalúa en tantas cosas que no se optimiza para tu proceso; es más caro y más grande que un agente pequeño hecho para una sola tarea ([6:31](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=391s), [7:20](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=440s)).
>
> Schroeder — [[projects/factory-agents/raw/Every Company Is Building Agents That Can't Work Together - Justin Schroeder, Standard Agents#Three factors for agents|transcripción]]

## Definiciones

**Justin Schroeder, Standard Agents** — [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]] · [[projects/factory-agents/raw/Every Company Is Building Agents That Can't Work Together - Justin Schroeder, Standard Agents#The state of agent building|transcripción]] · [video, 0:23](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=23s)

No le da un nombre ni una definición formal: lo describe como la sabiduría del momento. Se expone la empresa con un servidor MCP, se escriben archivos Markdown (skills, AGENTS.md) y se le entrega todo a un modelo suficientemente inteligente, «a Claude or a Grokbot» ([0:23](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=23s)).

- **Modelo grande, más herramientas y skills.** Así se trabaja hoy: un modelo como Opus al que se le suman herramientas y skills ([7:20](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=440s)).
- **Funciona.** Schroeder no dice que falle: el ecosistema lo hace funcionar «tremendously well» ([7:20](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=440s)). Un modelo como Claude puede revisar Gmail con una skill o sin ella ([7:51](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=471s)).
- **Pero es grande y caro**, comparado con un modelo pequeño que hace una sola operación ([7:20](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=440s), [8:07](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=487s)).
- **Ejemplo: «Grokbot».** Un agente que, en medio de un reclamo de garantía, crea una cuenta nueva, contesta correos o lee resultados electorales, solo porque tiene las herramientas para hacerlo ([4:31](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=271s)).
- **Puede ser el orquestador.** Los agentes de dominio específico se le pueden exponer como servidor MCP, o agruparse bajo un agente mayor ([8:40](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=520s)).

**Nombre del término.** Schroeder dice «Grokbot», «Claude» o «sufficiently smart model»; «agente de dominio general» es el nombre que usa este proyecto, por oposición a «dominio específico».

## En qué coinciden y en qué difieren

Solo hay una fuente por ahora, y lo describe desde la postura contraria: su charla defiende los agentes de dominio específico.

## Relaciones

- se opone a → [[projects/factory-agents/wiki/concepts/domain-specific-agent|domain-specific-agent]] — según [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]]
- puede orquestar a → [[projects/factory-agents/wiki/concepts/domain-specific-agent|domain-specific-agent]], expuestos como servidores MCP — según [[projects/factory-agents/wiki/sources/schroeder-standard-agents-talk|schroeder-standard-agents-talk]]

## Preguntas abiertas

- Ninguna fuente lo defiende todavía. ¿Hay alguna en `raw/` que argumente a favor del agente general (por ejemplo, *Don't Build Multi-Agents*)?
