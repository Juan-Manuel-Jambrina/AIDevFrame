# Spec: SPEC-OPENCODE-001

## Estado y aprobación

- Estado: `APPROVED`
- Constitución: `CONST-OPENCODE-001`
- Aprobado por: usuario

## Comportamiento esperado

AIDevFrame debe proporcionar una integración documental para utilizar OpenCode desde un proyecto abierto en VS Code, sin construir una extensión de VS Code y siguiendo el flujo SDD.

## Escenarios verificables

### SPEC-OPENCODE-001-01 — Architect

```text
Given un proyecto derivado que contiene AIDevFrame y el adaptador OpenCode
When el usuario selecciona el agente `architect` de OpenCode
Then debe preparar Constitución, Spec, Clarificación y Plan
And no debe modificar archivos ni ejecutar comandos
```

### SPEC-OPENCODE-001-02 — Developer

```text
Given una Constitución, Spec y Plan aprobados
When el usuario selecciona manualmente el agente `developer` de OpenCode
Then debe implementar únicamente el alcance aprobado
And debe definir y ejecutar tests o verificaciones antes de cerrar la implementación
And las operaciones sensibles deben quedar sujetas a la aprobación configurada
```

### SPEC-OPENCODE-001-03 — Auditor

```text
Given una implementación validada
When el usuario selecciona manualmente el agente `auditor` de OpenCode
Then debe revisar cambios, pruebas, evidencias y trazabilidad
And no debe modificar archivos ni ejecutar comandos
```

## Requisitos no funcionales

- El adaptador debe ser independiente de VS Code como extensión.
- Debe mantener la selección manual de roles.
- No debe introducir secretos, dependencias de aplicación ni un instalador.
- Debe documentar que los permisos efectivos dependen de la configuración de OpenCode.
- Debe ser compatible con la configuración de agentes Markdown soportada por la versión validada de OpenCode.

## Criterios de aceptación

- Existe `.opencode/agents/architect.md`.
- Existe `.opencode/agents/developer.md`.
- Existe `.opencode/agents/auditor.md`.
- Architect y Auditor deniegan edición, shell y subagentes mediante sus permisos.
- Developer solicita aprobación para edición y shell y no lanza subagentes automáticamente.
- El README raíz y el adaptador explican el uso desde VS Code sin extensión.
- El piloto real completa las tres fases con transición manual.
- El piloto demuestra tests-first y limpieza de artefactos.
- El adaptador queda clasificado como `LEVEL-3-VERIFIED` después de la auditoría.

## Clarificaciones relacionadas

- `CLAR-OPENCODE-001`
