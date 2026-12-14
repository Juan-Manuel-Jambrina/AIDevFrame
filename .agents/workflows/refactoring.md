# Workflow: Refactoring

## Objetivo

Este workflow aplica el flujo SDD común de `basic-cycle.md`. La Spec define el comportamiento que debe preservarse; la verificación previa puede ser una prueba de caracterización u otra comprobación equivalente justificada.

Aplicación de fases: la Constitución delimita la mejora estructural; la Spec describe el comportamiento que se conserva; Clarificación resuelve contratos y límites; la prueba de caracterización o verificación equivalente precede al cambio; después se valida, acepta, audita y decide el cambio.

Mejorar la estructura interna, legibilidad, mantenibilidad o eficiencia del código sin modificar el comportamiento esperado, las interfaces públicas ni los requisitos funcionales salvo aprobación explícita.

## Entradas necesarias

- Código o componente objetivo.
- Problema de diseño o mantenimiento que motiva la refactorización.
- Comportamiento que debe preservarse.
- Pruebas existentes y su estado conocido.
- Restricciones de compatibilidad, rendimiento o arquitectura.
- Alcance incluido y excluido.

Si el comportamiento esperado no está claro, Architect debe solicitar aclaraciones antes de planificar.

## Fase 1 — Análisis con Architect

Invocar el rol Architect mediante el adaptador y solicitar:

1. Análisis del código objetivo.
2. Identificación de complejidad, duplicación, acoplamiento o problemas estructurales.
3. Evaluación del impacto.
4. Identificación de comportamiento que debe conservarse.
5. Necesidad de pruebas de caracterización.
6. Alternativas de refactorización.
7. Solución recomendada y justificación.
8. Plan incremental.
9. Pruebas de comportamiento y regresión.
10. Criterios de aceptación.

Architect no modifica archivos ni ejecuta comandos.

## Fase 2 — Aprobación y persistencia

El usuario revisa el plan y confirma:

- objetivo de la refactorización;
- comportamiento que debe preservarse;
- archivos y componentes dentro del alcance;
- riesgos aceptados;
- criterios de aceptación.

Después de la aprobación, Developer debe crear `docs/` y `docs/planning/` si no existen, añadir `docs/README.md` y el README descriptivo de `docs/planning/`, y persistir el plan utilizando `.agents/templates/plan.md` antes de implementar.

## Fase 3 — Línea base con Developer

Invocar el rol Developer mediante el adaptador con el plan aprobado.

Developer debe:

1. Confirmar el estado inicial del código.
2. Ejecutar las pruebas existentes cuando sea posible.
3. Registrar el resultado de la línea base.
4. Añadir pruebas de caracterización si el comportamiento relevante no está cubierto.
5. Detenerse si la línea base falla por una causa no relacionada y solicitar decisión.

## Fase 4 — Refactorización

Developer debe:

1. Aplicar un cambio estructural pequeño y reversible.
2. Mantener interfaces y comportamiento salvo autorización explícita.
3. Evitar mezclar refactorización con nuevas funcionalidades o correcciones no relacionadas.
4. Ejecutar pruebas después de cada incremento relevante.
5. Revisar diferencias, complejidad y archivos afectados.
6. Actualizar documentación solo cuando el cambio lo requiera.
7. Entregar el informe de implementación.

## Fase 5 — Auditoría

Invocar el rol Auditor & Mentor mediante el adaptador y proporcionar:

- objetivo original;
- plan aprobado;
- línea base;
- cambios realizados;
- pruebas antes y después;
- comportamiento que debía preservarse;
- limitaciones conocidas.

Auditor debe comprobar directamente:

- que no se introdujeron cambios funcionales no aprobados;
- que las interfaces y contratos se conservan;
- que la estructura resultante es más mantenible o comprensible;
- que no aumentó innecesariamente la complejidad;
- que las pruebas siguen cubriendo el comportamiento esperado;
- que no se mezclaron cambios fuera de alcance.

## Quality gates

- **Crítica:** comportamiento alterado sin aprobación, regresión grave o pérdida de datos.
- **Alta:** pruebas esenciales ausentes o contrato público incompatible.
- **Media:** cobertura insuficiente, deuda técnica nueva o mejora no demostrada.
- **Baja:** oportunidad de limpieza adicional.
- **Informativa:** observación técnica.

Una refactorización no se considera correcta solo porque compile o las pruebas pasen: debe demostrar una mejora estructural sin alterar el comportamiento esperado.

## Salida final

El ciclo debe documentar:

- problema estructural original;
- comportamiento preservado;
- línea base;
- cambios realizados;
- pruebas antes y después;
- mejora obtenida y evidencia;
- auditoría;
- deuda técnica o trabajo pendiente.

## Detención

Detener el ciclo y pedir decisión cuando:

- la refactorización requiera cambiar el comportamiento;
- no exista una línea base fiable;
- las pruebas fallen sin causa relacionada conocida;
- el cambio implique modificar contratos públicos;
- la mejora no pueda justificarse;
- el alcance crezca hacia una reescritura o cambio arquitectónico.
