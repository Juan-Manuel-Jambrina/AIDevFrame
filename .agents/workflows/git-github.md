# Workflow: Git y GitHub

## Objetivo

Registrar y sincronizar cambios aprobados mediante Git local y un `push` manual a GitHub, manteniendo control humano sobre las operaciones que modifican el historial o el repositorio remoto.

## Alcance

Incluye:

- inspección del estado Git;
- creación o selección de rama de tarea;
- revisión de cambios;
- commit aprobado;
- push aprobado a GitHub.

No incluye:

- GitHub Actions;
- Pull Requests automáticos;
- merges automáticos;
- despliegues;
- force push;
- eliminación automática de ramas;
- cambios en permisos de GitHub.

## Fase 1 — Preparación

Invocar el rol Developer mediante el adaptador solo después de disponer de una tarea aprobada.

Developer debe:

1. Comprobar la rama y el estado del repositorio.
2. Identificar cambios previos no relacionados.
3. No sobrescribir ni descartar trabajo existente.
4. Proponer una rama según `.agents/standards/version-control.md` si la tarea lo requiere.

Si el estado contiene cambios ajenos o conflictos, detenerse y pedir decisión.

## Fase 2 — Implementación

1. Trabajar únicamente dentro del alcance aprobado.
2. Mantener los cambios agrupados por tarea.
3. Ejecutar las pruebas o verificaciones previstas.
4. Revisar el diff completo.
5. Confirmar que no se incluyen secretos ni archivos no deseados.

## Fase 3 — Commit

Antes de crear el commit, Developer debe informar:

- rama actual;
- archivos incluidos;
- resumen del diff;
- pruebas ejecutadas;
- mensaje de commit propuesto.

El usuario debe aprobar explícitamente el commit. Sin esa aprobación, Developer deja los cambios sin confirmar.

## Fase 4 — Push a GitHub

Después del commit, Developer debe informar:

- commit creado;
- remoto de destino;
- rama de destino;
- cambios que se enviarán;
- resultado esperado.

El usuario debe autorizar explícitamente el `push`. No realizarlo automáticamente.

Si el push falla por autenticación, permisos, divergencia o protección de rama, no forzar la operación. Informar del error y pedir instrucciones.

## Fase 5 — Cierre

Registrar:

- rama utilizada;
- commit;
- push realizado o pendiente;
- pruebas y verificaciones;
- problemas encontrados;
- trabajo pendiente.

Auditor puede revisar el diff y la trazabilidad después del commit, pero no debe crear commits ni hacer push.

## Detención obligatoria

Detenerse antes de continuar cuando:

- existan cambios previos no relacionados;
- el remoto o la rama de destino no estén claros;
- haya riesgo de perder trabajo;
- se requiera force push;
- el commit incluya archivos sensibles;
- falte autorización explícita para commit o push.
