# Procedimiento básico de AIDevFrame

## Propósito

Definir cómo utilizar Architect, Developer y Auditor & Mentor en Codex sin coordinación automática ni selección visual de agentes.

## Preparación

1. Trabajar desde la raíz del repositorio.
2. Confirmar que `AGENTS.md` está disponible.
3. Confirmar que las skills del proyecto aparecen con `/skills`.
4. Mantener el modo de permisos de Codex en **Solicitar aprobación**.
5. Usar una conversación separada para cada rol cuando se requiera una frontera operativa clara.

## Selección del rol

Invocar explícitamente una skill al inicio de la conversación:

- `$architect` para análisis y planificación.
- `$developer` para implementación y verificación.
- `$auditor-mentor` para revisión y aprendizaje.

La invocación de una skill reduce la repetición de instrucciones, pero no crea permisos técnicos independientes ni garantiza aislamiento del rol.

La invocación explícita es obligatoria para cambiar de fase. La aprobación de un plan no activa Developer automáticamente y la finalización de una implementación no activa Auditor automáticamente.

## Transferencia entre conversaciones

Las skills no comparten automáticamente el historial de conversaciones. El plan debe transferirse de una de estas dos maneras:

### Modo aislado

1. Architect genera el plan.
2. El usuario revisa y aprueba el plan.
3. El usuario copia el contenido aprobado en una nueva conversación con `$developer`.
4. Si se desea persistencia, Developer guarda el plan usando `.agents/templates/plan-handoff.md` en una ubicación de documentación aprobada.

### Modo continuo

1. Architect genera el plan.
2. El usuario lo aprueba.
3. En la misma conversación se invoca `$developer` y se indica que debe implementar el plan anterior.

El modo continuo es más cómodo, pero comparte el historial y ofrece una separación de roles menos estricta. El modo aislado es preferible para cambios importantes o sensibles.

No debe suponerse que invocar una skill en una conversación nueva transmite el resultado de otra conversación.

## Ciclo normal

### Fase 1 — Análisis

Iniciar una conversación con `$architect` y proporcionar la necesidad concreta.

Architect debe analizar el repositorio, identificar requisitos y entregar un plan. No debe modificar archivos ni ejecutar comandos.

### Fase 2 — Aprobación

El usuario revisa el plan y responde con una de estas decisiones:

- **Aprobado:** Developer puede implementar el alcance indicado.
- **Modificar:** Architect debe ajustar el plan.
- **Alternativas:** Architect debe comparar otras soluciones.
- **Rechazado:** el ciclo termina o se redefine la necesidad.

No iniciar Developer con un plan no aprobado.

### Fase 3 — Implementación

Después de la aprobación, el usuario debe iniciar o cambiar explícitamente a una conversación con `$developer` y proporcionar:

- plan aprobado;
- alcance de la tarea;
- criterios de aceptación;
- restricciones relevantes;
- información adicional que Architect no haya podido persistir.

Developer debe implementar únicamente el incremento aprobado, ejecutar las verificaciones adecuadas y producir su informe.

Si el plan no se ha persistido, la copia del plan aprobado en el mensaje de Developer constituye el contexto de entrada de esta fase.

### Fase 4 — Auditoría

Después del informe de Developer, el usuario debe iniciar o cambiar explícitamente a una conversación con `$auditor-mentor` y proporcionar:

- requisito original;
- plan aprobado;
- informe de Developer;
- archivos o cambios relevantes;
- resultados y evidencias de pruebas.

Auditor debe revisar directamente el repositorio y no limitarse al informe de Developer.

### Fase 5 — Resolución

- Si el resultado es **aprobado**, el usuario decide si continúa con la siguiente tarea.
- Si hay observaciones bajas o informativas, pueden registrarse como trabajo pendiente.
- Si hay incidencias medias, altas o críticas, Developer debe corregir según la decisión del usuario.
- Para corregirlas, el usuario debe volver a invocar explícitamente `$developer`.
- Tras una corrección relevante, Auditor debe repetir la revisión.

## Artefactos recomendados

Cuando el proyecto crezca, guardar mediante Developer los documentos aprobados en ubicaciones como:

- `docs/requirements/` — requisitos y criterios de aceptación.
- `docs/planning/` — planes aprobados.
- `docs/architecture/` — arquitectura y ADR.
- `docs/audits/` — auditorías.
- `docs/learning/` — lecciones y conceptos relevantes.

No crear estos directorios hasta que el proyecto piloto lo justifique.

## Contrato mínimo entre fases

Cada transición debe conservar esta trazabilidad:

`Requisito → Plan aprobado → Tarea → Cambio → Prueba → Evidencia → Auditoría`

Si falta un elemento, debe declararse como limitación y no darse por verificado.

## Detención obligatoria

El agente debe detenerse y pedir decisión del usuario cuando:

- falte información esencial;
- el alcance no esté aprobado;
- sea necesario cambiar la arquitectura;
- se necesite una dependencia nueva no autorizada;
- aparezca una incidencia crítica;
- una operación exceda los permisos o el objetivo de la sesión;
- no pueda verificarse una afirmación relevante.

## Primera prueba del procedimiento

Usar una tarea pequeña y reversible. El objetivo de la prueba es validar el flujo, no construir todavía todo el framework:

1. `$architect` prepara un plan.
2. El usuario lo aprueba.
3. `$developer` implementa un incremento pequeño.
4. `$auditor-mentor` revisa el resultado.
5. El usuario evalúa la utilidad del ciclo y ajusta las instrucciones.
