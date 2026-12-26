# AIDevFrame en GitHub Copilot Chat para VS Code

Este repositorio utiliza AIDevFrame como metodología SDD para proyectos derivados.

## Instrucciones comunes

- Usa `AGENTS.md` como fuente común de reglas del repositorio.
- Carga únicamente el rol, workflow, perfil y estándares necesarios para la tarea.
- Mantén las transiciones entre Architect, Developer y Auditor & Mentor manuales, en tres sesiones independientes, una por rol.
- No confundas instrucciones procedimentales con permisos técnicos: respeta la configuración efectiva de Copilot Chat y VS Code.
- Conserva Constitución, Spec, Clarificaciones, Plan, pruebas, validación y evidencias en los artefactos aprobados.
- Sigue las reglas de handoff entre roles y persistencia condicionada en `docs/` definidas en `AGENTS.md`.

## Custom agents y prompts de roles

En Copilot Chat, selecciona preferentemente los custom agents del selector:

- `AIDevFrame Architect`
- `AIDevFrame Developer`
- `AIDevFrame Auditor & Mentor`

Están definidos en `.github/agents/`. La selección es manual y no activa automáticamente la siguiente fase.

Los prompts de `.github/prompts/` son un fallback documental para superficies que no soporten custom agents:

- `architect.prompt.md`
- `developer.prompt.md`
- `auditor.prompt.md`

Antes de implementar, debe existir una Constitución, una Spec aclarada y un Plan aprobado por el usuario.
