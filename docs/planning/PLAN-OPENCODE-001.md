# Plan de implementación: PLAN-OPENCODE-001

## Estado y aprobación

- Estado: `COMPLETED`
- Constitución: `CONST-OPENCODE-001`
- Spec: `SPEC-OPENCODE-001`
- Clarificación: `CLAR-OPENCODE-001`
- Rama: `feature/opencode-adapter`
- Tipo de trabajo: `New Feature`

## Objetivo

Crear un adaptador documental de AIDevFrame para utilizar OpenCode desde VS Code sin desarrollar una extensión de VS Code.

## Tareas

| ID | Tarea | Verificación |
|---|---|---|
| TASK-001 | Persistir los artefactos SDD aprobados. | Constitución, Spec, Clarificación y Plan coherentes. |
| TASK-002 | Crear `.opencode/agents/architect.md`, `developer.md` y `auditor.md`. | Frontmatter, instrucciones y permisos correctos. |
| TASK-003 | Crear `.agents/adapters/opencode/README.md`. | Uso desde VS Code, selección manual, límites y fallback documentados. |
| TASK-004 | Actualizar README raíz y el adaptador Copilot. | OpenCode aparece como adaptador separado y no como parte del adaptador Copilot. |
| TASK-005 | Ejecutar verificaciones estructurales antes del piloto. | Archivos, enlaces, IDs, permisos y referencias comprobados. |
| TASK-006 | Preparar y ejecutar el piloto aislado desde VS Code. | OpenCode descubre `AGENTS.md` y los tres agentes. |
| TASK-007 | Validar tests-first con una función reversible. | Fallo inicial, implementación y pruebas finales evidenciadas. |
| TASK-008 | Limpiar artefactos y revisar trazabilidad. | Sin caches ni artefactos generados. |
| TASK-009 | Realizar auditoría final. | Resultado `AUDIT_APPROVED` o `CHANGES_REQUESTED`. |

## Estrategia de pruebas

- Verificación estructural de agentes y frontmatter.
- Verificación de permisos efectivos en el piloto.
- Prueba manual de transición Architect → Developer → Auditor.
- Prueba tests-first con casos positivos, negativos y límite.
- Revisión de enlaces y referencias documentales.

## Riesgos

- Cambios de sintaxis o permisos entre versiones de OpenCode.
- Configuración global del usuario que altere los permisos del proyecto.
- Diferencia entre el comportamiento del agente y las instrucciones documentales.
- Ausencia de OpenCode instalado en el entorno de validación.

## Evidencias previstas

- Resultado de las verificaciones estructurales.
- Conversaciones o capturas del piloto cuando estén disponibles.
- Resultado de tests iniciales y finales.
- Estado final de archivos y artefactos.
- Informe de Auditoría.

## Trazabilidad inicial

| Requisito | Plan | Tarea | Prueba prevista |
|---|---|---|---|
| SPEC-OPENCODE-001 | PLAN-OPENCODE-001 | TASK-002 a TASK-004 | TEST-OPENCODE-001 |
| SPEC-OPENCODE-001 | PLAN-OPENCODE-001 | TASK-006 y TASK-007 | EVIDENCE-OPENCODE-001 |

## Decisión de aprobación

- Decisión: aprobada por el usuario.
- Observaciones: integración documental desde VS Code, sin extensión.

## Resultado final

- Tareas `TASK-001` a `TASK-009`: completadas.
- El piloto aislado se completó desde VS Code con OpenCode y transiciones manuales entre los tres roles.
- Tests-first validado con fallo inicial, implementación y cinco pruebas finales superadas.
- Limpieza de artefactos completada.
- Auditoría final: `AUDIT_APPROVED`.
- Aceptación funcional: `ACEPTADA`.
- Decisión de cambio: `APROBADA`.
- No se realizó commit ni push; cualquier operación Git requiere autorización independiente.
- La evolución interna no añade filas a `docs/traceability/matrix.md`.
