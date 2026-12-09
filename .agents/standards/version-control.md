# Estándar de control de versiones

## Alcance

Este estándar cubre Git local y la sincronización manual con GitHub. No incluye GitHub Actions, despliegues, revisiones automáticas ni merges automáticos.

## Reglas generales

- Trabajar en una rama de tarea distinta de `main` o `master`.
- Comprobar el estado del repositorio antes y después de cada tarea.
- Revisar el diff antes de crear un commit.
- Relacionar cada cambio con un requisito, plan o tarea.
- Mantener commits pequeños y coherentes.
- No mezclar cambios no relacionados.
- No sobrescribir cambios ajenos.
- No incluir secretos, credenciales, archivos temporales ni artefactos generados.
- No usar operaciones destructivas sin autorización explícita.

## Ramas

Usar, cuando sea apropiado:

```text
feature/<id>-<descripcion>
bugfix/<id>-<descripcion>
refactor/<id>-<descripcion>
docs/<id>-<descripcion>
```

## Commits

Usar mensajes claros y orientados al cambio:

```text
feat: add CSV export
fix: handle expired session
refactor: simplify validation
docs: update framework index
```

El mensaje debe describir el cambio realizado, no la intención futura.

## Aprobaciones

- Crear o cambiar de rama: puede requerir confirmación si afecta al trabajo existente.
- Commit: requiere revisión del diff y autorización explícita del usuario.
- Push a GitHub: requiere autorización explícita del usuario.
- Merge, rebase destructivo, force push o eliminación de ramas: requieren autorización independiente y explícita.

## Evidencias

Registrar, cuando sea relevante:

- rama utilizada;
- estado inicial y final;
- diff revisado;
- commit creado;
- remoto y rama de destino del push;
- resultado observado;
- limitaciones o conflictos.
