# AIDevFrame

AIDevFrame es un framework reutilizable de ingeniería de software asistida por agentes. Organiza el desarrollo completo en ciclos incrementales, trazables y controlados, desde el análisis de necesidades hasta la implementación, las pruebas, la auditoría y el aprendizaje.

Su objetivo no es generar código sin control, sino establecer una metodología reutilizable para trabajar con agentes de IA en proyectos nuevos y existentes.

## Inicio de una nueva sesión

1. Abre el proyecto en la herramienta del agente elegido.
2. Abre el repositorio correcto: `AIDevFrame`.
3. Invoca explícitamente el rol correspondiente:
   - **Architect** para analizar y preparar un plan.
   - **Developer** para implementar un plan aprobado.
   - **Auditor & Mentor** para revisar cambios y evidencias.
4. Indica la tarea concreta y el procedimiento: `New Project`, `New Feature`, `Bug Fix` o `Refactoring`.

Al comenzar, puedes pedir esta confirmación antes de trabajar:

> Confirma la superficie utilizada (Codex, GitHub Copilot Chat u OpenCode), el adaptador o configuración nativa cargada, el repositorio y el rol activo. Distingue lo verificado de lo que solo puedas inferir y no implementes todavía.

La herramienta anfitriona determina su adaptador mediante sus convenciones nativas: Codex utiliza `.agents/skills/`, Copilot `.github/` y OpenCode `.opencode/`. Si el agente no puede confirmar la superficie, el adaptador o el rol, debe indicarlo y esperar confirmación.

Para Copilot Chat en VS Code, utiliza `.github/copilot-instructions.md` y selecciona los custom agents de `.github/agents/`. Los prompts de `.github/prompts/` son un fallback. Para otros agentes, utiliza el adaptador correspondiente cuando exista.

Ejemplo para una sesión Architect:

> [Architect](.agents/skills/architect/SKILL.md)<br>
> Quiero añadir [descripción]. Analiza el repositorio y prepara el plan correspondiente como `New Feature`. No modifiques archivos fuera de las carpetas permitidas en `docs/` ni ejecutes comandos.

Después de aprobar el plan, abre otra sesión:

> [Developer](.agents/skills/developer/SKILL.md)<br>
> Implementa únicamente el incremento aprobado; lee el handoff y los artefactos desde `docs/`.

Finalmente, inicia otra sesión:

> [Auditor & Mentor](.agents/skills/auditor-mentor/SKILL.md)<br>
> Audita la implementación y sus evidencias. No modifiques archivos fuera de `docs/audits/` y `docs/handoff/` ni ejecutes comandos.

Cada incremento utiliza tres sesiones independientes, una por rol. La aprobación del plan no cambia automáticamente de rol ni reutiliza la conversación anterior; debes invocar explícitamente el siguiente rol en una sesión nueva.

## Qué proporciona

- Tres roles especializados: Architect, Developer y Auditor & Mentor.
- Adaptadores documentales para agentes compatibles.
- Workflows para proyectos nuevos, funcionalidades, errores y refactorizaciones.
- Contratos de comunicación entre fases.
- Estándares generales de arquitectura, desarrollo, testing, seguridad, documentación y Git.
- Perfiles tecnológicos para Python, HTML y JavaScript.
- Trazabilidad SDD entre Constitución, Spec, clarificaciones, plan, tareas, tests, cambios, validación, aceptación y auditoría.
- Integración inicial con Git local y GitHub mediante operaciones manuales aprobadas.
- Flujo Spec-Driven Development con Constitución, Spec, clarificación, tests-first, validación y decisión de cambio.
- Licencia MIT, guía de contribución y política de seguridad.

## Índice

### Roles

- [Architect](.agents/roles/architect.md)
- [Developer](.agents/roles/developer.md)
- [Auditor & Mentor](.agents/roles/auditor-mentor.md)

### Skills

- [Architect skill](.agents/skills/architect/SKILL.md)
- [Developer skill](.agents/skills/developer/SKILL.md)
- [Auditor & Mentor skill](.agents/skills/auditor-mentor/SKILL.md)

Las skills anteriores son la integración específica de Codex. El núcleo metodológico se encuentra en los roles, workflows, contratos y plantillas; otros agentes utilizan sus propios adaptadores.

### Adaptadores

- [Codex](.agents/adapters/codex/README.md)
- [GitHub Copilot Chat en VS Code](.agents/adapters/copilot-chat/README.md)
- [OpenCode desde VS Code](.agents/adapters/opencode/README.md)

En Copilot Chat, los roles se seleccionan desde los custom agents de `.github/agents/`. Los prompts de `.github/prompts/` se mantienen como fallback para superficies que no soporten custom agents.

En OpenCode, los roles se seleccionan desde los agentes Markdown de `.opencode/agents/`. VS Code proporciona el workspace y la terminal integrada; no se utiliza una extensión de VS Code.

La carpeta `.agents/adapters/` contiene la documentación común de los adaptadores, no necesariamente los archivos que cada herramienta descubre de forma nativa. Por eso las configuraciones específicas permanecen en sus ubicaciones propias: las skills de Codex en `.agents/skills/`, los custom agents de Copilot en `.github/agents/` y los agentes de OpenCode en `.opencode/agents/`. Mover estos archivos dentro de `.agents/adapters/` podría impedir que la herramienta correspondiente los cargase automáticamente.

- [AIDevFrame Architect](.github/agents/architect.agent.md)
- [AIDevFrame Developer](.github/agents/developer.agent.md)
- [AIDevFrame Auditor & Mentor](.github/agents/auditor.agent.md)

### Workflows

- [Basic Cycle](.agents/workflows/basic-cycle.md)
- [New Project](.agents/workflows/new-project.md)
- [New Feature](.agents/workflows/new-feature.md)
- [Bug Fix](.agents/workflows/bug-fix.md)
- [Refactoring](.agents/workflows/refactoring.md)
- [Git y GitHub](.agents/workflows/git-github.md)

### Contratos

- [Contratos](.agents/contracts/README.md)
- [Architect Output](.agents/contracts/architect-output.md)
- [Developer Input](.agents/contracts/developer-input.md)
- [Developer Output](.agents/contracts/developer-output.md)
- [Audit Output](.agents/contracts/audit-output.md)

### Plantillas SDD

- [Brief SDD resumido](.agents/templates/brief.md)
- [Constitution](.agents/templates/constitution.md)
- [Spec](.agents/templates/spec.md)
- [Clarification](.agents/templates/clarification.md)
- [Validation](.agents/templates/validation.md)
- [Change decision](.agents/templates/change-decision.md)
- [Framework version](.agents/templates/framework-version.md)
- [Documentation directory README](.agents/templates/documentation-directory-readme.md)

### Estándares

- [Architecture](.agents/standards/architecture.md)
- [Coding](.agents/standards/coding.md)
- [Testing](.agents/standards/testing.md)
- [Security](.agents/standards/security.md)
- [Documentation](.agents/standards/documentation.md)
- [Version Control](.agents/standards/version-control.md)

### Perfiles tecnológicos

- [Python](.agents/profiles/python.md)
- [HTML](.agents/profiles/html.md)
- [JavaScript](.agents/profiles/javascript.md)

### Proyecto

- [LICENSE](LICENSE)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [SECURITY.md](SECURITY.md)

### Trazabilidad

La guía y la matriz de trazabilidad se crean en el proyecto derivado cuando el primer cambio documentado las necesita. No forman parte del estado persistente de AIDevFrame.

### Documentación persistente

Los documentos de trabajo de un proyecto derivado se guardan en `docs/` después de la aprobación correspondiente. Developer crea esta carpeta bajo demanda, añade `docs/README.md` para describir la estructura general y añade un `README.md` descriptivo en cada subcarpeta creada. Cada rol persiste únicamente en las carpetas permitidas definidas en `AGENTS.md`:

```text
docs/
├── requirements/     Requisitos aprobados (Architect)
├── planning/         Planes aprobados y briefs resumidos brief-<id>.md (Architect)
├── implementation/   Informes de Developer
├── audits/           Informes de Auditor & Mentor
├── decisions/        ADR y decisiones relevantes
├── handoff/          Resúmenes temporales entre roles (se borran al finalizar el workflow)
├── learning/         Conceptos y lecciones aprendidas
└── traceability/     Matriz y guía de trazabilidad
```

La estructura anterior es una referencia para proyectos derivados; AIDevFrame no contiene esas carpetas ni sus documentos de trabajo.

Procedimiento para proyectos derivados:

1. Architect prepara una Constitución independiente y la persiste en `docs/requirements/` (en modo `Completa`; en modo `Ligera`, todos los artefactos se condensan en `docs/planning/brief-<id>.md`).
2. Architect prepara la Spec y la persiste en `docs/requirements/` (o en el brief en modo `Ligera`).
3. Architect registra y cierra las clarificaciones y persiste el plan en `docs/planning/` (o en el brief en modo `Ligera`).
4. El usuario aprueba explícitamente la entrega de Architect.
5. Architect deja el handoff `docs/handoff/architect-a-developer.md` y Developer lo lee al iniciar su sesión.
6. Developer define tests o verificaciones primero, implementa las tareas aprobadas y persiste sus evidencias.
7. Developer deja el handoff `docs/handoff/developer-a-auditor.md`.
8. Developer valida cada criterio de la Spec y entrega sus evidencias.
9. El usuario realiza la aceptación funcional.
10. Auditor lee el handoff de Developer, aplica revisión `diff-first` y modo `Ligera` (brief + diff) o `Completa` según el riesgo, revisa el cambio, la Spec o el brief, la validación y la trazabilidad del incremento, y persiste su informe en `docs/audits/` mostrando en el chat solo resumen, estado y enlace.
11. Auditor solicita al usuario el borrado de `docs/handoff/*` tras aprobación explícita.
12. El usuario decide si acepta el cambio y autoriza separadamente las operaciones Git.

`New Project` y `Refactoring` son workflows distintos: el primero crea una base desde cero y el segundo preserva el comportamiento existente; no se fusionan. La Constitución, la Spec, las clarificaciones y los documentos aprobados se conservan según las convenciones de `docs/`. Las evoluciones internas de AIDevFrame no se registran como filas de proyecto en la matriz, salvo decisión explícita.

Las plantillas disponibles son:

- [Requirement](.agents/templates/requirement.md)
- [Plan](.agents/templates/plan.md)
- [Implementation report](.agents/templates/implementation-report.md)
- [Audit report](.agents/templates/audit-report.md)
- [ADR](.agents/templates/adr.md)
- [Project README](.agents/templates/project-readme.md)
- [Brief SDD resumido](.agents/templates/brief.md)
- [Constitution](.agents/templates/constitution.md)
- [Spec](.agents/templates/spec.md)
- [Clarification](.agents/templates/clarification.md)
- [Validation](.agents/templates/validation.md)
- [Change decision](.agents/templates/change-decision.md)

La plantilla de versión y actualización del framework está en [.agents/templates/framework-version.md](.agents/templates/framework-version.md). La copia de un proyecto derivado se guarda como `docs/framework-version.md`.

Para cambios menores en modo `Completa` puede utilizarse una entrada simplificada en la matriz; en modo `Ligera` se usa el brief.

## Cómo utilizar AIDevFrame en un proyecto nuevo

### Opción recomendada: repositorio plantilla de GitHub

Si `AIDevFrame` está configurado como repositorio plantilla:

1. Abrir el repositorio en GitHub.
2. Seleccionar **Use this template**.
3. Elegir **Create a new repository**.
4. Crear el repositorio del nuevo proyecto.
5. Clonarlo localmente.
6. Abrirlo en VS Code.

El proyecto heredará `AGENTS.md`, `.agents/` y, si se utiliza Copilot Chat u OpenCode desde VS Code, `.github/` o `.opencode/` respectivamente. Tendrá su propio historial Git y remoto.

### Copia manual

Si no se utiliza una plantilla, copiar al nuevo proyecto:

```text
AGENTS.md
.agents/
.github/
.opencode/
```

No copiar la carpeta `.git` de AIDevFrame.

El nuevo proyecto debe conservar su propio `README.md`, adaptado a su producto y tecnología.

## Inicio de un proyecto nuevo

Desde la raíz del nuevo repositorio con Copilot Chat:

1. Abrir el proyecto en VS Code con Copilot Chat.
2. Comprobar que `AGENTS.md` está en la raíz.
3. Comprobar que existen `.github/copilot-instructions.md`, `.github/agents/` y `.github/prompts/`.
4. Seleccionar `AIDevFrame Architect` en el selector de Copilot Chat:

```text
Analiza la necesidad como Architect de AIDevFrame.
```

5. Solicitar el workflow `New Project`:

```text
Analiza este proyecto nuevo siguiendo el workflow New Project. Identifica requisitos, tecnología, arquitectura, estructura inicial, pruebas y primer incremento. No modifiques archivos fuera de las carpetas permitidas en `docs/`.
```

6. Revisar y aprobar Constitución, Spec, clarificaciones y plan.
7. Invocar explícitamente Developer:

```text
Selecciona `AIDevFrame Developer` e implementa únicamente el Plan aprobado.
```

8. Aportar únicamente la información no persistida y autorizar el alcance acordado; el handoff y los artefactos se leen desde `docs/`.
9. Realizar la aceptación funcional del resultado.
10. Invocar explícitamente Auditor:

```text
Selecciona `AIDevFrame Auditor & Mentor` y audita la implementación y sus evidencias.
```

11. Revisar el resultado de la auditoría.
12. Tomar la decisión de cambio.
13. Autorizar Git por separado.

### Inicio con OpenCode desde VS Code

1. Abrir el proyecto en VS Code.
2. Comprobar que `AGENTS.md` y `.opencode/agents/` están en la raíz.
3. Iniciar OpenCode desde la terminal integrada.
4. Seleccionar `architect` y solicitar el workflow correspondiente.
5. Revisar y aprobar Constitución, Spec, Clarificaciones y Plan.
6. Seleccionar `developer` e implementar únicamente el Plan aprobado.
7. Revisar tests, implementación y validación.
8. Aprobar funcionalmente el resultado.
9. Seleccionar `auditor` y revisar las evidencias.
10. Tomar la decisión de cambio después de una auditoría aprobada.
11. Autorizar Git por separado.

## Flujo normal de trabajo

El ciclo SDD de cada tarea es:

```text
Constitución → Spec → Clarificación → Plan → Tareas → Tests-first
→ Implementación → Validación → Aceptación funcional → Auditoría
→ Decisión de cambio → Operación Git autorizada, si procede
```

La aceptación funcional, la decisión de cambio y la autorización de operaciones Git son gates independientes.

```text
Architect: Constitución → Spec → Clarificación → Plan
                              ↓ aprobación humana
Developer: Tareas → Tests-first → Implementación → Validación
                              ↓ aceptación funcional
Auditor: Auditoría
                              ↓
Usuario: Decisión de cambio → Git autorizado, si procede
```

La transición entre roles siempre debe ser explícita:

- Aprobar un plan no activa Developer automáticamente.
- Terminar una implementación no activa Auditor automáticamente.
- Una corrección requiere volver a invocar Developer.

## Selección de roles y contexto

Invoca explícitamente el rol correspondiente mediante el adaptador del agente. En Copilot Chat se seleccionan los custom agents de `.github/agents/`; los prompts de `.github/prompts/` son un fallback. En OpenCode se seleccionan los agentes de `.opencode/agents/`. En Codex se utilizan sus skills; otros adaptadores pueden definir otro mecanismo. `AGENTS.md` define las reglas comunes y la carga selectiva de contexto.

La transición entre fases es manual: el usuario aprueba Constitución, Spec, clarificaciones y plan antes de Developer; acepta funcionalmente el resultado antes de Auditor; y decide el cambio después de la auditoría. Si se cambia de conversación, los documentos aprobados deben conservarse en `docs/` y el plan debe poder leerse desde `docs/planning/`.

### Duración del rol activo

El rol seleccionado se mantiene durante toda la conversación hasta que el usuario invoque explícitamente otro rol o inicie una nueva conversación con otro rol.

La finalización de una tarea, la entrega de un informe o la aprobación de un plan no desactivan el rol ni cambian automáticamente la fase de trabajo. Por tanto:

- Una conversación Architect sigue siendo Architect después de entregar el plan.
- Una conversación Developer sigue siendo Developer después de completar la implementación.
- Una conversación Auditor & Mentor sigue siendo Auditor & Mentor después de emitir la auditoría.
- Si se solicita una acción incompatible con el rol activo, el agente debe señalarlo y no ejecutarla automáticamente.

El usuario debe invocar explícitamente el rol siguiente para cambiar de fase, incluso si la tarea anterior ya ha terminado.

## Workflows disponibles

- **New Project:** descubrimiento, tecnología, arquitectura, estructura inicial, configuración y primer incremento.
- **New Feature:** incorporación incremental de una funcionalidad a un proyecto existente.
- **Bug Fix:** diagnóstico, causa raíz, reproducción, corrección y regresión.
- **Refactoring:** mejora estructural sin cambiar el comportamiento esperado.
- **Git y GitHub:** ramas, revisión de cambios, commits y push manual.

Seleccionar siempre el workflow que corresponda al tipo real de trabajo.

## Perfiles tecnológicos

Los perfiles adaptan los estándares al ecosistema técnico:

- **Python:** convenciones, entornos, testing, linting, tipos, dependencias y seguridad.
- **HTML:** semántica, accesibilidad, validación, testing y seguridad del marcado.
- **JavaScript:** runtime, módulos, dependencias, testing, linting, asincronía y seguridad.

No aplicar un perfil a una tecnología distinta. No añadir frameworks, dependencias o herramientas por defecto.

## Git y GitHub

AIDevFrame utiliza Git local y sincronización manual con GitHub.

Flujo recomendado:

```text
Plan aprobado
→ rama de tarea
→ implementación
→ pruebas
→ revisión del diff
→ auditoría
→ commit aprobado
→ push aprobado
```

Reglas principales:

- Trabajar en ramas de tarea.
- Revisar el diff antes del commit.
- Relacionar el commit con una tarea o requisito.
- No incluir secretos ni archivos generados.
- Commit y push requieren aprobación explícita.
- No realizar merge, force push, rebase destructivo ni eliminar ramas sin autorización independiente.

Más información en [version-control.md](.agents/standards/version-control.md) y [git-github.md](.agents/workflows/git-github.md).

## Trazabilidad

La matriz documenta los proyectos derivados que utilizan AIDevFrame; las evoluciones internas del framework quedan fuera de esa matriz salvo decisión explícita.

Cada incremento de un proyecto derivado debe conservar, cuando sea aplicable:

```text
Constitución → Spec → Clarificación → Plan → Tarea → Test
→ Cambio implementado → Validación → Aceptación funcional
→ Auditoría → Decisión de cambio → Evidencia Git
```

Registrar también decisiones arquitectónicas, riesgos, limitaciones, deuda técnica, incidencias y lecciones aprendidas.

### Matriz de trazabilidad

En un proyecto derivado, la matriz persistente se encuentra en `docs/traceability/matrix.md` y su guía en `docs/traceability/README.md`, creados por Developer junto con el `README.md` de la subcarpeta cuando el plan aprobado lo requiera.

Para cambios no triviales de proyectos derivados en modo `Completa`, utilizar identificadores relacionados (en modo `Ligera`, la sección `Validación y trazabilidad` de `docs/planning/brief-<id>.md` sustituye la fila de la matriz salvo decisión explícita):

```text
CONST-001     Constitución
SPEC-001      Spec
CLAR-001      Clarificación
REQ-001       Requisito
PLAN-001      Plan aprobado
TASK-001      Tarea
CHANGE-001    Cambio implementado
TEST-001      Prueba
EVIDENCE-001  Evidencia
VALID-001     Validación
AUDIT-001     Auditoría
DECISION-001  Decisión de cambio
COMMIT-001    Evidencia Git
```

El flujo de mantenimiento es:

1. Architect propone los identificadores y relaciones iniciales.
2. El usuario aprueba el plan.
3. Developer actualiza `docs/traceability/matrix.md` durante la implementación del proyecto derivado.
4. Auditor verifica que las relaciones y evidencias sean coherentes.
5. El usuario aprueba el resultado o acepta las excepciones.

La matriz es semiautomática: los agentes pueden mantenerla, pero las decisiones, aprobaciones y aceptación de riesgos siguen requiriendo intervención humana. Para cambios menores puede indicarse: `Trazabilidad simplificada: cambio menor sin impacto funcional.`

## Permisos y limitaciones

Las restricciones de Architect y Auditor son reglas procedimentales. La herramienta elegida puede no ofrecer aislamiento técnico independiente por rol.

Por ello:

- Mantener el modo de aprobación disponible en la herramienta elegida.
- Usar tres sesiones independientes, una por rol, en cada incremento.
- Rechazar operaciones de escritura iniciadas desde Architect o Auditor.
- Revisar manualmente las operaciones sensibles.
- No considerar el texto del agente como evidencia suficiente de que una acción se ejecutó.

La coordinación entre roles es manual en esta versión. No existe un coordinador automático obligatorio.

## Buenas prácticas

- Mantener cambios pequeños y revisables.
- Evitar sobreingeniería.
- No mezclar funcionalidades, correcciones y refactorizaciones no relacionadas.
- Distinguir hechos verificados, supuestos, recomendaciones y limitaciones.
- Probar según el riesgo, no solo según la cobertura.
- Detenerse ante cambios arquitectónicos o ampliaciones de alcance no aprobadas.

## Estado actual

La primera versión del framework incluye:

- `AGENTS.md`.
- Tres roles y tres skills.
- Cuatro workflows iniciales.
- Contratos de comunicación.
- Estándares generales.
- Perfiles Python, HTML y JavaScript.
- Integración básica con Git y GitHub.
- Flujo SDD integrado: Constitución, Spec, Clarificación, tests-first, Validación, Aceptación funcional, Auditoría y Decisión de cambio.
- Plantillas SDD para Constitución, Spec, Clarificación, Validación y Decisión de cambio.
- Adaptador documental de Nivel 3 verificado para Copilot Chat en VS Code.
- Custom agents de Architect, Developer y Auditor & Mentor para el selector de Copilot Chat.
- Adaptador documental de OpenCode desde VS Code con `LEVEL-3-VERIFIED`, validado mediante piloto aislado.

Los adaptadores de Copilot Chat y OpenCode se validaron mediante pilotos reversibles de proyectos derivados. Las futuras evoluciones de AIDevFrame deben seguir validándose con proyectos piloto antes de añadir más perfiles, automatización o integraciones.
