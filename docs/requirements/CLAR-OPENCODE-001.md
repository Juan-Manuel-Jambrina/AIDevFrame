# Clarificaciones: CLAR-OPENCODE-001

- Constitución: `CONST-OPENCODE-001`
- Spec: `SPEC-OPENCODE-001`
- Estado: `CLARIFIED`

## Decisiones

1. VS Code es el entorno donde se abre el proyecto y se utiliza la terminal integrada.
2. OpenCode es el agente que carga `AGENTS.md` y los agentes de `.opencode/agents/`.
3. No se construye una extensión real de VS Code.
4. No se añade instalador, API propia ni plugin de AIDevFrame.
5. La selección de roles sigue siendo manual dentro de OpenCode.
6. No se fija `default_agent` para evitar activar una fase implícitamente.
7. El adaptador inicial no requiere `opencode.jsonc`; los permisos se definen en los agentes Markdown.
8. El piloto utilizará una tarea pequeña y reversible desde VS Code.
9. La matriz interna de AIDevFrame no recibe filas por esta evolución.

## Impacto

OpenCode utilizará el núcleo común de AIDevFrame y una superficie propia de agentes, mientras que VS Code solo proporciona el workspace y la terminal desde la que se inicia OpenCode.
