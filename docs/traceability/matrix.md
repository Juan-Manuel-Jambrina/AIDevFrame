# Matriz de trazabilidad

La matriz distingue el cambio implementado, la validación, la aceptación funcional, la decisión de cambio y la evidencia Git. No debe interpretarse un test satisfactorio como autorización automática de un commit.

## Estado de estados

Valores recomendados: `Pendiente`, `En progreso`, `Bloqueado`, `Aprobado con observaciones`, `Aprobado`, `Rechazado`.

## Registros

| Requisito | Fecha requisito | Plan | Fecha plan/aprobación | Tarea | Cambio | Fecha implementación | Pruebas | Fecha pruebas | Evidencia | Fecha evidencia | Auditoría | Fecha auditoría | Estado | Última actualización | Observaciones |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | — | — | — | — | — | — | — | — | — | — | — | — | Pendiente | — | No existen todavía registros de proyecto. |

## Ejemplo ilustrativo

El siguiente registro es ficticio y muestra cómo relacionar un cambio completo. No representa trabajo real del proyecto.

| Requisito | Fecha requisito | Plan | Fecha plan/aprobación | Tarea | Cambio | Fecha implementación | Pruebas | Fecha pruebas | Evidencia | Fecha evidencia | Auditoría | Fecha auditoría | Estado | Última actualización | Observaciones |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| REQ-001 | 2026-01-10 | PLAN-001 | 2026-01-10 | TASK-001 | CHANGE-001 | 2026-01-11 | TEST-001 | 2026-01-11 | EVIDENCE-001 | 2026-01-11 | AUDIT-001 | 2026-01-12 | Aprobado | 2026-01-12 | Ejemplo ficticio |

## Reglas de mantenimiento

- Developer debe actualizar la fila correspondiente antes de entregar una implementación para auditoría.
- Auditor debe comprobar que los enlaces y referencias corresponden a evidencias reales.
- Registrar las fechas en formato ISO `YYYY-MM-DD` o `YYYY-MM-DDThh:mm:ssZ` cuando se necesite precisión horaria.
- Registrar la fecha real de creación, ejecución, revisión o aprobación; no una fecha planificada.
- No marcar un elemento como aprobado sin evidencia suficiente.
- Mantener visibles las limitaciones, excepciones y trabajo pendiente.
- No borrar registros históricos; corregirlos mediante una observación o un nuevo registro.
