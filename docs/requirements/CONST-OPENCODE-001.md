# Constitución: CONST-OPENCODE-001

## Estado y aprobación

- Estado: `APPROVED`
- Tipo: evolución interna de AIDevFrame
- Rama: `feature/opencode-adapter`
- Aprobado por: usuario

## Objetivo

Añadir un adaptador documental para utilizar AIDevFrame con OpenCode desde un proyecto abierto en VS Code, manteniendo el flujo SDD y la transición manual entre Architect, Developer y Auditor & Mentor.

## Alcance incluido

- VS Code como entorno de trabajo.
- OpenCode como agente externo del proyecto.
- `AGENTS.md` como instrucción común.
- Agentes Markdown en `.opencode/agents/`.
- Adaptador documental y guía de uso.
- Piloto aislado ejecutado desde VS Code.

## Alcance excluido

- Extensión real de VS Code.
- Instalador.
- Integración mediante API o plugin propio.
- Configuración obligatoria de `opencode.jsonc`.
- Automatización de transiciones entre roles.
- Gemini y Claude.

## Restricciones

- La selección de Architect, Developer y Auditor la realiza manualmente OpenCode.
- VS Code proporciona el workspace y la terminal integrada, no la integración del agente.
- Las instrucciones no constituyen una frontera técnica de seguridad.
- La evolución interna de AIDevFrame no se registra como fila de proyecto en su matriz.

## Definición de terminado

- Agentes OpenCode creados con permisos coherentes con cada rol.
- Adaptador y README actualizados.
- Constitución, Spec, Clarificación y Plan persistidos.
- Verificaciones estructurales satisfactorias.
- Piloto completado desde VS Code con OpenCode.
- Auditoría final aprobada.
