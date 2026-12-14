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

Architect no implementa ni persiste cambios.

## Fase 2 — Aprobación y persistencia

El usuario revisa el plan y lo aprueba, modifica o rechaza.

El flujo normal utiliza la misma conversación. Después de la aprobación, Developer debe crear `docs/` y `docs/planning/` si no existen, añadir `docs/README.md` y el README descriptivo de `docs/planning/`, y persistir el plan utilizando `.agents/templates/plan.md` antes de implementar. No iniciar Developer con un plan ambiguo o no aprobado.

## Fase 3 — Implementación con Developer

Invocar el rol Developer mediante el adaptador y proporcionar el plan aprobado.

Developer debe:

1. Confirmar objetivo, alcance y criterios de aceptación.
2. Inspeccionar el código relevante.
3. Persistir el plan aprobado si el usuario solicita trazabilidad documental.
4. Implementar únicamente el incremento aprobado.
5. Añadir o actualizar pruebas apropiadas.
6. Ejecutar las comprobaciones disponibles.
7. Revisar diferencias y archivos afectados.
8. Entregar el informe de implementación.

Debe detenerse ante cambios arquitectónicos, dependencias nuevas o ampliaciones de alcance no aprobadas.

## Fase 4 — Validación y aceptación funcional

Developer debe validar cada criterio de la Spec y entregar sus evidencias. El usuario debe aceptar funcionalmente el resultado antes de iniciar la auditoría.

## Fase 5 — Auditoría

Invocar el rol Auditor & Mentor mediante el adaptador y proporcionar el requisito, el plan, los cambios y las evidencias.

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
