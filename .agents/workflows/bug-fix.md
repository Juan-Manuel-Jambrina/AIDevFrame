# Workflow: Bug Fix

## Objetivo

Este workflow aplica el flujo SDD común de `basic-cycle.md`. La Spec debe expresar el comportamiento esperado y la regresión debe definirse antes de implementar la corrección.

Aplicación de fases: la Constitución fija el defecto y el alcance; la Spec define el comportamiento esperado; Clarificación resuelve reproducción y límites; el test de regresión se define antes de la corrección; Developer valida contra la Spec; después se realiza Aceptación funcional, Auditoría y Decisión de cambio.

Diagnosticar y corregir un error de forma controlada, evitando confundir los síntomas con la causa raíz y reduciendo el riesgo de regresiones.

## Entradas necesarias

- Descripción observable del problema.
- Pasos para reproducirlo, si se conocen.
- Resultado actual y resultado esperado.
- Mensajes de error, logs o evidencias disponibles.
- Entorno, versión y configuración relevante.
- Alcance y restricciones conocidas.

Si la información no permite formular una hipótesis razonable, Architect debe pedir datos adicionales antes de planificar la corrección.

## Fase 1 — Análisis con Architect

Invocar el rol Architect mediante el adaptador y solicitar:

1. Descripción precisa del síntoma.
2. Separación entre síntoma, impacto y causa potencial.
3. Análisis del código y contexto relevante.
4. Hipótesis de causa raíz, diferenciándolas de hechos verificados.
5. Estrategia de reproducción o diagnóstico.
6. Evaluación del impacto.
7. Alternativas de corrección.
8. Solución recomendada.
9. Pruebas de regresión necesarias.
10. Criterios de aceptación.

Architect no modifica archivos fuera de las carpetas permitidas en `docs/` ni ejecuta comandos.

## Fase 2 — Aprobación y persistencia

El usuario revisa el diagnóstico y el plan. Puede aprobarlo, pedir más investigación, solicitar alternativas o rechazarlo.

Por defecto este workflow usa modo `Ligera` (SDD resumido en `docs/planning/brief-<id>.md`); pasa a `Completa` si el diagnóstico implica cambios arquitectónicos o de seguridad. Tras la aprobación explícita, Architect persiste el brief en modo `Ligera` o el plan en `docs/planning/` utilizando `.agents/templates/plan.md` en modo `Completa`, y deja el handoff `docs/handoff/architect-a-developer.md`. Developer crea `docs/` y las subcarpetas necesarias si no existen, añade sus `README.md` y lee el handoff al iniciar su sesión.

No implementar una corrección basada únicamente en una hipótesis no identificada como tal.

## Fase 3 — Diagnóstico con Developer

Invocar el rol Developer en una sesión nueva mediante el adaptador y aportar únicamente la información que no esté persistida en `docs/`; Developer lee primero el handoff y después el brief (modo `Ligera`) o el plan aprobado (modo `Completa`) desde disco.

Developer debe:

1. Confirmar el comportamiento actual cuando sea posible.
2. Intentar reproducir el error siguiendo los pasos disponibles.
3. Registrar el resultado de la reproducción.
4. Identificar la causa raíz con evidencia suficiente.
5. Detenerse si la causa propuesta contradice el plan o requiere ampliar el alcance.

Si el error no puede reproducirse, debe documentar las condiciones no verificadas y continuar solo con autorización explícita.

## Fase 4 — Corrección

Developer debe:

1. Aplicar el cambio mínimo que corrija la causa identificada.
2. Evitar ocultar el síntoma mediante soluciones superficiales.
3. Añadir una prueba que reproduzca el defecto, cuando sea viable.
4. Mantener o mejorar las pruebas existentes.
5. Ejecutar pruebas específicas del defecto.
6. Ejecutar pruebas de regresión proporcionales al impacto.
7. Revisar diferencias y archivos afectados.
8. Entregar el informe de implementación.

## Fase 5 — Auditoría

Developer deja el handoff `docs/handoff/developer-a-auditor.md` antes de entregar el resultado. Abrir una sesión nueva e invocar el rol Auditor & Mentor mediante el adaptador, aportando únicamente la información que no esté persistida en `docs/`.

Auditor lee primero el handoff si existe y después el brief (modo `Ligera`) o los artefactos aprobados (modo `Completa`) desde disco, aplica revisión `diff-first` y modo `Ligera` o `Completa` según el riesgo, y comprueba directamente que:

- la corrección aborda la causa raíz;
- el síntoma esperado desaparece;
- no se introducen regresiones evidentes;
- las pruebas cubren el defecto;
- el cambio mantiene la arquitectura y el alcance aprobados.

Tras la aprobación del usuario, persiste su informe en `docs/audits/`, muestra en el chat solo resumen breve, estado y enlace, y solicita el borrado de `docs/handoff/*`.

## Quality gates

- **Crítica:** el defecto persiste, se introduce una regresión grave o la corrección compromete la seguridad.
- **Alta:** la causa raíz no está justificada o faltan pruebas esenciales.
- **Media:** cobertura insuficiente o riesgo pendiente que requiere seguimiento.
- **Baja:** mejora recomendable sin impacto inmediato en la corrección.
- **Informativa:** observación técnica.

No se considera corregido un bug solo porque una prueba aislada pase.

## Salida final

El ciclo debe dejar documentados:

- síntoma original;
- causa raíz confirmada o limitación del diagnóstico;
- plan aprobado;
- corrección aplicada;
- pruebas de reproducción y regresión;
- evidencias y resultados;
- auditoría;
- riesgos o trabajo pendiente.

## Detención

Detener el ciclo y pedir decisión cuando:

- no pueda distinguirse causa de síntoma;
- no pueda reproducirse ni verificarse el problema;
- existan varias causas plausibles sin evidencia suficiente;
- la corrección requiera cambios arquitectónicos relevantes;
- aparezca una regresión;
- sea necesaria una dependencia o modificación fuera del alcance;
- Auditor detecte una incidencia crítica o alta sin resolver.
