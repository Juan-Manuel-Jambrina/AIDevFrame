# Trazabilidad

Esta carpeta contiene la matriz persistente que relaciona Constitución, Spec, clarificaciones, requisitos, planes, tareas, cambios, pruebas, validación, aceptación, evidencias y auditorías.

La matriz está destinada a proyectos derivados que utilizan AIDevFrame. Las evoluciones internas del propio framework no se registran como filas de proyecto en esta matriz, salvo decisión explícita.

## Ubicaciones documentales

- Requisitos: `docs/requirements/`
- Planes aprobados: `docs/planning/`
- Informes de implementación: `docs/implementation/`
- Informes de auditoría: `docs/audits/`
- Decisiones arquitectónicas: `docs/decisions/`
- Aprendizaje: `docs/learning/`
- Matriz: `docs/traceability/`
- Versión y actualización del framework: `docs/framework-version.md`

Architect y Auditor generan sus resultados en la conversación, pero no los persisten directamente cuando el rol está configurado como solo lectura. Developer debe guardar los documentos aprobados utilizando las plantillas de `.agents/templates/`.

## Uso

La cadena SDD recomendada es: `Constitución → Spec → Clarificación → Plan → Tarea → Test → Cambio implementado → Validación → Aceptación funcional → Auditoría → Decisión de cambio → Evidencia Git`.

1. Architect propone los identificadores y relaciones iniciales.
2. El usuario aprueba el plan.
3. Developer actualiza la matriz durante la implementación del proyecto derivado.
4. Auditor verifica la coherencia de las relaciones y evidencias.
5. El usuario aprueba el resultado final o acepta las excepciones.

La matriz es semiautomática: los agentes pueden mantenerla, pero las decisiones y aprobaciones relevantes siguen requiriendo intervención humana.

## Cuándo actualizarla

Actualizarla para:

- nuevas funcionalidades;
- errores relevantes;
- decisiones arquitectónicas;
- cambios de seguridad;
- refactorizaciones no triviales;
- cambios con impacto en varios componentes.

Para cambios menores sin impacto funcional puede utilizarse:

`Trazabilidad simplificada: cambio menor sin impacto funcional.`

## Identificadores

Usar identificadores únicos dentro del proyecto:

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

## Fuente de verdad

La matriz no sustituye al código, las pruebas, los commits ni los informes. Registra sus relaciones y apunta a las evidencias disponibles.

Las fechas deben registrar cuándo ocurrió realmente cada evento: creación o aprobación de la Constitución, Spec, clarificaciones, requisito y plan; implementación; ejecución de tests; validación; aceptación; generación de evidencias; auditoría y decisión final. Usar `YYYY-MM-DD` o `YYYY-MM-DDThh:mm:ssZ`.

Si una relación no puede comprobarse, debe marcarse como pendiente o no verificada.
