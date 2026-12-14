# Procedimiento básico de AIDevFrame

## Propósito

Definir cómo utilizar Architect, Developer y Auditor & Mentor con un agente compatible, sin coordinación automática ni selección visual obligatoria de agentes.

## Preparación

1. Trabajar desde la raíz del repositorio.
2. Confirmar que `AGENTS.md` está disponible.
3. Confirmar que el adaptador del agente y sus instrucciones están disponibles.
4. Mantener el modo de permisos de la herramienta en **Solicitar aprobación**, si existe.
5. Usar una conversación separada para cada rol cuando se requiera una frontera operativa clara.

## Selección del rol

Invocar explícitamente el rol correspondiente al inicio de la conversación, utilizando el mecanismo del adaptador:

- `Architect` para análisis y planificación.
- `Developer` para implementación y verificación.
- `Auditor & Mentor` para revisión y aprendizaje.

La invocación del rol reduce la repetición de instrucciones, pero no crea permisos técnicos independientes ni garantiza aislamiento del rol.

La invocación explícita es obligatoria para cambiar de fase. La aprobación de un plan no activa Developer automáticamente y la finalización de una implementación no activa Auditor automáticamente.

## Persistencia del plan

El flujo normal utiliza una misma conversación. Architect prepara el plan, el usuario lo aprueba y después invoca explícitamente el rol Developer mediante el adaptador. En un proyecto derivado, Developer debe crear `docs/` y `docs/planning/` si no existen, añadir `docs/README.md` y el `README.md` de cada carpeta creada, y guardar el plan aprobado utilizando `.agents/templates/plan.md` antes de modificar código. En el repositorio AIDevFrame no debe crear estos artefactos para documentar su propia evolución.

No debe suponerse que una conversación nueva transmite automáticamente el contexto de otra.

## Ciclo normal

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
10. **Auditoría:** Auditor revisa independientemente cambios, pruebas, evidencias y trazabilidad.
11. **Decisión de cambio:** el usuario decide si incorpora el resultado al estado oficial.
12. **Operación Git:** commit, push, merge u otra operación requiere autorización independiente.

La aceptación funcional, la decisión de cambio y la operación Git son decisiones distintas.

### Fase 1 — Constitución, Spec y clarificación

Iniciar una conversación con el rol Architect mediante el adaptador y proporcionar la necesidad concreta.

Architect debe constituir la tarea, redactar la Spec, resolver o registrar las clarificaciones y entregar un plan. No debe modificar archivos ni ejecutar comandos.

### Fase 2 — Aprobación del plan

El usuario revisa el plan y responde con una de estas decisiones:

- **Aprobado:** Developer puede implementar el alcance indicado.
- **Modificar:** Architect debe ajustar el plan.
- **Alternativas:** Architect debe comparar otras soluciones.
- **Rechazado:** el ciclo termina o se redefine la necesidad.

No iniciar Developer con un plan no aprobado.

### Fase 3 — Tests-first e implementación

Después de la aprobación, el usuario debe iniciar o cambiar explícitamente a una conversación con el rol Developer mediante el adaptador y proporcionar:

- plan aprobado;
- alcance de la tarea;
- criterios de aceptación;
- restricciones relevantes;
- información adicional que Architect no haya podido persistir.

Developer debe definir primero los tests o verificaciones, ejecutar la línea base cuando aplique, implementar únicamente el incremento aprobado, ejecutar las verificaciones adecuadas y producir su informe.

Si el plan no se ha persistido, la copia del plan aprobado en el mensaje de Developer constituye el contexto de entrada de esta fase.

### Fase 4 — Validación y aceptación funcional

Developer debe validar cada criterio de la Spec antes de entregar el resultado a Auditor. El usuario debe aceptar funcionalmente el resultado o rechazarlo.

### Fase 5 — Auditoría

Después del informe de Developer, el usuario debe iniciar o cambiar explícitamente a una conversación con el rol Auditor & Mentor mediante el adaptador y proporcionar:

- requisito original;
- plan aprobado;
- informe de Developer;
- archivos o cambios relevantes;
- resultados y evidencias de pruebas.

Auditor debe revisar directamente el repositorio y no limitarse al informe de Developer.

### Fase 6 — Decisión de cambio y resolución

- Si el resultado es **aprobado**, el usuario decide si continúa con la siguiente tarea.
- La aceptación funcional no autoriza automáticamente un commit, push, merge u otra operación Git.
- Si hay observaciones bajas o informativas, pueden registrarse como trabajo pendiente.
- Si hay incidencias medias, altas o críticas, Developer debe corregir según la decisión del usuario.
- Para corregirlas, el usuario debe volver a invocar explícitamente el rol Developer mediante el adaptador.
- Tras una corrección relevante, Auditor debe repetir la revisión.

## Artefactos recomendados

En proyectos derivados, crear mediante Developer únicamente las ubicaciones necesarias. `docs/README.md` y cada README de subcarpeta deben basarse en `.agents/templates/documentation-directory-readme.md` y adaptarse a su contenido real.

Las ubicaciones disponibles son:

- `docs/requirements/` — requisitos y criterios de aceptación.
- `docs/planning/` — planes aprobados.
- `docs/architecture/` — arquitectura y ADR.
- `docs/implementation/` — informes de Developer.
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
