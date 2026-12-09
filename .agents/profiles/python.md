# Perfil tecnológico: Python

## Aplicación

Usar este perfil cuando el proyecto principal utilice Python. Ajustar las decisiones al proyecto y no aplicar todas las herramientas automáticamente.

## Convenciones

- Seguir PEP 8 y usar nombres descriptivos.
- Preferir funciones y módulos con responsabilidades claras.
- Usar anotaciones de tipos cuando mejoren comprensión y mantenimiento.
- Gestionar entornos y dependencias de forma reproducible.

## Estructura

Elegir según el tipo de proyecto. Una aplicación puede separar código de producción, pruebas, configuración y documentación; una librería debe cuidar especialmente su API pública y empaquetado.

## Testing

- Considerar `pytest` como opción habitual, si el proyecto no establece otra.
- Cubrir comportamiento, errores y casos límite relevantes.
- Añadir regresiones para defectos corregidos.

## Calidad

- Considerar `ruff` para linting y formato cuando sea compatible.
- Considerar `mypy` o un verificador equivalente cuando el uso de tipos lo justifique.
- Ejecutar herramientas solo después de comprobar que están instaladas y autorizadas.

## Dependencias y seguridad

- Preferir `pyproject.toml` como configuración central cuando sea compatible.
- Fijar o acotar versiones según las necesidades de reproducibilidad.
- No almacenar secretos en código, notebooks, logs ni archivos de configuración versionados.
- Validar entradas y evitar construir consultas o comandos con datos no confiables.

## Decisión obligatoria

Architect debe justificar la estructura, el gestor de dependencias y las herramientas de calidad según el proyecto.
