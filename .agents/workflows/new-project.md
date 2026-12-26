# Workflow: New Project

## Objetivo

Este workflow aplica el flujo SDD común de `basic-cycle.md`. La Constitución y la Spec inicial son independientes y deben aprobarse antes del primer incremento.

Aplicación de fases: la Constitución establece la visión y límites del proyecto; la Spec inicial define el primer incremento verificable; Clarificación precede al diseño; cada incremento posterior repite el ciclo completo, incluyendo tests-first, Validación, Aceptación funcional, Auditoría y Decisión de cambio.

Crear la base de un proyecto nuevo de forma incremental, justificando las decisiones técnicas y evitando construir más estructura o funcionalidad de la necesaria.

## Entradas necesarias

- Problema o necesidad que debe resolver el proyecto.
- Usuarios y resultados esperados.
- Requisitos funcionales iniciales.
- Requisitos no funcionales relevantes.
- Restricciones de tecnología, plataforma, presupuesto o cumplimiento.
- Integraciones previstas.
- Riesgos conocidos y horizonte de evolución.

Si faltan datos esenciales, Architect debe preguntar antes de seleccionar tecnologías o diseñar la arquitectura.

## Fase 1 — Descubrimiento con Architect

Invocar el rol Architect mediante el adaptador y solicitar:

1. Objetivo y alcance inicial.
2. Usuarios, casos de uso y criterios de éxito.
3. Requisitos funcionales y no funcionales.
4. Restricciones, supuestos y riesgos.
5. Evaluación de tecnologías y alternativas.
6. Arquitectura inicial y límites del sistema.
7. Estructura inicial del proyecto.
8. Estrategia de configuración y dependencias.
9. Estrategia de testing y calidad.
10. Primer incremento implementable.
11. Criterios de aceptación.

La arquitectura debe ser proporcional al alcance y no imponer el mismo patrón a todos los lenguajes o frameworks.

## Fase 2 — Aprobación y persistencia

El usuario revisa y aprueba el alcance, la tecnología, la arquitectura y el primer incremento.

Este workflow usa modo `Completa` de forma obligatoria por crear una base desde cero; no aplica el brief resumido. Tras la aprobación explícita, Architect persiste la Constitución y la Spec en `docs/requirements/` y el plan en `docs/planning/` utilizando `.agents/templates/plan.md`, y deja el handoff `docs/handoff/architect-a-developer.md`. Developer crea `docs/` y las subcarpetas necesarias si no existen, añade sus `README.md` y lee el handoff al iniciar su sesión.

No iniciar una implementación completa sin dividir el proyecto en incrementos revisables.

## Fase 3 — Fundación del proyecto con Developer

Invocar el rol Developer en una sesión nueva mediante el adaptador y aportar únicamente la información que no esté persistida en `docs/`; Developer lee primero el handoff y después el plan aprobado desde disco.

Developer debe:

1. Crear únicamente la estructura inicial aprobada.
2. Configurar el entorno mínimo necesario.
3. Añadir solo dependencias justificadas.
4. Configurar formato, linting y testing cuando aporten valor.
5. Crear una primera prueba o incremento vertical verificable.
6. Ejecutar las comprobaciones disponibles.
7. Documentar comandos, versiones y resultados.
8. Entregar el informe de implementación.

No añadir infraestructura, abstracciones o automatización futura sin necesidad demostrada.

## Fase 4 — Auditoría de la base

Developer deja el handoff `docs/handoff/developer-a-auditor.md` antes de entregar el resultado. Abrir una sesión nueva e invocar el rol Auditor & Mentor mediante el adaptador, aportando únicamente la información que no esté persistida en `docs/`.

Auditor lee primero el handoff si existe y después los artefactos aprobados desde disco, aplica revisión `diff-first` y modo `Completa` por tratarse de una base nueva, y revisa directamente:

- adecuación de la arquitectura al problema;
- coherencia de la estructura;
- necesidad y seguridad de las dependencias;
- configuración de secretos y entornos;
- calidad de las pruebas iniciales;
- mantenibilidad y posibilidad de evolución;
- ausencia de sobreingeniería.

Tras la aprobación del usuario, persiste su informe en `docs/audits/`, muestra en el chat solo resumen breve, estado y enlace, y solicita el borrado de `docs/handoff/*`.

## Fase 5 — Evolución incremental

Después de aprobar la fundación, cada nueva funcionalidad debe seguir el workflow `New Feature`.

No continuar automáticamente con todas las funcionalidades previstas. El usuario debe aprobar cada incremento o grupo pequeño de incrementos.

## Quality gates

- **Crítica:** arquitectura incompatible con el objetivo, secreto expuesto o base no ejecutable.
- **Alta:** requisito esencial sin cobertura, dependencia injustificada o configuración insegura.
- **Media:** documentación incompleta, pruebas insuficientes o riesgo técnico pendiente.
- **Baja:** mejora de estructura, automatización o ergonomía.
- **Informativa:** observación técnica.

La fundación no se considera completada solo porque el proyecto compile: debe poder ejecutarse o validarse según sus criterios de aceptación y tener una base comprensible y mantenible.

## Salida final

El ciclo debe documentar:

- visión y alcance inicial;
- requisitos y criterios de éxito;
- decisiones tecnológicas;
- arquitectura y ADR relevantes;
- estructura del proyecto;
- dependencias y configuración;
- pruebas y resultados;
- riesgos y limitaciones;
- primer incremento aprobado;
- auditoría y trabajo pendiente.

## Detención

Detener el ciclo y pedir decisión cuando:

- la tecnología no pueda justificarse;
- existan alternativas con trade-offs relevantes no resueltos;
- el alcance sea demasiado amplio para un primer incremento;
- sea necesaria infraestructura o acceso externo no autorizado;
- aparezca un riesgo crítico de seguridad o cumplimiento;
- la arquitectura requiera sobreingeniería para el objetivo actual.
