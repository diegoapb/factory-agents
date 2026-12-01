---
type: output
format: document
created: 2026-11-30
---
# Fábrica de QA — cómo se valida en cada fase

> Para cada fase: qué estándares se usan, cómo se levantan las validaciones, qué agentes trabajan, cuántos son y qué skills tienen. Completa a [[projects/factory-agents/outputs/qa-factory-ecosystem|qa-factory-ecosystem]] y [[projects/factory-agents/outputs/qa-factory-sequences.excalidraw|qa-factory-sequences]].

**Origen de lo que hay aquí.**
- De la wiki salen los tipos de agente ([[projects/factory-agents/wiki/definitions/domain-specific-agent|domain-specific-agent]], [[projects/factory-agents/wiki/definitions/agent-anatomy|agent-anatomy]]), las estrategias multiagente ([[projects/factory-agents/wiki/definitions/multi-agent-strategies|multi-agent-strategies]]) y los patrones de validación ([[projects/factory-agents/wiki/definitions/measurement-strategies|measurement-strategies]], [[projects/factory-agents/wiki/definitions/mission|mission]]).
- Los estándares (ISO, ISTQB, WCAG, OWASP) son externos: la wiki todavía no los tiene como fuentes.

## Dos modos

| | Modo manual (hoy) | Modo MR (cuando haya confianza) |
| --- | --- | --- |
| Quién lanza la fase 2 | El desarrollador o QA, en su máquina, antes de abrir el MR | El MR, en el runner de la Mac de QA |
| Si falla | Reporte local; el desarrollador corrige y vuelve a correr | El MR se bloquea y el bug va a Azure DevOps |
| Azure DevOps | Solo lectura | Lectura y escritura |

Los agentes, las skills y las puertas son los mismos en los dos modos. Solo cambian quién dispara la fábrica y dónde quedan los resultados.

## Reglas para todos los agentes

- **Cada agente hace un solo trabajo:** es un agente de dominio específico.
- **Quien crea no verifica:** el creador y el verificador son agentes distintos, con modelos distintos (patrón creador–verificador).
- **Los verificadores empiezan con contexto limpio:** no heredan la conversación del creador.
- **Bloquear, no confiar:** si una verificación falla, el trabajo no avanza.

---

# Fase 1 · antes del código

**Objetivo:** que cada historia tenga un contrato que diga qué es «terminado» y que se pueda verificar sin leer código.

## 1.1 Estándares

| Estándar | Para qué se usa aquí |
| --- | --- |
| **ISO/IEC/IEEE 29148** (requisitos) | Revisar que cada criterio sea necesario, no ambiguo, completo, singular, factible y **verificable**. |
| **INVEST** (historias de usuario) | Revisar que la historia sea pequeña y que se pueda probar. |
| **Gherkin / BDD** (`Dado · Cuando · Entonces`) | El formato de las aserciones del contrato. Lo leen personas y máquinas. |
| **ISO/IEC/IEEE 29119-4** (técnicas de diseño de pruebas) | Cómo sacar escenarios de un criterio: particiones, valores límite, estados y tablas de decisión. |
| **ISTQB: pruebas estáticas** | El contrato se revisa antes de que exista código (es una revisión, no una ejecución). |
| **WCAG 2.2** | Las aserciones de accesibilidad: contraste, tamaño de toque y etiquetas. |

## 1.2 Cómo se levantan las validaciones

```mermaid
flowchart LR
    H["Historia<br/>criterios de aceptación"] --> R{"¿El criterio<br/>es verificable?<br/>(29148)"}
    R -- no --> Q["Pregunta<br/>al PO"] --> H
    R -- sí --> T["Aplicar técnicas<br/>(29119-4)"]
    F["Pantallas<br/>de Figma"] --> T
    T --> E["Escenarios Gherkin<br/>camino feliz · errores<br/>límites · estados"]
    E --> A["+ accesibilidad<br/>(WCAG)"]
    A --> C[("Contrato")]
```

1. **Leer** la historia y sus criterios de aceptación.
2. **Revisar cada criterio** con 29148. Si es ambiguo («rápido», «fácil», «correcto»), se le pregunta al PO; nadie lo adivina.
3. **Cruzar con Figma:** cada pantalla, texto visible, estado (vacío, cargando, error) y mensaje de la historia.
4. **Sacar escenarios** con las técnicas: el camino feliz, cada error, los valores límite y cada cambio de pantalla.
5. **Agregar las aserciones de accesibilidad** de las pantallas nuevas.
6. **Enlazar** cada escenario a su criterio y a su pantalla de Figma.

**Así se ve un escenario del contrato:**

```gherkin
# Criterio 1: el usuario inicia sesión con correo y contraseña válidos
Escenario: C1-A inicio de sesión correcto
  Dado que estoy en la pantalla "Iniciar sesión"     # figma: Login/Default
  Cuando escribo "ana@correo.com" en "Correo"
  Y escribo una contraseña válida en "Contraseña"
  Y toco "Entrar"
  Entonces veo la pantalla "Inicio"                   # figma: Home/Default

Escenario: C1-B contraseña incorrecta
  ...
  Entonces veo el mensaje "Correo o contraseña incorrectos"   # figma: Login/Error
```

**Puerta de salida de la fase 1** (si algo falla, el contrato vuelve al orquestador):
- Cada criterio tiene al menos un escenario (cobertura total).
- Cada escenario es verificable desde la app, sin leer código.
- Cada pantalla citada existe en Figma.
- No quedan preguntas abiertas.
- QA aprueba y sube el contrato a `qa-factory`.

**Cómo se lanza:** `qa-factory contrato <ID>`, en la máquina que tiene la copia de Figma.

## 1.3 Agentes: cuántos y de qué tipo

**Dos agentes y un subagente por historia.** Trabajan en serie.

```mermaid
flowchart LR
    subgraph CREA["Crea"]
        ORQ["Orquestador<br/>de contrato"]
        LF["Subagente<br/>lector de Figma"]
    end
    subgraph VERIFICA["Verifica · contexto limpio · otro modelo"]
        VC["Validador<br/>de contrato"]
    end
    ORQ -- "delegación" --> LF
    LF -- "resumen de pantallas" --> ORQ
    ORQ -- "contrato" --> VC
    VC -- "observaciones" --> ORQ
```

| Agente | Tipo | Estrategia | Modelo |
| --- | --- | --- | --- |
| Orquestador de contrato | Creador; agente de dominio específico | Delegación (al lector de Figma) | El más capaz (Opus) |
| Lector de Figma | Subagente | Recibe una tarea y devuelve un resumen | Uno rápido (Haiku o Sonnet) |
| Validador de contrato | Verificador | Creador–verificador | Otro modelo que el del orquestador (Sonnet) |

**Por qué un subagente para Figma:** lo que devuelve Figma es largo. Si lo lee un subagente, al orquestador solo le llega lo que necesita y su contexto queda limpio.

## 1.4 Skills

| Agente | Skill | Qué sabe hacer |
| --- | --- | --- |
| Orquestador | `leer-historia-ado` | Traer la historia, sus criterios y sus adjuntos por el MCP de Azure DevOps. |
| | `detectar-ambiguedad` | La lista de 29148 y las palabras que no se pueden verificar («rápido», «intuitivo»). |
| | `disenar-escenarios` | Las técnicas de 29119-4, aplicadas con ejemplos. |
| | `escribir-contrato` | La plantilla del contrato en Gherkin, con IDs y enlaces a Figma. |
| Lector de Figma | `leer-figma` | Encontrar las pantallas de una historia por el MCP local: textos, estados y componentes. |
| | `exportar-pantallas` | Guardar cada pantalla como imagen en `contracts/ID/`. |
| Validador de contrato | `revisar-requisitos` | Las listas de 29148 e INVEST. |
| | `matriz-cobertura` | Armar la tabla criterio → escenarios y marcar los huecos. |
| | `checklist-accesibilidad` | Lo que pide WCAG 2.2 a una pantalla móvil. |
| | `reportar-revision` | Escribir el resultado de la revisión. En modo manual queda en un reporte local; en modo MR, también como comentario en la historia. |

---

# Fase 2 · después del código

**Objetivo:** probar que la funcionalidad se cumple, usando la app como lo haría una persona y sin mirar el código.

## 2.1 Estándares

| Estándar | Para qué se usa aquí |
| --- | --- |
| **ISO/IEC 25010** (modelo de calidad) | Qué se mide: idoneidad funcional, usabilidad, compatibilidad, rendimiento y seguridad. |
| **ISTQB: niveles y pirámide de pruebas** | Muchas pruebas unitarias (Jest), menos de extremo a extremo (Maestro). |
| **OWASP MASVS / MASTG** | La revisión de seguridad móvil: almacenamiento, red, secretos y permisos. |
| **WCAG 2.2** | Comprobar en la app lo que el contrato pidió de accesibilidad. |
| **ISO/IEC/IEEE 29119-3** (documentación de pruebas) | El formato del reporte de bug: pasos, resultado esperado y obtenido, evidencia y entorno. |
| **JUnit XML** | El formato de los resultados que lee GitLab. |

## 2.2 Cómo se levantan las validaciones

Las validaciones no se inventan en esta fase: salen del contrato y de la suite de regresión.

```mermaid
flowchart LR
    C[("Contrato<br/>escenarios")] --> M["Un flujo Maestro<br/>por escenario"]
    S[("Suite de<br/>regresión")] --> X
    M --> X["Correr en<br/>Android e iOS"]
    X --> V["Comparar capturas<br/>con Figma"]
    V --> G{"¿Todo pasa?"}
    G -- sí --> OK["Listo para abrir el MR<br/>flujos → suite"]
    G -- no --> B["Hallazgo con evidencia (29119-3)<br/>manual: reporte local<br/>MR: bug en Azure DevOps"]
```

1. **Capa mecánica:** lint, `tsc`, Jest con cobertura, revisión del cambio y revisión de seguridad (MASVS). Usa herramientas deterministas; el agente solo interpreta y revisa.
2. **Capa funcional:** cada escenario del contrato se convierte en un flujo de Maestro, que busca los elementos por su texto visible o su etiqueta de accesibilidad. Nunca por nombres internos del código.
3. **Regresión:** se corre también la suite acumulada, para ver que no se rompió nada de antes.
4. **Comparación visual:** las capturas se comparan con las pantallas de Figma del contrato.
5. **Dispositivos:** todo corre en emuladores; los escenarios marcados como críticos corren también en los dispositivos físicos.

**El escenario C1-A como flujo de Maestro:**

```yaml
appId: com.empresa.app
---
- launchApp
- tapOn: "Correo"
- inputText: "ana@correo.com"
- tapOn: "Contraseña"
- inputText: ${PASSWORD}
- tapOn: "Entrar"
- assertVisible: "Inicio"
- takeScreenshot: C1-A-inicio
```

**Cómo la lanza el desarrollador:** `qa-factory probar <ID>`, después de programar y antes de abrir el MR. El comando:
1. Construye la app.
2. Baja el contrato y la suite.
3. Corre los agentes.
4. Deja el reporte en `qa-factory/runs/<fecha>-<ID>/`.

Se puede correr todas las veces que haga falta. Cuando todo pasa, el resumen del reporte se pega en la descripción del MR.

**Puerta de salida de la fase 2** (si algo falla, en modo manual no se abre el MR; en modo MR, el MR se bloquea):
- Lint y `tsc` sin errores. Jest pasa.
- Ningún hallazgo de seguridad alto.
- El 100 % de los escenarios del contrato pasa en Android y en iOS.
- Los escenarios críticos pasan en los dispositivos físicos.
- La suite de regresión pasa.
- El juez visual no reporta diferencias que bloqueen.

## 2.3 Agentes: cuántos y de qué tipo

**Cinco agentes por MR.** La capa mecánica y la funcional corren a la vez.

```mermaid
flowchart TB
    RUN["qa-factory probar<br/>(o runner en modo MR)"] --> VM["Validador mecánico"]
    RUN --> CF["Coordinador funcional"]
    CF -- "difusión del contrato" --> EA["Ejecutor Android<br/>emulador + físico"]
    CF -- "difusión del contrato" --> EI["Ejecutor iOS<br/>simulador + físico"]
    EA -- "capturas" --> JV["Juez visual<br/>otro modelo"]
    EI -- "capturas" --> JV
    JV --> CF
    VM --> G{"Puerta"}
    CF --> G
```

| Agente | Tipo | Estrategia | Ve el código |
| --- | --- | --- | --- |
| Validador mecánico | Verificador; capa mecánica | Corre solo | Sí: es su trabajo |
| Coordinador funcional | Orquestador de la capa funcional | Difusión (el mismo contrato a los dos ejecutores) | No |
| Ejecutor Android | Trabajador | Recibe un encargo y devuelve resultados | No |
| Ejecutor iOS | Trabajador | Recibe un encargo y devuelve resultados | No |
| Juez visual | Verificador | Creador–verificador, con otro modelo que los ejecutores | No |

**Por qué un ejecutor por plataforma:** Android e iOS usan herramientas distintas (`adb` y `simctl`) y corren en paralelo. Cada ejecutor maneja el emulador y los físicos de su plataforma.

**Cómo se garantiza «no ve el código»:**
- En la máquina del desarrollador el código está ahí mismo. Por eso los agentes funcionales trabajan en la carpeta de la corrida, adonde se copian los binarios.
- Un hook del agente bloquea cualquier lectura fuera de esa carpeta (los hooks son una pieza de la anatomía del agente).
- En modo MR, además, el job no clona el repo de la app (`GIT_STRATEGY: none`).

## 2.4 Skills

| Agente | Skill | Qué sabe hacer |
| --- | --- | --- |
| Validador mecánico | `calidad-estatica` | Correr ESLint, `tsc` y Jest con cobertura, y leer los resultados. |
| | `revisar-cambio` | Una lista de revisión de código para React Native. |
| | `seguridad-movil` | Las comprobaciones de MASVS que aplican a un MR: secretos, almacenamiento y red. |
| Coordinador funcional | `leer-contrato` | Convertir el contrato en una lista de escenarios con su prioridad. |
| | `planificar-dispositivos` | Decidir qué corre en emulador y qué en físico. |
| | `reportar-hallazgo` | La plantilla 29119-3, con evidencia y dispositivo. En modo manual escribe el reporte local; en modo MR, también crea el bug en Azure DevOps. |
| | `resumir-corrida` | El resumen corto que se pega en el MR: qué se probó, dónde y el resultado. |
| | `proponer-flujos` | Marcar los flujos que pasaron para que QA los promueva a `qa-factory/flows/`. |
| Ejecutores | `escribir-flujo-maestro` | Pasar de Gherkin a YAML de Maestro, buscando por texto visible y etiquetas de accesibilidad. |
| | `manejar-dispositivos` | Instalar el binario y abrir o reiniciar emuladores y físicos (`adb`, `simctl`). |
| | `capturar-evidencia` | Capturas, video y JUnit de cada escenario. |
| Juez visual | `comparar-con-figma` | Comparar captura y pantalla: textos, orden, estados y colores. Decidir si una diferencia bloquea. |
| | `checklist-accesibilidad` | La misma skill de la fase 1, aplicada a la app real. |

---

## Resumen

| | Fase 1 | Fase 2 |
| --- | --- | --- |
| Pregunta | ¿Está claro qué es «terminado»? | ¿La app cumple el contrato? |
| Entrada | Historia + Figma | Binarios + contrato + suite |
| Salida | Contrato aprobado | Hoy: reporte local y MR abierto con su resumen. Después: MR aprobado o bug en Azure DevOps |
| Quién la lanza | QA, en la máquina con Figma | Hoy: el desarrollador, en su máquina. Después: el MR |
| Agentes | 2 + 1 subagente | 5 |
| Estándar clave | ISO 29148 + Gherkin | ISO 25010 + Maestro |
| Quién decide al final | QA | La puerta automática |
