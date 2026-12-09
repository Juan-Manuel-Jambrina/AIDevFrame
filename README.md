# AIDevFrame

## Índice

### Roles

- [Architect](.agents/roles/architect.md)
- [Developer](.agents/roles/developer.md)
- [Auditor & Mentor](.agents/roles/auditor-mentor.md)

### Workflows

- [Basic Cycle](.agents/workflows/basic-cycle.md)
- [New Project](.agents/workflows/new-project.md)
- [New Feature](.agents/workflows/new-feature.md)
- [Bug Fix](.agents/workflows/bug-fix.md)
- [Refactoring](.agents/workflows/refactoring.md)
- [Git y GitHub](.agents/workflows/git-github.md)

### Contratos

- [Contratos](.agents/contracts/README.md)
- [Architect Output](.agents/contracts/architect-output.md)
- [Developer Input](.agents/contracts/developer-input.md)
- [Developer Output](.agents/contracts/developer-output.md)
- [Audit Output](.agents/contracts/audit-output.md)

### Estándares

- [Architecture](.agents/standards/architecture.md)
- [Coding](.agents/standards/coding.md)
- [Testing](.agents/standards/testing.md)
- [Security](.agents/standards/security.md)
- [Documentation](.agents/standards/documentation.md)
- [Version Control](.agents/standards/version-control.md)

### Perfiles tecnológicos

- [Python](.agents/profiles/python.md)
- [HTML](.agents/profiles/html.md)
- [JavaScript](.agents/profiles/javascript.md)

AIDevFrame es un marco reutilizable de ingeniería de software asistida por agentes. Organiza el desarrollo en ciclos incrementales, trazables y controlados, desde el análisis de requisitos hasta la implementación, las pruebas, la auditoría y el aprendizaje.

## Roles

El framework utiliza tres roles seleccionados manualmente:

- **Architect Agent:** analiza requisitos, arquitectura, alternativas, riesgos y planificación.
- **Developer Agent:** implementa el trabajo aprobado, ejecuta verificaciones y documenta evidencias.
- **Auditor & Mentor Agent:** revisa directamente el resultado, detecta problemas y explica los conceptos relevantes.

Las instrucciones completas están en:

- [Architect](.agents/roles/architect.md)
- [Developer](.agents/roles/developer.md)
- [Auditor & Mentor](.agents/roles/auditor-mentor.md)

## Inicio rápido

En una conversación de Codex, activa la skill correspondiente:

```text
$architect
```

```text
$developer
```

```text
$auditor-mentor
```

Las skills reducen la repetición de instrucciones, pero no crean permisos técnicos independientes ni transfieren automáticamente el historial entre conversaciones.

## Flujo recomendado

1. Architect analiza la necesidad y prepara un plan.
2. El usuario revisa y aprueba el plan.
3. El usuario invoca explícitamente `$developer`.
4. Developer implementa únicamente el alcance aprobado.
5. Developer ejecuta las pruebas adecuadas y entrega evidencias.
6. El usuario invoca explícitamente `$auditor-mentor`.
7. Auditor & Mentor revisa directamente el código y los resultados.
8. El usuario aprueba el resultado o solicita correcciones.

La aprobación del plan no activa Developer automáticamente y la finalización de Developer no activa Auditor automáticamente.

El procedimiento completo está en [basic-cycle.md](.agents/workflows/basic-cycle.md).

## Transferencia del plan

Cuando se utilizan conversaciones separadas, el plan aprobado debe copiarse en la conversación de Developer. Puede utilizarse la plantilla [plan-handoff.md](.agents/templates/plan-handoff.md).

También puede utilizarse el modo continuo: invocar `$developer` en la misma conversación después de aprobar el plan de Architect. Este modo es más cómodo, pero comparte el historial y ofrece una separación de roles menos estricta.

## Workflow disponible

El primer procedimiento implementado es [New Feature](.agents/workflows/new-feature.md), destinado a incorporar una funcionalidad pequeña a una aplicación existente.

## Workflows y perfiles

Los workflows disponibles son:

- [New Project](.agents/workflows/new-project.md)
- [New Feature](.agents/workflows/new-feature.md)
- [Bug Fix](.agents/workflows/bug-fix.md)
- [Refactoring](.agents/workflows/refactoring.md)

Los perfiles tecnológicos iniciales son:

- [Python](.agents/profiles/python.md)
- [HTML](.agents/profiles/html.md)
- [JavaScript](.agents/profiles/javascript.md)

Los workflows describen el procedimiento y los perfiles adaptan las decisiones al ecosistema técnico. No se debe aplicar un perfil si la tecnología no corresponde al proyecto.

## Contratos

Los contratos de comunicación están en [.agents/contracts](.agents/contracts/README.md). Definen las entradas y salidas mínimas de Architect, Developer y Auditor & Mentor, así como los estados del ciclo.

## Reglas persistentes

[AGENTS.md](AGENTS.md) contiene las reglas generales del framework: alcance de cada rol, quality gates, trazabilidad, seguridad, comunicación y limitaciones conocidas.

## Permisos y limitaciones

Architect y Auditor & Mentor son roles procedimentales de solo lectura. Developer es el único rol autorizado por el framework para modificar archivos y ejecutar comandos.

La extensión de Codex puede no ofrecer aislamiento técnico independiente por rol. Por ello:

- Mantén el modo de aprobación en **Solicitar aprobación**.
- Usa conversaciones separadas para tareas importantes.
- Rechaza operaciones de escritura iniciadas desde Architect o Auditor.
- No consideres el texto del agente como evidencia suficiente de que una acción se ejecutó.

## Trazabilidad

Cada incremento debe conservar, cuando sea aplicable, la relación:

`Requisito → Plan aprobado → Tarea → Cambio → Prueba → Evidencia → Auditoría`

El desarrollo es incremental. Los cuatro workflows iniciales están disponibles y deben validarse progresivamente mediante proyectos piloto.
