# Estándar de seguridad

## Principios

- Aplicar mínimo privilegio y defensa en profundidad.
- Validar y normalizar entradas según el contexto.
- Proteger secretos, tokens, credenciales y datos sensibles.
- Evitar exposición innecesaria de información en errores, logs y respuestas.
- Gestionar dependencias y actualizaciones con criterio de riesgo.
- Revisar autenticación, autorización, sesiones y límites de recursos cuando sean aplicables.
- Separar entornos y restringir accesos de desarrollo, pruebas y producción.

## Secretos y archivos locales

- No versionar secretos, credenciales, tokens, certificados privados ni claves.
- Mantener los valores locales en archivos ignorados por Git, como `.env`.
- Proporcionar `.env.example` sin valores sensibles cuando el proyecto necesite documentar variables.
- Revisar el diff antes del commit para detectar secretos accidentales.
- Si se expone un secreto, considerarlo comprometido: detenerse, revocarlo o rotarlo y documentar el incidente.
- Mantener el `.gitignore` adaptado al lenguaje, herramientas y artefactos del proyecto.

## Revisión mínima

Para cada cambio evaluar:

- datos que entran y salen;
- permisos requeridos;
- superficies externas;
- información sensible;
- dependencias nuevas;
- configuraciones inseguras;
- abuso, errores y casos límite.

## Incidencias

Una vulnerabilidad potencial debe distinguirse de una vulnerabilidad confirmada. Las incidencias críticas y altas bloquean la aprobación salvo excepción explícita y documentada.
