# Adaptador documental: OpenCode desde VS Code

## Estado

- Agente: OpenCode.
- Entorno de trabajo: VS Code.
- Tipo: integración documental; no es una extensión de VS Code.
- Nivel: `LEVEL-3-VERIFIED`.
- Gemini y Claude: fuera del alcance de este adaptador.

VS Code proporciona el workspace y la terminal integrada. OpenCode carga la configuración del proyecto y ejecuta los agentes; no se añade una extensión, instalador ni API propia de AIDevFrame.

## Entradas del adaptador

- `AGENTS.md`: reglas comunes del núcleo AIDevFrame.
- `.opencode/agents/architect.md`: agente Architect.
- `.opencode/agents/developer.md`: agente Developer.
- `.opencode/agents/auditor.md`: agente Auditor & Mentor.
- `.agents/roles/`: fuente detallada de responsabilidades.
- `.agents/workflows/`: procedimientos.
- `.agents/contracts/`: contratos de salida.

## Uso desde VS Code

1. Abrir el proyecto derivado en VS Code.
2. Abrir la terminal integrada.
3. Iniciar OpenCode desde la raíz del proyecto.
4. Abrir el selector de agentes de OpenCode y seleccionar manualmente el agente primario `architect` (normalmente mediante `Tab`/`Shift+Tab` o el comando `/agents`, según la versión).
5. Confirmar en la interfaz que el agente seleccionado es `architect` antes de enviar el prompt. Activar la skill `architect` o escribir "actúa como Architect" no selecciona este agente ni aplica sus permisos.
6. Revisar y aprobar Constitución, Spec, Clarificaciones y Plan.
7. Abrir una sesión nueva, seleccionar manualmente `developer` y proporcionar únicamente la información no persistida.
8. Revisar tests, implementación y validación.
9. Aprobar funcionalmente el resultado antes de iniciar la auditoría.
10. Abrir una sesión nueva, seleccionar manualmente `auditor` y proporcionar únicamente la información no persistida.
11. Tomar la decisión de cambio después de una auditoría aprobada.
12. Autorizar Git por separado.

La selección se realiza en OpenCode, no en el selector de agentes de VS Code. Cada rol se ejecuta en una sesión independiente; no se reutiliza la conversación anterior.

La etiqueta textual del modelo o una respuesta que diga "Architect" no constituye evidencia de que el agente `architect` esté seleccionado.

En el piloto de validación, si `architect` o `auditor` muestran o utilizan una herramienta de shell, se debe detener la sesión y registrar una discrepancia de permisos; no continuar con Developer.

## Capacidades y límites

- Las transiciones entre roles son manuales.
- Los archivos `.opencode/agents/*.md` declaran estos permisos: Architect y Auditor tienen `edit: ask`, `shell: deny` y `subagent: deny`; Developer tiene `edit: ask`, `shell: ask` y `subagent: deny`. Los permisos aplican a recursos `*`; no están acotados por carpetas de `docs/`.
- La restricción procedimental por carpetas de [AGENTS.md](../../AGENTS.md) no es una frontera técnica de estos permisos Markdown.
- La configuración efectiva instalada no ha sido verificada en esta sesión. Debe confirmarse en la versión de OpenCode utilizada antes de afirmar aislamiento o que una acción fue denegada.
- No se fija `default_agent` para evitar activar una fase implícitamente.
- Estos permisos declarados no sustituyen la configuración efectiva de OpenCode.
- La continuidad entre agentes depende de los artefactos persistentes, no del historial de sesión.
- La sintaxis y los permisos deben validarse con la versión instalada de OpenCode.

## Fallback

Si una versión de OpenCode no descubre los agentes Markdown, utilizar `AGENTS.md` como instrucción común y aplicar el rol mediante una conversación explícita, sin asumir que el nombre del archivo crea un agente o una frontera técnica.

## Evidencia del piloto

El piloto aislado desde VS Code se completó y fue validado con resultado `AUDIT_APPROVED`.

- OpenCode descubrió `AGENTS.md` y los tres agentes Markdown.
- La selección de `architect`, `developer` y `auditor` se realizó manualmente.
- Architect y Auditor trabajaron en modo de solo lectura (evidencia histórica del piloto; la configuración vigente está descrita en «Capacidades y límites»); Developer ejecutó la implementación autorizada.
- Se demostró tests-first: línea base roja, implementación y cinco pruebas finales superadas.
- Se limpiaron `__pycache__`, `*.pyc` y `*.pyo` del piloto.
- La auditoría, la aceptación funcional y la decisión de cambio quedaron aprobadas como gates separados.
- No se realizó ninguna operación Git como parte del piloto.

La evidencia procede de las sesiones del piloto revisadas por el usuario. No se añade una fila a `docs/traceability/matrix.md` porque se trata de una evolución interna de AIDevFrame.
