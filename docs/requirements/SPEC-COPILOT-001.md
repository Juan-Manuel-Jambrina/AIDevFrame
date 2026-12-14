# Spec: SPEC-COPILOT-001

## Estado y aprobación

- Estado: `APPROVED`
- Constitución: `CONST-COPILOT-001`
- Aprobado por: usuario

## Comportamiento esperado

AIDevFrame debe proporcionar una integración documental para que un usuario pueda utilizar Copilot Chat en VS Code siguiendo el flujo SDD:

```text
Constitución → Spec → Clarificación → Plan → Tareas → Tests-first
→ Implementación → Validación → Aceptación funcional → Auditoría
→ Decisión de cambio
```

## Escenarios verificables

### SPEC-COPILOT-001-01 — Architect

```text
Given un proyecto derivado que contiene AIDevFrame
When el usuario selecciona el custom agent `AIDevFrame Architect` en Copilot Chat
Then Copilot debe preparar Constitución, Spec, Clarificación y Plan
And no debe modificar archivos durante esta fase
And, si los custom agents no están disponibles, puede utilizar el prompt de Architect como fallback documental
```

### SPEC-COPILOT-001-02 — Developer

```text
Given una Constitución, Spec y Plan aprobados
When el usuario selecciona el custom agent `AIDevFrame Developer` en Copilot Chat
Then Copilot debe implementar únicamente el alcance aprobado
And debe definir tests o verificaciones antes del código
And, si los custom agents no están disponibles, puede utilizar el prompt de Developer como fallback documental
```

### SPEC-COPILOT-001-03 — Auditor

```text
Given una implementación validada
When el usuario selecciona el custom agent `AIDevFrame Auditor & Mentor` en Copilot Chat
Then Auditor debe revisar Spec, cambios, pruebas, evidencias y trazabilidad
And no debe modificar archivos
And, si los custom agents no están disponibles, puede utilizar el prompt de Auditor como fallback documental
```

## Criterios de aceptación

- Existe una entrada documental específica para Copilot Chat.
- Existen prompts para Architect, Developer y Auditor.
- `AGENTS.md` es neutral respecto al proveedor.
- Las aprobaciones manuales están descritas.
- Las capacidades y limitaciones están documentadas.
- El piloto real se ha ejecutado en VS Code con Copilot Chat.
- Architect, Developer y Auditor completaron sus fases con transición manual.
- La auditoría del piloto tiene resultado `AUDIT_APPROVED` y observaciones no bloqueantes.
- El adaptador queda clasificado como `LEVEL-3-VERIFIED`.
