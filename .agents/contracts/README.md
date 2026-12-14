# Contratos de comunicación

Estos contratos definen la información mínima que debe intercambiarse entre las fases del framework. No crean coordinación automática ni sustituyen la aprobación humana.

## Reglas comunes

- Identificar objetivo, alcance, estado y responsable.
- Separar hechos verificados, supuestos, decisiones, evidencias y limitaciones.
- Relacionar cada salida con requisitos y criterios de aceptación.
- Separar aceptación funcional, decisión de cambio y operación Git.
- No declarar completada una fase sin indicar sus evidencias.
- Si falta información esencial, detenerse y solicitarla.

## Contratos

- [Architect → usuario](architect-output.md)
- [Usuario → Developer](developer-input.md)
- [Developer → Auditor](developer-output.md)
- [Auditor → usuario y Developer](audit-output.md)

## Estados permitidos

`DRAFT` → `PENDING_APPROVAL` → `APPROVED` → `IN_PROGRESS` → `READY_FOR_AUDIT` → `VALIDATED` → `FUNCTIONALLY_ACCEPTED` → `AUDIT_APPROVED` o `CHANGES_REQUESTED` → `CHANGE_APPROVED` o `CHANGE_DEFERRED`.

Un cambio en estado debe estar respaldado por una decisión o evidencia.
