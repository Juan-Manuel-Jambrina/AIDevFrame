# Adaptador documental: Codex

## Estado

- Agente: Codex.
- Tipo: integración nativa mediante skills del repositorio.
- Entrada principal: `.agents/skills/`.

Codex comparte las reglas comunes de `AGENTS.md`, los roles, workflows, contratos, estándares y plantillas de AIDevFrame. Las skills de `.agents/skills/` activan el contexto específico de Architect, Developer y Auditor & Mentor.

## Uso

1. Abrir el repositorio correcto en Codex.
2. Confirmar la superficie utilizada, el adaptador cargado y el rol activo.
3. Invocar explícitamente la skill del rol correspondiente (`architect`, `developer` o `auditor-mentor`) en una sesión independiente por rol; no reutilices la conversación anterior.
4. Mantener las transiciones manuales entre roles.
5. Aplicar el workflow correspondiente y conservar los documentos aprobados cuando el proyecto lo requiera.

Ejemplos:

- `$architect` para preparar Constitución, Spec, Clarificación y Plan.
- `$developer` para implementar un Plan aprobado con tests-first.
- `$auditor-mentor` para revisar cambios y evidencias; puede persistir su informe en `docs/audits/` tras aprobación.

## Límites

- La activación de una skill no sustituye la aprobación del plan ni cambia automáticamente de fase.
- Las skills son instrucciones de comportamiento; no hay un manifiesto de permisos de roles en este adaptador y no garantizan aislamiento técnico ni permisos efectivos.
- Los permisos efectivos dependen de la configuración/sandbox de la instalación de Codex usada y no se verificaron en esta sesión: no debe afirmarse que una acción fue permitida o denegada sin evidencia runtime.
- Las restricciones de escritura por carpetas de `AGENTS.md` son procedimentales en Codex; el sandbox o el host debe aplicarlas por separado si se requiere aislamiento técnico.
- La aceptación funcional, la auditoría, la decisión de cambio y las operaciones Git son gates independientes.
- Si Codex no puede confirmar la superficie, el rol o el contexto cargado, debe declararlo antes de continuar.

La documentación común de los adaptadores se mantiene en `.agents/adapters/`; las skills permanecen en `.agents/skills/` porque esa es la ubicación de entrada de Codex dentro de este repositorio.
