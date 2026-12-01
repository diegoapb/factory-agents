En la industria móvil no existe un único estándar llamado "mapa de UI", sino la combinación de **cinco contratos complementarios** que se acuerdan antes de escribir código (_Shift-Left_) para que QA —o un agente validador— pueda escribir flujos de Maestro sin leer el repositorio de la app.

## 1. Los 5 contratos de la industria aplicables a Maestro

- **Contrato de Selectores e Identificadores (_Automation-First / Testability Contract_):** trata los `testID` (React Native/iOS) y `resource-id` / `accessibilityLabel` (Android/iOS) como si fueran una **API pública** que desarrollo no puede romper arbitrariamente. La propia documentación de Maestro establece que, aunque los selectores por texto son rápidos, resultan frágiles ante cambios de _copy_ o internacionalización, por lo que la buena práctica en producción es anclar los flujos a `id` (`testID`) y etiquetas de accesibilidad estables. La industria estandariza esto con una convención de nombres predecible documentada antes del sprint —por ejemplo `[feature]-[action]-button`, `[form]-[field]-input` o `[list]-item-[id]`— más marcadores explícitos para estados de carga y error.
    
- **Contrato de Accesibilidad desde Diseño (_Accessibility Handoff Annotations_):** en lugar de esperar a que el desarrollador invente etiquetas en código, el equipo de diseño incrusta las anotaciones de accesibilidad directamente en los frames de diseño (Figma o Penpot): etiquetas semánticas (`accessibilityLabel`), roles interactivos, orden de lectura y estados del componente. Como Maestro interactúa con la app a través de la capa de accesibilidad del sistema operativo, estas anotaciones de diseño se convierten directamente en los selectores que el validador consume.
    
- **Contrato de UI y Estados del Sistema (_UI-as-a-Contract_):** formaliza no solo los controles y selectores de una pantalla, sino todas sus reglas de navegación, validación y **estados obligatorios** (carga, lista vacía, error de validación 422, error de permisos 403, fallo de red y éxito), acompañados de una capa de datos _mockeados_ o _fixtures_. Esto permite que QA escriba y ejecute los flujos E2E desde el día uno contra el contrato y luego corra exactamente la misma suite contra el backend real sin reescribirla.
    
- **Contrato de Comportamiento (_BDD / Gherkin_):** define los escenarios en lenguaje estructurado (`Given / When / Then`) durante el refinamiento (_Three Amigos_) antes de programar, capturando precondiciones de dispositivo/usuario, acciones y resultados esperados. La advertencia recurrente en la industria móvil es que Gherkin por sí solo no elimina la fragilidad si no está respaldado por un contrato de identificadores estables; sin eso, los escenarios lucen limpios pero los pasos se rompen en cada cambio de layout.
    
- **Contrato de Interacciones (_Screenplay Pattern_):** en lugar de acoplar las pruebas a la estructura interna de una pantalla (como ocurre cuando el _Page Object Model_ crece demasiado), modela las pruebas en torno a **Actores, Tareas y Preguntas** (_Actors, Tasks, Questions_). En Maestro, esto se traduce en subflujos componibles (`runFlow`) orientados a tareas de negocio (ej. `autenticar_usuario`, `agregar_al_carrito`) desacoplados de cómo esté implementado el código fuente.
    

## 2. Resumen comparativo para tu fábrica

|**Tipo de contrato**|**Qué define antes del código**|**Quién lo produce**|**Cómo lo usa Maestro / Validador**|
|---|---|---|---|
|**Convención de `testID` / Testability**|Nombres exactos de IDs por pantalla, botones, inputs, spinners y errores|Orquestador + validación de Dev/QA|Selectores `id:` deterministas que no se rompen por texto o idioma|
|**Anotaciones de Accesibilidad**|Labels de lector de pantalla, roles y orden de foco en los diseños|Diseño (Figma/Penpot vía MCP)|Selectores de accesibilidad y verificación de inclusión|
|**UI-as-a-Contract (Estados + Mocks)**|Estados (loading, empty, error, success) y fixtures de datos|Producto + Dev + QA|Aserciones de flujos felices y de error sin depender de staging inestable|
|**BDD / Gherkin**|Reglas de negocio y criterios en `Given-When-Then`|PO / Vikunja + Orquestador|Base para generar los casos de prueba y aserciones funcionales|
|**Screenplay (Subflujos)**|Tareas reutilizables del usuario independientes de la implementación|QA / Validador funcional|Librería de subflujos YAML (`flows/`) reutilizables entre historias|

## 3. Cómo aterrizarlo en tu Fase 1 (sin pedirle contratos a mano a Dev)

Para responder a tu duda anterior sobre **si el contrato lo hace un agente antes del código o se le pide a desarrollo**: en una fábrica reactiva a eventos, el modelo más estable es **generación asistida en Fase 1 + cumplimiento obligatorio por Dev**:

1. **El Orquestador (agente de Fase 1)** reacciona al evento de la historia en Vikunja, lee las pantallas vía MCP (Figma/Penpot) y **propone automáticamente** el paquete de contrato (`contracts/<ID>/`):
    
    - `scenarios.feature` (criterios de comportamiento en Gherkin).
        
    - `ui-map.yaml` (mapa de pantallas, elementos interactivos, `testID` generados según tu convención global de nombres, `accessibilityLabel` traídos del diseño y estados esperados).
        
    - `fixtures.json` (datos de prueba y respuestas esperadas para estados de éxito, vacío y error).
        
2. **Aprobación rápida (gate de refinamiento):** PO/QA y un representante técnico validan ese contrato antes de pasar la historia a desarrollo.
    
3. **Desarrollo implementa contra el contrato:** el desarrollador recibe el `ui-map.yaml` como parte de la definición de la historia (igual que recibe un OpenAPI/Swagger para consumir un API). No tiene que inventar `testID`s; tiene que **implementar exactamente los declarados en el contrato**.
    
4. **El Validador Funcional (Fase 2)** genera o ejecuta los flujos YAML de Maestro apoyándose solo en `ui-map.yaml`, `scenarios.feature` y los binarios compilados, manteniendo cero acceso al código fuente. Si desarrollo olvidó poner un `testID` del contrato, la prueba falla por incumplimiento de contrato —no porque QA haya adivinado mal el selector.
    

## Fuentes consultadas

- **Maestro Official Documentation — Selectors & React Native Best Practices:** [How to use Selectors](https://maestro.mobile.dev/api-reference/selectors) y [React Native Support](https://maestro.mobile.dev/platform-support/react-native).
    
- **Digital.ai — Automation-First App Design Framework & Best Practices (2026):** [digital.ai/catalyst-blog/automation-first-app-design-framework-best-practices](https://digital.ai/catalyst-blog/automation-first-app-design-framework-best-practices/).
    
- **Treating the UI as a Contract: Eliminating the Wait in Modern Development (2026):** [dev.to/cydavid/treating-the-ui-as-a-contract-eliminating-the-wait-in-modern-development-673](https://dev.to/cydavid/treating-the-ui-as-a-contract-eliminating-the-wait-in-modern-development-673).
    
- **BrowserStack — Accessibility Design Toolkit (Figma Handoff):** [browserstack.com/accessibility-testing/accessibility-design-toolkit](https://www.browserstack.com/accessibility-testing/accessibility-design-toolkit).
    
- **Minitap AI — Mobile BDD Testing: How It Works & Where It Fails (2026):** [minitap.ai/magazine/bdd-mobile-testing-limits](https://www.minitap.ai/magazine/bdd-mobile-testing-limits).
    
- **Drizz — Gherkin Syntax Guide for Mobile Testing Teams & Framework Comparison:** [drizz.dev/post/gherkin-syntax](https://www.drizz.dev/post/gherkin-syntax) y [drizz.dev/post/detox-vs-appium-vs-maestro-which-mobile-testing-framework-in-2026](https://www.drizz.dev/post/detox-vs-appium-vs-maestro-which-mobile-testing-framework-in-2026).
    
- **Applitools — A Journey to Better Automation with the Screenplay Pattern:** [applitools.com/blog/better-automation-screenplay-pattern](https://applitools.com/blog/better-automation-screenplay-pattern/).