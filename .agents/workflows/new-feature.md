# Workflow: New Feature

## Objetivo

Este workflow aplica el flujo SDD común de `basic-cycle.md`: Constitución independiente, Spec persistente, Clarificación, Plan, Tareas, tests-first, Implementación, Validación, Aceptación funcional, Auditoría, Decisión de cambio y operación Git autorizada por separado.

Aplicación de fases: Architect prepara Constitución, Spec, Clarificación y Plan; Developer ejecuta tests-first, implementación y Validación; el usuario realiza la Aceptación funcional y la Decisión de cambio; Auditor revisa después de la Validación y antes de cerrar el cambio.

Incorporar una funcionalidad nueva a una aplicación existente mediante un incremento pequeño, aprobado, probado y auditado.

## Entradas necesarias

- Descripción de la necesidad.
- Usuario o sistema que utilizará la funcionalidad.
- Resultado observable esperado.
- Repositorio y componentes afectados, si se conocen.
- Restricciones de alcance, tecnología, seguridad o compatibilidad.
- Criterios de aceptación, si ya existen.

Si falta información esencial, Architect debe preguntar antes de diseñar.

## Fase 1 — Análisis con Architect

Invocar el rol Architect mediante el adaptador y solicitar:

1. Análisis de la funcionalidad.
2. Revisión del código y arquitectura existentes.
3. Identificación de puntos de integración.
4. Evaluación de impacto y riesgos.
5. Alternativas técnicas.
6. Solución recomendada.
7. Tareas incrementales.
8. Pruebas necesarias.
9. Criterios de aceptación.

Architect no implementa cambios; tras aprobación explícita persiste el brief en modo `Ligera` o la documentación de su fase en `docs/requirements/` y `docs/planning/` en modo `Completa`, y deja el handoff `docs/handoff/architect-a-developer.md`.

## Fase 2 — Aprobación y persistencia

El usuario revisa el plan y lo aprueba, modifica o rechaza.

El flujo utiliza tres sesiones independientes, una por rol. Por defecto usa modo `Completa`; admite `Ligera` (brief `docs/planning/brief-<id>.md`) solo para incrementos pequeños sin impacto arquitectónico ni de seguridad. Tras la aprobación explícita, Architect persiste el brief en modo `Ligera` o el plan en `docs/planning/` utilizando `.agents/templates/plan.md` en modo `Completa`, y deja el handoff `docs/handoff/architect-a-developer.md`. Developer crea `docs/` y las subcarpetas necesarias si no existen, añade sus `README.md` y lee el handoff al iniciar su sesión. No iniciar Developer con un plan ambiguo o no aprobado.

## Fase 3 — Implementación con Developer

Invocar el rol Developer en una sesión nueva mediante el adaptador y aportar únicamente la información que no esté persistida en `docs/`; Developer lee primero el handoff y después el brief (modo `Ligera`) o el plan aprobado (modo `Completa`) desde disco.

Developer debe:

1. Confirmar objetivo, alcance y criterios de aceptación.
2. Inspeccionar el código relevante.
3. Confirmar que el brief (modo `Ligera`) o el plan aprobado (modo `Completa`) y el handoff están disponibles desde disco.
4. Implementar únicamente el incremento aprobado.
5. Añadir o actualizar pruebas apropiadas.
6. Ejecutar las comprobaciones disponibles.
7. Revisar diferencias y archivos afectados.
8. Dejar el handoff `docs/handoff/developer-a-auditor.md`.
9. Entregar el informe de implementación.

Debe detenerse ante cambios arquitectónicos, dependencias nuevas o ampliaciones de alcance no aprobadas.

## Fase 4 — Validación y aceptación funcional

Developer debe validar cada criterio de la Spec y entregar sus evidencias. El usuario debe aceptar funcionalmente el resultado antes de iniciar la auditoría.

## Fase 5 — Auditoría

Abrir una sesión nueva e invocar el rol Auditor & Mentor mediante el adaptador, aportando únicamente la información que no esté persistida en `docs/`. Auditor lee primero `docs/handoff/developer-a-auditor.md` si existe y después el brief (modo `Ligera`) o los artefactos aprobados (modo `Completa`) desde disco, aplica revisión `diff-first` y modo `Ligera` o `Completa` según el riesgo, persiste su informe en `docs/audits/` tras aprobación del usuario, muestra en el chat solo resumen breve, estado y enlace, y solicita el borrado de `docs/handoff/*`.

Auditor debe comprobar directamente:

- Cumplimiento de la funcionalidad.
- Adecuación al diseño existente.
- Casos positivos, negativos y límite.
- Manejo de errores y validación de entradas.
- Seguridad y exposición de datos.
- Calidad y mantenibilidad.
- Coherencia entre pruebas y requisitos.

## Quality gates

- **Crítica:** bloquea la aprobación.
- **Alta:** requiere corrección o excepción explícita.
- **Media:** requiere seguimiento o decisión documentada.
- **Baja:** puede registrarse como mejora.
- **Informativa:** observación sin bloqueo.

La funcionalidad se considera completada solo si cumple los criterios de aceptación y no existen incidencias críticas o altas sin resolver o excepción aprobada.

## Salida final

El ciclo debe dejar disponibles, como mínimo:

- Plan aprobado.
- Lista de tareas y requisitos relacionados.
- Cambios implementados.
- Pruebas y resultados.
- Informe de Developer.
- Informe de Auditor & Mentor.
- Incidencias abiertas y trabajo pendiente.

## Detención

Detener el ciclo y pedir decisión cuando:

- los requisitos sean ambiguos;
- el impacto sea mayor que el alcance aprobado;
- sea necesaria una modificación arquitectónica relevante;
- una dependencia o servicio externo no esté autorizado;
- una prueba no pueda ejecutarse y sea necesaria para la aceptación;
- Auditor detecte una incidencia crítica.
