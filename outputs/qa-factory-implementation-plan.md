---
type: output
format: document
created: 2026-11-30
---
# Fábrica de QA — plan de implementación

> Cómo construir la fábrica de QA en fases, con qué tecnología va cada agente y cómo se sabe que cada fase terminó. Parte de [[projects/factory-agents/outputs/qa-factory-validation-design|qa-factory-validation-design]], [[projects/factory-agents/outputs/qa-factory-ecosystem|qa-factory-ecosystem]] y [[projects/factory-agents/outputs/agent-frameworks-study|agent-frameworks-study]].

## 1. La propuesta y sus ajustes

| Propuesta | Ajuste | Por qué |
| --- | --- | --- |
| Claude Agent SDK para los agentes generales, con la suscripción Max | **Max para Claude Code**, el agente general que construye la fábrica. Los agentes de la fábrica que usan el SDK van con la **API key** | Con la suscripción, el SDK consume los límites del plan, y Anthropic no permite ofrecer ese login en productos para otros. La fábrica la van a correr varios desarrolladores. |
| ADK para los evaluadores | **Se mantiene**, en Python y con **DeepSeek** | El validador queda con otro proveedor que el creador, que usa Claude. En TypeScript, ADK solo llega a Claude por Google Cloud. |
| Jev para los jueces | **Se mantiene, primero en modo sombra** | La prueba de Jev que hay es estrecha, y las imágenes están en vista previa. Hay que compararlo contra decisiones humanas antes de que decida solo. |
| Standard Agents para los agentes específicos | **Se mantiene si pasa una prueba de viabilidad**; si no, van en ADK | Su único runtime listado corre en Cloudflare Workers, y estos agentes necesitan la Mac local, MCP y la CLI de Maestro. |

## 2. Qué tecnología va en cada agente

| Agente | Rol | Tecnología | Modelo | Clave |
| --- | --- | --- | --- | --- |
| Orquestador de contrato | Coordinador, fase 1 | Claude Agent SDK (TS) | Opus | API de Claude |
| Lector de Figma | Específico | Standard Agents (o ADK) | DeepSeek Flash | DeepSeek |
| Validador de contrato | Evaluador | ADK (Python) | DeepSeek | DeepSeek |
| Validador mecánico | Script + evaluador | Script + ADK | DeepSeek | DeepSeek |
| Coordinador funcional | Coordinador, fase 2 | Claude Agent SDK (TS) | Sonnet | API de Claude |
| Ejecutor Android / iOS | Específico | Standard Agents (o ADK) | DeepSeek Flash | DeepSeek |
| Juez visual | Juez | Jev (imágenes) | Jev 1.14 | TypeSafe |
| Juez de escenario | Juez | Jev (`Noul`: ¿pasa o no?) | Jev | TypeSafe |
| **Constructor de la fábrica** | Agente general | **Claude Code** | Opus | **Suscripción Max** |

**Claves que faltan:** una cuenta de TypeSafe para Jev. Los planes Max incluyen créditos mensuales de API cuando se vincula una organización de la Console; conviene revisar si cubren la API key de la fábrica.

## 3. Arquitectura: cómo se hablan cuatro tecnologías

La regla: **cada agente habla por un contrato de interfaz** (JSON con esquema) y **deja su relevo por escrito** en la carpeta de la corrida. Así ningún agente depende del framework de otro.

```mermaid
flowchart LR
    CLI["qa-factory (CLI en TS)"] --> ORQ & CF

    subgraph SDK["Claude Agent SDK · TS · API de Claude"]
        ORQ["Orquestador"]
        CF["Coordinador funcional"]
    end

    subgraph ADK["ADK · Python · DeepSeek"]
        VC["Validador de contrato"]
        VM["Validador mecánico"]
    end

    subgraph SA["Standard Agents (o ADK) · DeepSeek"]
        LF["Lector de Figma"]
        EJ["Ejecutores Android / iOS"]
    end

    subgraph JEV["Jev · TypeSafe"]
        JV["Juez visual"]
        JE["Juez de escenario"]
    end

    ORQ -- "MCP" --> VC
    ORQ -- "HTTP / CLI" --> LF
    CF -- "MCP" --> VM
    CF -- "HTTP / CLI" --> EJ
    CF -- "herramienta" --> JV & JE

    RUN[("runs/fecha-ID/<br/>relevos · evidencia · reporte")]
    ORQ & CF & VC & VM & LF & EJ & JV & JE --- RUN
```

- **ADK → Agent SDK:** ADK puede exponer un agente como servidor MCP (`to_mcp_server`), y el Agent SDK lo consume como cualquier MCP.
- **Standard Agents → Agent SDK:** por su API de hilos (HTTP y WebSocket) o envuelto en un comando de la CLI. Se define en la prueba de viabilidad.
- **Jev:** su SDK de JS, envuelto como una herramienta del coordinador.

### El repositorio `qa-factory`

```text
qa-factory/
├── cli/              comando qa-factory (TS)
├── agents/
│   ├── sdk/          orquestador y coordinador (Claude Agent SDK, TS)
│   ├── adk/          evaluadores (ADK, Python, uv)
│   ├── standard/     agentes específicos (paquetes npm de Standard Agents)
│   └── judges/       llamadas a Jev y sus preguntas tipadas
├── schemas/          contratos de interfaz entre agentes (JSON Schema)
├── evals/            casos de prueba por agente
├── contracts/        contratos aprobados por historia
├── flows/            suite de regresión de Maestro
└── runs/             corridas locales (fuera de Git)
```

### Claves y secretos

- En la Mac, las claves van en el llavero de macOS y la CLI las lee al arrancar. Nunca van en el repo.
- En modo MR, van como variables protegidas de GitLab.
- Cada agente recibe solo la clave que usa.

## 4. Fases

```mermaid
flowchart LR
    F0["0 · Base y<br/>pruebas de viabilidad"] --> F1["1 · Fase 1<br/>contrato"] --> F2["2 · Capa<br/>mecánica"] --> F3["3 · Capa<br/>funcional"] --> F4["4 · Piloto<br/>manual"] --> F5["5 · Modo MR"]
```

### Fase 0 · Base y pruebas de viabilidad

Cada prueba termina en un **sí o no**, con una alternativa ya decidida para el no.

| # | Prueba | Pasa si… | Si no pasa |
| --- | --- | --- | --- |
| P1 | **Standard Agents en local** | Corre en la Mac, usa DeepSeek, llama a un comando local (`maestro`) y a un MCP local (Figma) | Los agentes específicos van en ADK |
| P2 | **ADK + DeepSeek** | Un agente en Python con DeepSeek, corrido con `adk eval` y expuesto como MCP al Agent SDK | Los evaluadores van en el Agent SDK, con Sonnet |
| P3 | **Jev como juez** | En 30 casos etiquetados por QA (texto e imágenes) coincide con el humano igual o mejor que un juez LLM | Los jueces son una llamada directa a DeepSeek o a Claude |
| P4 | **Aislamiento en el Agent SDK** | Un hook impide leer fuera de la carpeta de la corrida, no carga `~/.claude` y funciona en modo `dontAsk` | No se avanza a la capa funcional hasta resolverlo |
| P5 | **Maestro con la app** | Un flujo pasa en emulador Android, simulador iOS, Android físico e iPhone físico | El iPhone físico queda fuera del alcance inicial |
| P6 | **Memoria** | Los agentes y dos emuladores caben en la Mac de un desarrollador | Se reduce el paralelismo o se usa la Mac de QA |

**Además en esta fase:**
- Crear el repo `qa-factory` con la estructura de arriba.
- Escribir los esquemas de interfaz de cada agente.
- Confirmar el uso permitido de la suscripción Max y de los créditos de API.

### Fase 1 · Etapa 1: el contrato

- **Construir:** el orquestador, el lector de Figma, el validador de contrato y el comando `qa-factory contrato <ID>`.
- **Evaluar:** de 10 a 15 historias reales ya terminadas, con el contrato que QA habría escrito a mano.
- **Sale cuando:** el validador encuentra los huecos que QA marca, y QA aprueba al menos 4 de cada 5 contratos sin reescribirlos.

### Fase 2 · Etapa 2: la capa mecánica

- **Construir:** el script de lint, `tsc` y Jest, y el validador mecánico (revisión de código y seguridad MASVS).
- **Evaluar:** MR pasados con errores conocidos.
- **Sale cuando:** detecta los errores conocidos y casi no da falsos positivos.

### Fase 3 · Etapa 2: la capa funcional

- **Construir:** el coordinador, los ejecutores, los jueces de Jev, el reporte local, el resumen para el MR y el comando `qa-factory probar <ID>`.
- **Jev en modo sombra:** decide junto a un juez de DeepSeek, y se registra cuándo no coinciden.
- **Evaluar:** las historias de la fase 1, con su app ya construida. Se agregan bugs a propósito para ver si los detecta.
- **Sale cuando:** detecta los bugs sembrados, los flujos son estables (la misma corrida da el mismo resultado) y Jev coincide con el humano en las diferencias.

### Fase 4 · Piloto en modo manual

- Dos o tres desarrolladores usan `qa-factory probar` antes de cada MR, durante unas 20 historias.
- Se mide:
  - cuántos hallazgos son reales;
  - cuántos bugs se escapan a QA;
  - cuánto tarda una corrida;
  - cuánto cuesta por historia.
- **Sale cuando:** menos del 10 % de los hallazgos son falsos y QA confirma los bugs reales. Con eso se decide pasar al modo MR.

### Fase 5 · Modo MR

- Instalar el runner de GitLab en la Mac de QA.
- Activar la escritura en Azure DevOps: bugs y comentarios.
- Bloquear el MR cuando la puerta falla.
- El modo manual sigue disponible para los desarrolladores.

## 5. Cómo se evalúa cada agente

Cada agente tiene en `evals/` su set de casos: la entrada, las herramientas esperadas y la salida esperada.

| Tecnología | Cómo se corre la evaluación |
| --- | --- |
| ADK | `adk eval` con sus criterios de trayectoria y de respuesta |
| Agent SDK y Standard Agents | Un runner propio que ejecuta los casos. Jev puntúa la salida con `Score` o `Noul`, y además se hacen comprobaciones deterministas |
| Jev | Se compara contra etiquetas humanas: el porcentaje de coincidencia |

**Regla:** ningún cambio de prompt, modelo o herramienta entra sin correr la evaluación de ese agente.

## 6. Riesgos

| Riesgo | Efecto | Qué se hace |
| --- | --- | --- |
| Cuatro tecnologías y dos lenguajes (TS y Python) | Más difícil de mantener | Contratos de interfaz y relevos en archivos. Si P1 falla, quedan tres. |
| Standard Agents es inmadura (versión 0.2.0) | Cambios que rompen | Fijar la versión. P1 decide si entra. |
| Las imágenes de Jev están en vista previa | Decisiones visuales poco fiables | Modo sombra y juez de respaldo |
| Las condiciones de la suscripción cambian | La fábrica deja de funcionar | La fábrica no depende de Max |
| DeepSeek cambia de modelos o de nombres | Agentes rotos | Fijar el ID del modelo y correr las evaluaciones al cambiarlo |
| Los datos de la app y de los diseños salen a terceros (DeepSeek, TypeSafe) | Riesgo de confidencialidad | Revisar con la empresa qué se puede enviar a cada proveedor antes de la fase 1 |

## 7. Decisiones que te tocan

1. Aceptar los ajustes de la sección 1, sobre todo que Max quede para Claude Code.
2. Crear la cuenta de TypeSafe para Jev.
3. Autorizar que se envíen historias, diseños y capturas a DeepSeek y a TypeSafe.
4. Elegir las 10 a 15 historias para evaluar la fase 1.

## Fuentes

Leídas el 2026-11-30. Son externas a la wiki, salvo Jev.

- Suscripción y Agent SDK: [uso del Agent SDK con un plan de Claude](https://support.claude.com/en/articles/15036540-use-the-claude-agent-sdk-with-your-claude-plan) · [Agent SDK, visión general](https://code.claude.com/docs/en/agent-sdk/overview)
- ADK: [Claude en ADK](https://adk.dev/agents/models/anthropic/) · [MCP y `to_mcp_server`](https://adk.dev/tools-custom/mcp-tools/) · [evaluación](https://adk.dev/evaluate/)
- Standard Agents: [runtimes](https://standardagentspec.org/runtimes) · [runtime](https://standardagentspec.org/0.2.0/infrastructure/runtime)
- DeepSeek, visión (fuente secundaria, por confirmar en la documentación oficial): [guía de deepseek-flash](https://codepick.dev/en/guides/deepseek-v4-flash-vision-guide/)
- Jev: [[projects/factory-agents/wiki/entities/jev|jev]] · Jev 1.14 con imágenes (fuente secundaria): [MarkTechPost](https://www.marktechpost.com/2026/10/14/typesafe-ai-jev-1-14-images-box-long-context/) · [límites de imágenes](https://madewithjev.com/jev-images)
