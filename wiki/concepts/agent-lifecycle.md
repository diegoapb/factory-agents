---
type: concept
created: 2026-11-29
updated: 2026-11-29
---
# Ciclo de vida del agente

*Agent lifecycle.* Las etapas por las que pasa cada agente de una flota, desde que se crea hasta que se retira, gestionadas por el plano de control.

## Definiciones

**Nishant Gupta.** Cada agente tiene un ciclo de vida propio, como en la orquestación de servicios: se aprovisiona, se prueba, se evalúa, se despliega y se retira cuando deja de aplicar o lo reemplaza una versión nueva ([6:23](https://www.youtube.com/watch?v=6qchRcjga38&t=383s)). Es una de las funciones del plano de control ([4:21](https://www.youtube.com/watch?v=6qchRcjga38&t=261s)). Fuente: [[projects/factory-agents/wiki/sources/gupta-agent-control-plane-talk|gupta-agent-control-plane-talk]].

```mermaid
flowchart LR
    A["Aprovisionar<br/>entra al inventario"] --> B["Probar"]
    B --> C["Evaluar"]
    C --> D["Desplegar<br/>canary: poco tráfico"]
    D -->|"KPIs comparados con producción"| E["En producción"]
    E -->|"cualquier cambio"| N["Nueva versión"]
    N --> A
    E -->|"ya no aplica"| F["Retirar"]
    E -.->|"kill switch"| K["Apagado en segundos"]
```

1. **Aprovisionar.** El agente entra a un inventario único de la flota, que dice qué datos posee y qué función cumple ([5:54](https://www.youtube.com/watch?v=6qchRcjga38&t=354s)).
2. **Probar y evaluar.** Cada versión nueva debe pasar un conjunto creciente de evaluaciones (*golden set*) ([21:22](https://www.youtube.com/watch?v=6qchRcjga38&t=1282s)).
3. **Desplegar.** La versión nueva atiende primero un porcentaje pequeño del tráfico; se comparan sus KPIs (costo, latencia, throughput) con los de producción antes de darle el 100% ([14:15](https://www.youtube.com/watch?v=6qchRcjga38&t=855s)).
4. **Versionar.** Un modelo nuevo, una capacidad nueva o un cambio de políticas crean una versión nueva del agente ([13:51](https://www.youtube.com/watch?v=6qchRcjga38&t=831s)).
5. **Retirar.** Cuando el agente ya no aplica o hay una versión nueva ([6:23](https://www.youtube.com/watch?v=6qchRcjga38&t=383s)).

Fuera del ciclo, los kill switches apagan un agente, una herramienta o un servidor MCP en segundos ([14:44](https://www.youtube.com/watch?v=6qchRcjga38&t=884s)).

Para qué sirve: la propiedad de cada agente queda clara y sobrevive a cambios de equipo y de framework ([6:42](https://www.youtube.com/watch?v=6qchRcjga38&t=402s)).

## En qué coinciden y en qué difieren

Por ahora hay una sola definición.

## Relaciones

- es parte del → [[projects/factory-agents/wiki/concepts/agent-control-plane|agent-control-plane]] — según [[projects/factory-agents/wiki/sources/gupta-agent-control-plane-talk|gupta-agent-control-plane-talk]]

## Preguntas abiertas

- Gupta no dice qué pasa si una versión falla la evaluación o el canary; se supone que no avanza, pero la fuente no lo afirma.
- ¿Qué otras fuentes definen el ciclo de vida? La charla de Kong (sin integrar) podría aportar otra.
