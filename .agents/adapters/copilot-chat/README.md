# Adaptador documental: GitHub Copilot Chat en VS Code

## Estado

- Agente: GitHub Copilot Chat.
- Superficie: VS Code.
- Tipo: integración documental; no es una extensión de VS Code.
- Nivel: `LEVEL-3-VERIFIED`.
- Gemini y Claude: fuera del alcance de este adaptador. OpenCode dispone de un adaptador independiente.

## Entradas del adaptador

- `AGENTS.md`: reglas comunes del núcleo AIDevFrame.
- `.github/copilot-instructions.md`: instrucciones específicas de Copilot Chat.
- `.github/agents/architect.agent.md`: custom agent de Architect.
- `.github/agents/developer.agent.md`: custom agent de Developer.
- `.github/agents/auditor.agent.md`: custom agent de Auditor & Mentor.
- `.github/prompts/architect.prompt.md`: activación documental de Architect.
- `.github/prompts/developer.prompt.md`: activación documental de Developer.
- `.github/prompts/auditor.prompt.md`: activación documental de Auditor & Mentor.
- `.agents/roles/`: fuente detallada de responsabilidades.
- `.agents/workflows/`: procedimientos.
- `.agents/contracts/`: contratos de salida.

## Uso principal: custom agents

1. Abrir el proyecto derivado en VS Code.
2. Abrir Copilot Chat.
3. Seleccionar `AIDevFrame Architect` en el selector de agentes.
4. Proporcionar la necesidad.
5. Revisar y aprobar Constitución, Spec, Clarificaciones y Plan.
6. Abrir una sesión nueva, seleccionar manualmente `AIDevFrame Developer` y proporcionar únicamente la información no persistida; el handoff y los artefactos se leen desde `docs/`.
7. Revisar tests, implementación y validación.
8. Aprobar funcionalmente el resultado.
9. Abrir una sesión nueva, seleccionar manualmente `AIDevFrame Auditor & Mentor` y proporcionar únicamente la información no persistida.
10. Decidir el cambio después de una auditoría aprobada.
11. Autorizar Git separadamente.

## Fallback: prompts

Si la superficie de Copilot no muestra custom agents, utilizar los prompts de `.github/prompts/`.

## Capacidades y límites

- El flujo requiere tres sesiones independientes, una por rol, con transiciones manuales.
- Los custom agents declaran: Architect `[read, search, edit]`, Developer `[read, search, edit, execute]` y Auditor `[read, search, edit]`. Estas declaraciones no acotan `edit` a carpetas específicas y no garantizan aislamiento técnico.
- Los prompts no crean permisos ni aislamiento técnico.
- En la evidencia disponible de una sesión Developer previa, Copilot Chat permitió terminal/Git; no se verificó una ejecución equivalente para Architect o Auditor ni el aislamiento runtime entre roles.
- La configuración efectiva de VS Code/Copilot Chat no ha sido auditada mediante una matriz runtime independiente en esta sesión; el usuario debe conservarla como no verificada hasta aportar esa evidencia.
- No se puede asumir que Copilot ejecute comandos, modifique archivos o respete una frontera de rol solo por el frontmatter o el texto del agente.
- La continuidad entre agentes futuros depende de los artefactos persistentes, no del historial de Chat.

## Nivel de compatibilidad

Este adaptador alcanza Nivel 3 porque completó un piloto en VS Code con Copilot Chat y se revisaron sus evidencias.

## Evidencia del piloto

- Constitución, Spec, Clarificación y Plan persistidos.
- Developer creó los tests antes de la implementación.
- La ejecución inicial produjo el fallo esperado por ausencia del módulo.
- La ejecución final superó los cinco escenarios con `unittest`.
- Auditor revisó el cambio y produjo `AUDIT-001` con resultado `AUDIT_APPROVED` y observaciones no bloqueantes.
- Developer persistió la auditoría y actualizó la matriz del proyecto piloto.
- No quedaron `__pycache__`, `.pyc` ni `.pyo`.
- No se modificaron `.agents/` ni `.github/agents/` del proyecto piloto.

Limitación conocida: el piloto no tenía una baseline Git verificable.

La evidencia del piloto procede de sesiones revisadas por el usuario y no implica aislamiento técnico más allá de la configuración efectiva de Copilot Chat y VS Code.
