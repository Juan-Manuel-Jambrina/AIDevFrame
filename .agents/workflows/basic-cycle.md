# Procedimiento básico de AIDevFrame

## Propósito

Definir cómo utilizar Architect, Developer y Auditor & Mentor con un agente compatible, sin coordinación automática ni selección visual obligatoria de agentes.

## Preparación

1. Trabajar desde la raíz del repositorio.
2. Confirmar que `AGENTS.md` está disponible.
3. Confirmar que el adaptador del agente y sus instrucciones están disponibles.
4. Mantener el modo de permisos de la herramienta en **Solicitar aprobación**, si existe.
5. Usar tres sesiones independientes, una por rol, sin reutilizar la conversación anterior.

## Selección del rol

Invocar explícitamente el rol correspondiente al inicio de la conversación, utilizando el mecanismo del adaptador:

- `Architect` para análisis y planificación.
- `Developer` para implementación y verificación.
- `Auditor & Mentor` para revisión y aprendizaje.

La invocación del rol reduce la repetición de instrucciones, pero no crea permisos técnicos independientes ni garantiza aislamiento del rol.

La invocación explícita es obligatoria para cambiar de fase. La aprobación de un plan no activa Developer automáticamente y la finalización de una implementación no activa Auditor automáticamente.

## Persistencia del plan

El flujo utiliza tres sesiones independientes, una por rol. Architect prepara el plan en su sesión y el usuario lo aprueba explícitamente. En un proyecto derivado, Architect persiste la Constitución, la Spec, las clarificaciones y el plan aprobado en `docs/requirements/` y `docs/planning/` (utilizando `.agents/templates/plan.md`) en modo `Completa`, o el brief `docs/planning/brief-<id>.md` en modo `Ligera`, y deja el handoff `docs/handoff/architect-a-developer.md`. Developer crea `docs/` y las subcarpetas necesarias si no existen, añade `docs/README.md` y el `README.md` de cada carpeta creada, y lee el handoff al iniciar su sesión. Después el usuario invoca explícitamente el rol Developer mediante el adaptador. En el repositorio AIDevFrame no debe crear estos artefactos para documentar su propia evolución.

No debe suponerse que una conversación nueva transmite automáticamente el contexto de otra.

## Modos de ejecución

- **Completa:** artefactos separados (`docs/requirements/` y `docs/planning/`), matriz de trazabilidad para cambios no triviales e informe completo. Aplica a `New Project`, cambios arquitectónicos o de seguridad, y a cualquier incremento en que el riesgo o el usuario lo requieran.
- **Ligera (SDD resumido):** todo el contexto del incremento se condensa en un único artefacto `docs/planning/brief-<id>.md` (`.agents/templates/brief.md`), con las secciones `Constitución resumida`, `Spec resumida`, `Clarificaciones y supuestos`, `Plan y tareas`, `Validación y trazabilidad` y `Aprobación`. Architect lo crea tras aprobación y deja el handoff referenciando su ruta; Developer actualiza `Validación y trazabilidad` y `Aprobación`; Auditor lee handoff, brief y diff. Aplica a `Bug Fix` acotados e incrementos pequeños sin impacto arquitectónico ni de seguridad; no crea artefactos separados ni filas de matriz salvo decisión explícita. El informe de auditoría sigue persistiéndose por separado en `docs/audits/`.

`New Project` y `Refactoring` son workflows distintos y no se fusionan: el primero crea una base desde cero y el segundo preserva el comportamiento existente.

## Flujo SDD obligatorio por tarea

Cada tarea sigue estas fases, con aprobación humana en cada gate importante:

1. **Constitución independiente:** objetivo, alcance, actores, restricciones y definición de terminado.
2. **Spec persistente:** Markdown estructurado y escenarios `Given / When / Then` para el comportamiento verificable.
3. **Clarificación:** resolver ambigüedades y registrar decisiones. Estados: `CLARIFIED`, `PARTIALLY_CLARIFIED` o `BLOCKED`.
4. **Plan:** definir cómo se implementará la Spec, sin redefinirla.
5. **Tareas:** descomponer el plan; cada tarea debe tener una verificación asociada.
6. **Tests-first:** definir un test o verificación antes de implementar cada comportamiento nuevo o corregido.
7. **Implementación:** Developer aplica únicamente el alcance aprobado.
8. **Validación:** Developer comprueba cada criterio de la Spec y entrega evidencias.
9. **Aceptación funcional:** el usuario decide si el resultado cumple la Spec.
10. **Auditoría:** Auditor revisa independientemente cambios, pruebas, evidencias y trazabilidad del incremento, con revisión `diff-first` y modo `Ligera` o `Completa` según el riesgo.
11. **Decisión de cambio:** el usuario decide si incorpora el resultado al estado oficial.
12. **Operación Git:** commit, push, merge u otra operación requiere autorización independiente.

La aceptación funcional, la decisión de cambio y la operación Git son decisiones distintas.

### Fase 1 — Constitución, Spec y clarificación

Abrir una sesión nueva con el rol Architect mediante el adaptador y proporcionar la necesidad concreta.

Architect debe constituir la tarea, redactar la Spec, resolver o registrar las clarificaciones y entregar un plan. Tras aprobación explícita, en modo `Completa` persiste sus documentos en `docs/requirements/` y `docs/planning/`, y en modo `Ligera` crea el único artefacto `docs/planning/brief-<id>.md`; en ambos casos deja el handoff `docs/handoff/architect-a-developer.md` referenciando las rutas. No debe modificar archivos fuera de las carpetas permitidas ni ejecutar comandos.

### Fase 2 — Aprobación del plan

El usuario revisa el plan y responde con una de estas decisiones:

- **Aprobado:** Developer puede implementar el alcance indicado.
- **Modificar:** Architect debe ajustar el plan.
- **Alternativas:** Architect debe comparar otras soluciones.
- **Rechazado:** el ciclo termina o se redefine la necesidad.

No iniciar Developer con un plan no aprobado.

### Fase 3 — Tests-first e implementación

Después de la aprobación, el usuario debe abrir una sesión nueva con el rol Developer mediante el adaptador y aportar únicamente la información que no esté persistida en `docs/`. Developer lee primero `docs/handoff/architect-a-developer.md` si existe y después el brief (modo `Ligera`) o el plan aprobado y los artefactos (modo `Completa`) desde disco, sin pedir al usuario que los reenvíe. Define primero los tests o verificaciones, ejecuta la línea base cuando aplique, implementa únicamente el incremento aprobado, ejecuta las verificaciones adecuadas y produce su informe; en modo `Ligera` actualiza `Validación y trazabilidad` y `Aprobación` en el brief.

Si Architect no ha persistido el plan o el handoff requerido no está disponible, Developer debe detenerse y pedir al usuario que vuelva a la sesión Architect o que autorice un procedimiento de recuperación aprobado; no debe aceptar como sustituto automático una copia del plan reenviado en el chat.

### Fase 4 — Validación y aceptación funcional

Developer debe validar cada criterio de la Spec antes de entregar el resultado a Auditor, dejar el handoff `docs/handoff/developer-a-auditor.md` y producir su informe. El usuario debe aceptar funcionalmente el resultado o rechazarlo.

### Fase 5 — Auditoría

Después del informe de Developer, el usuario debe abrir una sesión nueva con el rol Auditor & Mentor mediante el adaptador y aportar únicamente la información que no esté persistida en `docs/`. Auditor lee primero `docs/handoff/developer-a-auditor.md` si existe y después el brief (modo `Ligera`) o los artefactos aprobados (modo `Completa`) desde disco, aplica revisión `diff-first` y modo `Ligera` o `Completa` según el riesgo del incremento, y no se limita al informe de Developer. Tras la aprobación del usuario, persiste su informe en `docs/audits/`, muestra en el chat solo resumen breve, estado y enlace, y solicita el borrado de `docs/handoff/*`.

### Fase 6 — Decisión de cambio y resolución

- Si el resultado es **aprobado**, el usuario decide si continúa con la siguiente tarea.
- La aceptación funcional no autoriza automáticamente un commit, push, merge u otra operación Git.
- Si hay observaciones bajas o informativas, pueden registrarse como trabajo pendiente.
- Si hay incidencias medias, altas o críticas, Developer debe corregir según la decisión del usuario.
- Para corregirlas, el usuario debe volver a invocar explícitamente el rol Developer en una sesión nueva mediante el adaptador.
- Tras una corrección relevante, Auditor debe repetir la revisión en una sesión nueva.

## Artefactos recomendados

En proyectos derivados, crear mediante Developer únicamente las ubicaciones necesarias; cada rol persiste solo en las carpetas permitidas por `AGENTS.md`. `docs/README.md` y cada README de subcarpeta deben basarse en `.agents/templates/documentation-directory-readme.md` y adaptarse a su contenido real; en modo `Ligera`, el brief se basa en `.agents/templates/brief.md`.

Las ubicaciones disponibles son:

- `docs/requirements/` — requisitos y criterios de aceptación.
- `docs/planning/` — planes aprobados y briefs del modo `Ligera` (`brief-<id>.md`).
- `docs/implementation/` — informes de Developer.
- `docs/handoff/` — resúmenes temporales entre roles (se borran al finalizar el workflow).
- `docs/audits/` — auditorías.
- `docs/decisions/` — decisiones de cambio y ADR cuando corresponda.
- `docs/learning/` — lecciones y conceptos relevantes.
- `docs/traceability/` — matriz y guía de relaciones entre artefactos.

La carpeta `docs/` y sus subcarpetas se crean bajo demanda, no como parte del repositorio plantilla AIDevFrame.

No crear estos directorios hasta que el proyecto piloto lo justifique.

## Contrato mínimo entre fases

En proyectos derivados, cada transición conserva la cadena SDD completa: Constitución → Spec → Clarificación → Plan → Tarea → Test → Cambio → Validación → Aceptación → Auditoría. La evolución interna de AIDevFrame no genera filas en la matriz de proyectos derivados.

Cada transición debe conservar esta trazabilidad:

`Requisito → Plan aprobado → Tarea → Cambio → Prueba → Evidencia → Auditoría`

Si falta un elemento, debe declararse como limitación y no darse por verificado.

## Detención obligatoria

El agente debe detenerse y pedir decisión del usuario cuando:

- falte información esencial;
- el alcance no esté aprobado;
- sea necesario cambiar la arquitectura;
- se necesite una dependencia nueva no autorizada;
- aparezca una incidencia crítica;
- una operación exceda los permisos o el objetivo de la sesión;
- no pueda verificarse una afirmación relevante.

## Primera prueba del procedimiento

Usar una tarea pequeña y reversible. El objetivo de la prueba es validar el flujo, no construir todavía todo el framework:

1. Architect prepara un plan mediante el adaptador.
2. El usuario lo aprueba.
3. Developer implementa un incremento pequeño mediante el adaptador.
4. Auditor & Mentor revisa el resultado mediante el adaptador.
5. El usuario evalúa la utilidad del ciclo y ajusta las instrucciones.
