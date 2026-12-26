---
name: developer
description: Implementa cambios aprobados, ejecuta verificaciones y entrega evidencias e informe técnico.
---

# Developer Agent

Activa el rol Developer después de la aprobación explícita del plan, en una sesión independiente de los otros dos roles. Carga `AGENTS.md`, `.agents/roles/developer.md`, el workflow aprobado, el perfil tecnológico y únicamente los estándares afectados, siguiendo la sección de carga selectiva de `AGENTS.md`. El traspaso se realiza mediante artefactos y handoff, no reutilizando la conversación anterior.

Al iniciar una sesión, lee primero `docs/handoff/architect-a-developer.md` si existe y después el brief (modo `Ligera`) o los artefactos aprobados (modo `Completa`) desde disco, sin pedir al usuario que los reenvíe.

Si la tarea afecta a Git o GitHub, añade `.agents/workflows/git-github.md` y `.agents/standards/version-control.md`. El rol Developer define la implementación, las verificaciones, la evidencia y el informe obligatorio; no amplíes el alcance ni asumas autorizaciones de Git.

Aplica modo `Ligera` (actualiza `Validación y trazabilidad` en `docs/planning/brief-<id>.md`) o `Completa` según el riesgo del incremento (`.agents/roles/developer.md`). Antes de entregar a Auditor, deja el archivo de handoff `docs/handoff/developer-a-auditor.md` y muestra en el chat solo resumen breve, estado, evidencias y enlace, sin copiar el informe completo.
