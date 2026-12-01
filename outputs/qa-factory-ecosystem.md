---
type: output
format: document
created: 2026-11-30
---
# Fábrica de QA — ecosistema

> Dónde vive la fábrica, qué tecnologías usa y dónde se guarda cada cosa. Las entidades están en [[projects/factory-agents/outputs/qa-factory-entities.excalidraw|qa-factory-entities]] y el detalle de cada fase en [[projects/factory-agents/outputs/qa-factory-validation-design|qa-factory-validation-design]]. Es una propuesta de diseño: la estructura sale de la [[projects/factory-agents/wiki/definitions/mission|Misión]], y las tecnologías son decisión del proyecto, sin fuente en la wiki.

## 0. Dos modos

```mermaid
stateDiagram-v2
    direction LR
    Manual: Modo manual · hoy
    MR: Modo MR · después
    Manual --> MR: cuando haya confianza
    note right of Manual
        Lo lanza quien prueba, en su máquina
        Antes de abrir el MR
        Hallazgos en un reporte local
        No escribe en Azure DevOps
    end note
    note right of MR
        Lo dispara el MR en GitLab
        Bloquea el MR si falla
        Bugs en Azure DevOps
        El modo manual sigue disponible
    end note
```

**Hoy:** la fábrica solo **lee** de Azure DevOps. El desarrollador puede correr la fase 2 en su máquina después de programar, todas las veces que quiera, antes de abrir el MR.

## 1. Mapa · modo manual

```mermaid
flowchart LR
    subgraph NUBE["Nube · solo lectura para la fábrica"]
        WI["Azure DevOps<br/>historias y criterios"]
        QAF[("GitLab · repo qa-factory<br/>definición · contratos<br/>suite de regresión")]
        FIGP["Figma<br/>archivo principal"]
    end

    subgraph QA["Máquina de QA · fase 1"]
        FIG["Figma desktop<br/>copia del principal"]
        ORQ["Orquestador +<br/>validador de contrato"]
    end

    subgraph DEVM["Máquina del desarrollador · fase 2"]
        CODE[("repo app<br/>código + build local")]
        CMD["qa-factory probar ID"]
        AG["Validadores<br/>mecánico · funcional"]
        MAE["Maestro CLI"]
        EMU["Emuladores<br/>y físicos (USB)"]
        REP[("Reporte local<br/>hallazgos · capturas · video")]
    end

    FIGP -. "se copia" .-> FIG
    FIG -- "MCP de Figma" --> ORQ
    WI -- "MCP de Azure DevOps (lectura)" --> ORQ
    ORQ -- "contrato + pantallas" --> QAF
    QAF -- "contrato y suite" --> CMD
    CODE -- "binarios" --> CMD
    CMD --> AG --> MAE --> EMU
    AG --> REP
    REP -- "si pasa: se abre el MR<br/>con el resumen" --> MRX["MR en GitLab"]
```

En **modo MR** se agrega el runner de GitLab en la Mac local de QA. Hace lo mismo que el comando, pero lo dispara el MR, y los bugs van a Azure DevOps.

## 2. Fase 1 · antes del código

```mermaid
sequenceDiagram
    actor PO as PO / QA
    participant ADO as Azure DevOps
    participant FIG as Figma (copia local)
    participant ORQ as Orquestador
    participant QAF as repo qa-factory
    participant VC as Validador de contrato

    PO->>ORQ: qa-factory contrato ID
    ORQ->>ADO: lee la historia (MCP, solo lectura)
    ORQ->>FIG: lee las pantallas (MCP)
    ORQ->>PO: preguntas sobre lo que no está claro
    PO-->>ORQ: respuestas
    ORQ->>VC: contrato + pantallas
    VC-->>PO: reporte de revisión (local)
    PO->>QAF: aprueba y sube contracts/ID/
    PO->>ADO: marca la historia «lista para desarrollar» (a mano)
```

## 3. Fase 2 · después del código · modo manual

```mermaid
sequenceDiagram
    actor DEV as Desarrollador
    participant CMD as qa-factory (local)
    participant VM as Validador mecánico
    participant VF as Validador funcional
    participant DIS as Emuladores / físicos
    participant REP as Reporte local

    DEV->>CMD: qa-factory probar ID
    CMD->>CMD: build APK y app iOS · baja contrato y suite
    par capa mecánica
        CMD->>VM: código
        VM->>VM: lint · tsc · Jest · revisión
    and capa funcional
        CMD->>VF: solo binarios + contrato
        VF->>DIS: recorre la app con Maestro
        DIS-->>VF: capturas · video · resultado
        VF->>VF: compara con las pantallas del contrato
    end
    VM->>REP: resultados
    VF->>REP: resultados y hallazgos
    alt cumple todo
        REP-->>DEV: listo: abre el MR con el resumen
    else falla algo
        REP-->>DEV: hallazgos con evidencia
        DEV->>DEV: corrige y vuelve a correr
    end
```

**Modo MR, más adelante:** es la misma secuencia, pero la dispara el MR en el runner de la Mac de QA. Si falla, el MR se bloquea y el bug va a Azure DevOps.

## 4. Dónde se guarda cada cosa

| Qué | Modo manual (hoy) | Modo MR (después) |
| --- | --- | --- |
| Historias y criterios | Azure DevOps (la fábrica solo lee) | Azure DevOps |
| Revisión del contrato | Reporte local de quien corre la fase 1 | Comentario en la historia |
| Contratos aprobados | `qa-factory/contracts/<ID>/`: aserciones + pantallas | Igual |
| Suite de regresión | `qa-factory/flows/`; QA promueve los flujos que pasaron | Igual |
| Binarios de prueba | Build local del desarrollador | Artefactos del pipeline |
| Hallazgos y evidencia | `qa-factory/runs/<fecha>-<ID>/`, local y fuera de Git | Bugs en Azure DevOps y artefactos de GitLab |
| Resumen de la corrida | Se pega en la descripción del MR | Lo publica el pipeline en el MR |
| Diseño | Figma: el archivo principal y la copia local | Igual |
| Definición de la fábrica | GitLab, repo `qa-factory` | Igual |

## 5. Cómo se garantiza que el validador no conozca el código

En la máquina del desarrollador el código está ahí mismo, así que la separación la dan los permisos del agente.

```mermaid
flowchart LR
    B["build local<br/>del desarrollador"] -- "copia los binarios" --> W["carpeta de trabajo<br/>qa-factory/runs/…"]
    C[("contrato + pantallas + flujos")] --> W
    W --> V["validador funcional"]
    V -. "bloqueado por un hook" .- A[("repo app")]
```

- El validador funcional trabaja solo en su carpeta de la corrida.
- Un hook bloquea cualquier lectura fuera de ella.
- Usa otro modelo que el orquestador, siguiendo el patrón «otro modelo para validar» de [[projects/factory-agents/wiki/definitions/measurement-strategies|measurement-strategies]].

## 6. Qué necesita la máquina del desarrollador

| Herramienta | Para qué |
| --- | --- |
| Clon de `qa-factory` | Comandos, agentes, skills, contratos y suite |
| Claude Code o Claude Agent SDK | Correr los agentes |
| Maestro CLI | Recorrer la app |
| Android Studio (emulador, `adb`) | Probar en Android |
| Xcode (simulador, `simctl`) | Probar en iOS (todos los desarrolladores tienen Mac) |
| Dispositivos físicos por USB | Opcional: los escenarios críticos |

## 7. Decisiones abiertas

- **Cuándo pasar al modo MR:** hay que fijar la medida de confianza. Propuesta: tras unas 20 historias, que menos del 10 % de los hallazgos sean falsos y que QA confirme los bugs reales. El resumen pegado en cada MR da esos datos.
- **iPhone físico:** necesita una `.ipa` firmada y el dispositivo registrado, y falta verificar qué tan bien lo soporta Maestro.
- **Emulador o dispositivo:** la propuesta es correr todo en emuladores y solo los escenarios críticos en físicos.
- **La copia de Figma:** quién la sincroniza con el archivo principal y cada cuánto.
- **Servidor MCP de Maestro:** falta verificar si se usa o se llama directamente a la CLI.
