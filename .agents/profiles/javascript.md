# Perfil tecnológico: JavaScript

## Aplicación

Usar este perfil cuando el proyecto utilice JavaScript en navegador, servidor o herramientas de automatización. Ajustar las decisiones al runtime y al ecosistema real del proyecto.

## Convenciones

- Usar nombres descriptivos y funciones con responsabilidades claras.
- Preferir `const` y `let`; evitar `var` salvo compatibilidad justificada.
- Mantener módulos pequeños y dependencias explícitas.
- Gestionar de forma clara el código asíncrono y los errores.
- Evitar efectos secundarios globales y mutaciones innecesarias.
- Aplicar un estilo consistente mediante configuración versionada.

## Runtime y estructura

- Identificar explícitamente el runtime objetivo: navegador, Node.js, Deno, Bun u otro.
- No asumir compatibilidad entre runtimes.
- Separar código de producción, pruebas, configuración y herramientas cuando el tamaño del proyecto lo justifique.
- Definir los límites entre interfaz, lógica de dominio, infraestructura e integraciones.

## Dependencias

- Usar el gestor de paquetes establecido por el proyecto.
- Mantener el manifiesto y el archivo de bloqueo sincronizados.
- Añadir dependencias solo cuando aporten valor claro.
- Revisar permisos, mantenimiento, procedencia y vulnerabilidades de dependencias nuevas.
- No ejecutar scripts de instalación o ciclo de vida sin autorización y comprensión de su efecto.

## Testing

- Elegir la herramienta según el runtime y el tipo de proyecto.
- Considerar `Vitest` o `Jest` para pruebas unitarias cuando sean compatibles.
- Considerar pruebas de integración y navegador cuando el riesgo lo requiera.
- Cubrir casos positivos, negativos, límite y errores asíncronos.
- Añadir pruebas de regresión para defectos corregidos.

## Calidad

- Considerar ESLint para análisis estático.
- Considerar Prettier u otro formateador si el proyecto lo adopta.
- Usar comprobación de tipos solo si el proyecto incorpora TypeScript, JSDoc u otra estrategia compatible.
- Mantener configuraciones mínimas y justificadas.

## Seguridad

- Validar datos en los límites del sistema.
- Evitar inyección de HTML, scripts, consultas o comandos.
- Tratar entradas del navegador, URLs, almacenamiento local y respuestas externas como no confiables.
- Proteger secretos y no incluirlos en el bundle, repositorio, logs o código cliente.
- Revisar dependencias transitivas y scripts ejecutados durante instalación o build.

## Decisión obligatoria

Architect debe justificar el runtime, el gestor de paquetes, el sistema de módulos, las herramientas de calidad y el framework adicional, si lo hubiera. No añadir TypeScript, bundlers, frameworks o librerías por defecto.
