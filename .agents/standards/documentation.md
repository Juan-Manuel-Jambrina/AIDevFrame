# Estándar de documentación

## Principios

- Documentar decisiones y contratos que ayuden a mantener el sistema.
- Preferir documentación breve, actualizada y orientada a decisiones.
- Evitar duplicar información que ya tiene una fuente de verdad.
- Escribir para el lector que debe utilizar, cambiar o auditar el sistema.
- Registrar limitaciones, supuestos, riesgos y deuda técnica.

## Trazabilidad

Cuando aporte valor, mantener la relación:

`Requisito → Plan → Tarea → Cambio → Prueba → Evidencia → Auditoría`

## Contenido recomendado

- `README.md`: propósito, inicio y orientación del proyecto.
- Requisitos: necesidad, alcance y criterios de aceptación.
- Arquitectura: estructura, límites y decisiones relevantes.
- ADR: decisiones importantes, alternativas y consecuencias.
- Auditorías: hallazgos, severidad, evidencias y resultado.
- Aprendizaje: conceptos y lecciones directamente relacionados con el trabajo.

Cuando Developer cree `docs/` en un proyecto derivado, debe añadir `docs/README.md`; cuando cree una subcarpeta, debe añadir un `README.md` descriptivo basado en `.agents/templates/documentation-directory-readme.md`. Cada README debe explicar el propósito de la carpeta, el contenido esperado y las convenciones aplicables.

## Calidad

La documentación debe indicar qué está verificado, qué es una suposición y qué no se ha podido comprobar.
