# Perfil tecnológico: HTML

## Aplicación

Usar este perfil cuando el proyecto incluya HTML como tecnología principal o como parte de una interfaz web. No asumir que HTML aislado requiere un framework JavaScript.

## Convenciones

- Usar HTML semántico y una jerarquía de encabezados coherente.
- Mantener atributos y nombres claros.
- Separar estructura, presentación y comportamiento cuando el proyecto lo permita.
- Evitar marcado duplicado o innecesariamente complejo.

## Accesibilidad

- Usar elementos semánticos antes que contenedores genéricos.
- Asociar etiquetas con controles de formulario.
- Proporcionar texto alternativo útil para imágenes informativas.
- Mantener navegación por teclado y estados comprensibles.
- No usar ARIA cuando el elemento HTML nativo resuelva correctamente la necesidad.

## Calidad y testing

- Validar el marcado con una herramienta adecuada al proyecto.
- Probar en los navegadores objetivo cuando sea relevante.
- Comprobar estructura, enlaces, formularios, estados vacíos y errores.
- Verificar responsive design si forma parte del alcance.

## Seguridad

- Escapar o sanitizar datos dinámicos según el contexto.
- No insertar contenido no confiable como HTML sin una justificación y control adecuados.
- No incluir secretos ni información sensible en el marcado.
- Revisar enlaces externos, recursos cargados y políticas aplicables.

## Decisión obligatoria

Architect debe justificar si se necesita CSS, JavaScript o un framework adicional. No añadirlos por defecto cuando HTML y CSS sean suficientes.
