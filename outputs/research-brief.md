---
type: output
format: document
created: 2026-11-25
---
# Fábrica de agentes — resumen de la investigación

> Documento para dar contexto a un agente. Compacta lo que hay en la wiki del proyecto `factory-agents` al 2026-11-25. Todo sale de las fuentes listadas al final; lo que es decisión del proyecto está marcado como tal.

## 1. El proyecto

- **Pregunta:** ¿cómo diseñar e implementar mi propia fábrica de agentes?
- **Foco actual:** el «qué es». Definiciones, entidades y relaciones. Diseñar, implementar y operar vienen después.
- **Estado:** exploración. Seis conceptos definidos, ninguna entidad extraída todavía.

## 2. Mapa de conceptos

| De | Relación | A |
| --- | --- | --- |
| Fábrica | se define en | código |
| Fábrica | está hecha de | agentes de dominio específico |
| Fábrica | se mide con | estrategias de medición |
| Anatomía del agente | compone | el agente de dominio específico |
| Misión | combina 4 de las 5 | estrategias multiagente |
| Medición | usa | la estrategia creador–verificador |
| Medición | se aplica mejor a | agentes acotados |
| Fábrica | organiza el trabajo con | misiones *(relación propuesta por el proyecto, no por una fuente)* |

## 3. Fábrica

**Qué es.** Un ciclo en el que personas y agentes hacen trabajo juntos: las personas meten el trabajo, los agentes lo llevan por etapas (triaje, especificación, implementación, verificación) y el sistema se mide para mejorar. *(Lloyd)*

**Cómo funciona.**

1. Entra trabajo: una issue, un mensaje, una alerta o un horario.
2. Un agente central, el *foreman*, lo recibe y lo reparte a agentes especializados.
3. Cada agente corre aislado, con su propio modelo, herramientas y permisos.
4. Todo se registra y se puntúa.
5. La fábrica propone cambios a su propia definición.

**Principios.** Es infraestructura, no un producto ni un compañero de equipo. Debe ser abierta (cualquier modelo y cualquier harness), adaptable (funciona con lo que ya tienes) y estar definida en código. *(Lloyd)*

**Definida en código.** Un árbol versionado de archivos YAML y Markdown con raíz en `factory.yaml`. Al versionarla se pueden comparar versiones de la fábrica y los agentes pueden cambiarla mediante pull requests. *(Warp)*

| Pieza | Qué define |
| --- | --- |
| `factory.yaml` | La fábrica: nombre, repositorios, secretos, herramientas, integraciones y valores por defecto. |
| `agents/` | Cada agente: arriba su configuración, abajo sus instrucciones. |
| `automations/` | Qué evento u horario pone a trabajar a un agente. |
| `runners/` | Dónde corre cada agente. |
| `skills/` | Skills compartidas. |
| `webhooks/` | Fuentes de eventos externas. |
| `scorers/` | Agentes que puntúan de 0 a 1 cada conversación terminada. |
| `benchmarks/` | Tareas propias y repetibles para comparar modelos y configuraciones. |

```yaml
schemaVersion: v1alpha1
name: payments-factory
repositories:
  - owner: acme
    name: payments-service
agentDefaults:
  model: auto
```

**Dos oficios.** Ingeniería de producto (mete trabajo a la fábrica) e ingeniería de fábrica (la mejora). *(Lloyd)*

## 4. Agente de dominio específico

**Qué es.** Un agente acotado a un solo proceso, con sus propias herramientas y su propio modelo. Un agente general, al que se le suman herramientas y skills, queda fuera del término. *(Schroeder)*

> «Agents are deterministic software that harness the non-deterministic results produced by models in pursuit of a desired objective.»

*Decisión del proyecto:* Schroeder da esa frase como definición de «agents» en general; aquí se aplica solo a los de dominio específico.

**Cinco principios.**

1. Independiente del proveedor.
2. Específico de un dominio.
3. Acoplado a un modelo concreto.
4. Componible.
5. Portable.

**Por qué agentes específicos y no uno general.** *(Schroeder)*

- **Integración:** un negocio son sus procesos y quiere control sobre ellos.
- **Confianza:** «si un agente puede hacer cualquier cosa, podría hacer cualquier cosa».
- **Eficacia:** un agente pequeño con un modelo barato se evalúa y se afina mejor.

**Cómo conviven con el general.** El específico se expone como herramienta del general, o varios trabajan bajo un agente mayor.

**Standard agent.** El agente de dominio específico escrito según la *Standard Agent Specification*, una especificación abierta del runtime.

## 5. Anatomía de un agente

Las ocho piezas del paquete de un agente; el paquete corre dentro de un runtime. *(Schroeder; el nombre «anatomía» es del proyecto, él lo llama «mapa»)*

| Pieza | Qué es |
| --- | --- |
| Modelo | El modelo exacto, con modelos de respaldo. |
| Prompt de sistema | Dueño de un lado de la conversación; puede incluir otros prompts. |
| Herramientas | Tres clases: una función, un prompt o un agente entero. |
| Subagentes | Agentes completos. |
| Reglas del agente | En el mapa, sin explicar en la charla. |
| Hooks | Código determinista en momentos fijos del ciclo de vida. |
| Efectos | Código que se programa para más tarde. |
| Hilo | Entorno propio: mensajes, archivos, código, KV, decisiones y endpoints. |

Todo se escribe como código, para empaquetarlo y para que otros agentes puedan escribirlo.

## 6. Estrategias multiagente

Las cinco formas básicas en que los agentes se comunican. *(Alvoeiro)*

| Estrategia | En una línea |
| --- | --- |
| Delegación | Un agente crea otro, le encarga algo y recibe la respuesta. |
| Creador–verificador | Uno construye y otro, con contexto limpio, revisa. |
| Comunicación directa | Se hablan sin coordinador; el estado se fragmenta. |
| Negociación | Se comunican por un recurso compartido. |
| Difusión | Uno envía información a muchos. |

## 7. Misión

La forma en que Factory organiza un trabajo largo entre varios agentes: describes un objetivo, apruebas un plan y el sistema ejecuta durante horas o días. Combina delegación, creador–verificador, difusión y negociación. *(Alvoeiro)*

**Etapas** *(ordenamiento del proyecto)*: describir el objetivo → acotar → aprobar el plan → ejecutar → validar.

| Rol | Responsabilidad |
| --- | --- |
| Orquestador | Planifica: pregunta, produce el plan y define «terminado» antes del código. |
| Trabajador | Implementa una funcionalidad con contexto limpio y deja un relevo escrito. |
| Validador | Verifica de punta a punta, sin haber visto el código. |

**Decisiones de diseño.**

- Ejecución en serie: en paralelo los agentes se pisan y la coordinación se come la ganancia.
- Un modelo distinto por rol.
- Su misión más larga duró 16 días.

## 8. Estrategias de medición

Cómo la fábrica sabe si un resultado está bien y si ella misma mejora. *(Reyes, Alvoeiro, Lloyd; las cuatro fases son del proyecto)*

| Fase | Patrones |
| --- | --- |
| Antes de empezar | Que una sola tarea salga bien casi siempre. Medir el entorno, no solo al agente. |
| 1. Definir «terminado» | Contrato de validación antes del código. Cobertura total. Especificación primero. |
| 2. Validar cada resultado | Quien construye no verifica. Otro modelo para validar. Dos capas: mecánica y de uso. Validar por hitos. Relevo escrito. Bloquear, no confiar. |
| 3. Medir la fábrica | Registrar todo. Puntaje por ejecución con un modelo juez. Benchmarks propios. Métricas operativas. |
| 4. Mejorar | Agrupar las fallas y proponer cambios. La fábrica en código. Los agentes refuerzan su propia validación. |

**Idea central.** Lo que limita no es el modelo, sino cuánto se puede verificar automáticamente. Cada fuente mide en un nivel: Reyes el entorno, Alvoeiro cada resultado, Lloyd el sistema.

## 9. Contradicciones y preguntas abiertas

**Sin resolver entre fuentes.**

- **¿Sirven los tests escritos después de implementar?** Reyes: sí, «un test basura es mejor que ninguno». Alvoeiro: no, solo confirman decisiones.
- **¿Quién juzga?** Lloyd usa un modelo juez sin calificación humana. Alvoeiro exige un validador independiente.

**Preguntas abiertas.**

- ¿Cómo define una fábrica alguien que no sea Warp? Hoy hay una sola voz.
- Las fuentes hablan de fábricas de software. ¿Qué cambia en una fábrica de agentes para otro tipo de trabajo?
- ¿Qué son las «reglas del agente» en la anatomía?
- ¿Cuáles son los ocho pilares de *agent readiness* de Reyes?
- ¿Cómo se escribe un contrato de validación para tareas que no son código?
- ¿Quién valida al modelo juez?
- ¿Qué es exactamente un agente general? Falta una fuente que lo defina.

## 10. Fuentes y cobertura

| Fuente | Autor | Cuánto se integró |
| --- | --- | --- |
| Every Company Is Building Agents That Can't Work Together | Justin Schroeder, Standard Agents | Definición de agente y anatomía. |
| The Multi-Agent Architecture That Actually Ships | Luke Alvoeiro, Factory | Taxonomía, misión y validación. Faltan los datos de producción. |
| How to Build a Software Factory That Improves Itself | Zach Lloyd, Warp | Definición de fábrica y medición. |
| Making Codebases Agent Ready | Eno Reyes, Factory AI | Solo lo de medición. |
| Terraform for agents | Ben Holmes, Warp | Completo, para la definición de fábrica. |
| Factory definition as code | Documentación de Warp | Solo el inicio y la estructura. |
| warp-factory-examples | Warp | Solo la portada del repo. |

**Capturadas y sin leer:** *Building effective AI agents*, *Don't Build Multi-Agents*, la *Standard Agent Specification* y su archivo OpenAPI. Las dos primeras tratan la distinción entre agente general y multiagente, que es justo lo que falta.
