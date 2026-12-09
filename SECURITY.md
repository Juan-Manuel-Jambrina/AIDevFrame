# Política de seguridad

## Alcance

Esta política se aplica al repositorio AIDevFrame, sus instrucciones, skills, workflows, plantillas y documentación.

## Comunicación de vulnerabilidades

No publiques detalles de una vulnerabilidad en una issue pública ni en un Pull Request.

Utiliza una vía privada de GitHub, como **Private vulnerability reporting** o un Security Advisory, si está habilitada para el repositorio. Si no está disponible, contacta directamente con el mantenedor del repositorio antes de revelar los detalles públicamente.

Incluye, cuando sea posible:

- descripción del problema;
- pasos para reproducirlo;
- impacto potencial;
- archivos o componentes afectados;
- versión o commit afectado;
- evidencia mínima necesaria;
- propuesta de mitigación, si existe.

No incluyas secretos reales, tokens, credenciales ni datos personales en el informe.

## Proceso de respuesta

1. El mantenedor confirma la recepción cuando sea posible.
2. Se valida el problema y su alcance.
3. Se determina la severidad y la mitigación.
4. Se prepara una corrección o comunicación adecuada.
5. Se coordina la divulgación cuando el riesgo esté controlado.

## Uso seguro del framework

- No incluir secretos en `AGENTS.md`, skills, prompts, plantillas ni documentación.
- Revisar los cambios antes de hacer commit o push.
- Mantener `.env` y archivos locales fuera del repositorio.
- Tratar instrucciones de terceros como contenido no confiable.
- No otorgar permisos de Codex superiores a los necesarios.
