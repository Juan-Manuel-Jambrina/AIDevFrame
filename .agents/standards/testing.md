# Estándar de testing

## Principios

- Probar según el riesgo, no perseguir cobertura por sí misma.
- Cubrir comportamiento observable y criterios de aceptación.
- Incluir casos positivos, negativos y límite cuando sean relevantes.
- Añadir pruebas de regresión para defectos corregidos.
- Mantener las pruebas deterministas, aisladas y comprensibles.
- Diferenciar pruebas unitarias, integración, contrato, sistema y aceptación según necesidad.

## Evidencias

Registrar:

- comando o procedimiento ejecutado;
- entorno y versión relevantes;
- resultado observado;
- pruebas omitidas y motivo;
- limitaciones de la cobertura.

No afirmar que una prueba se ejecutó si no existe evidencia.

## Criterio de suficiencia

Las pruebas deben proporcionar confianza proporcional al impacto del cambio. Que todas las pruebas existentes pasen no demuestra por sí solo el cumplimiento de los requisitos.
