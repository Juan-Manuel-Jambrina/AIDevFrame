# Guía de contribución

## Principios

Las contribuciones deben mantener AIDevFrame incremental, reutilizable, documentado y compatible con las capacidades reales de Codex.

Antes de proponer un cambio:

- revisa `AGENTS.md`;
- identifica el workflow, contrato, estándar o perfil afectado;
- evita inventar capacidades de Codex;
- mantén el cambio dentro de un alcance claro;
- considera si requiere actualizar README, trazabilidad o plantillas.

## Flujo de trabajo

1. Describe el problema o mejora.
2. Prepara un plan pequeño.
3. Revisa las alternativas y el impacto.
4. Trabaja en una rama de tarea.
5. Implementa el cambio aprobado.
6. Revisa el diff.
7. Actualiza la documentación relacionada.
8. Ejecuta las comprobaciones aplicables.
9. Solicita una auditoría.
10. Crea el commit y haz push solo con autorización explícita.

## Áreas del repositorio

- `AGENTS.md`: reglas generales.
- `.agents/roles/`: responsabilidades detalladas.
- `.agents/skills/`: skills invocables desde Codex.
- `.agents/workflows/`: procedimientos.
- `.agents/contracts/`: contratos entre fases.
- `.agents/standards/`: estándares generales.
- `.agents/profiles/`: perfiles tecnológicos.
- `.agents/templates/`: plantillas reutilizables.
- `docs/`: documentación persistente creada bajo demanda en proyectos derivados; AIDevFrame no mantiene aquí artefactos de su propia evolución.

## Cambios de skills, roles y workflows

Los cambios deben indicar:

- objetivo;
- comportamiento esperado;
- alcance;
- limitaciones conocidas;
- impacto en otros archivos;
- procedimiento de validación.

No modificar permisos ni afirmar aislamiento técnico si no existe evidencia del entorno que lo demuestre.

## Commits

Usar mensajes claros y coherentes con el cambio:

```text
feat: add workflow
fix: correct stale documentation
docs: improve contributor guide
refactor: simplify contract
```

Revisar el diff antes del commit y no incluir secretos, caches, dependencias instaladas ni artefactos generados.

## Trazabilidad

Para cambios no triviales, mantener la relación:

```text
Requisito → Plan → Tarea → Cambio → Prueba → Evidencia → Auditoría
```

En proyectos derivados en modo `Completa`, actualizar `docs/traceability/matrix.md` y conservar los documentos correspondientes en `docs/`; en modo `Ligera`, la sección `Validación y trazabilidad` de `docs/planning/brief-<id>.md` sustituye la fila de la matriz salvo decisión explícita. Al crear `docs/`, Developer debe añadir `docs/README.md`; al crear una subcarpeta, debe añadir un `README.md` que explique su propósito y contenido esperado. Las evoluciones internas de AIDevFrame no se registran como filas de proyecto en esa matriz, salvo decisión explícita.

## Seguridad

Consulta [SECURITY.md](SECURITY.md) y `.agents/standards/security.md`. No publiques vulnerabilidades ni secretos en issues o Pull Requests públicos.
