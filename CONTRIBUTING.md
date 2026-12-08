# Contribuir a Foxy Inventario

Reglas completas en [CLAUDE.md](CLAUDE.md). Resumen del flujo:

## Ramas

- `main`: producción (solo recibe merges desde `develop` al cerrar un release).
- `develop`: integración; se despliega a staging.
- Tareas: `s<sprint>/<AGENTE>-<nn>-<descripcion-corta>`, ej. `s3/BE-03-registrar-movimiento`.
- Nunca se hace push directo a `develop` ni a `main`.

## Commits

Conventional Commits con el ID de tarea:

```text
feat(stock): registrar mermas con motivo [S3-03]
```

Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`.

## Pull requests

- Un PR por subtarea, hacia `develop`, usando la plantilla del repositorio.
- Incluye ID de tarea, qué cambia, cómo probarlo y capturas si hay interfaz.
- Merge con squash; requiere CI en verde y aprobación de ARQ.
- Al abrir el PR, pasa la tarea a "En revisión" en el plan.

## Agentes y carpetas

| Código | Carpetas |
| --- | --- |
| ARQ | `api/`, `docs/`, `CLAUDE.md` |
| DB | `backend/migrations/`, `backend/queries/`, `infrastructure/postgres/`, `infrastructure/mongo/` |
| BE | `backend/internal/domain/`, `backend/internal/api/`, `backend/cmd/`, resto de `infrastructure/` |
| FE | `frontend/` |
| QA | `e2e/`, `bruno/`, `docs/DEMO.md` |
| OPS | `deploy/`, `.github/`, `Makefile`, Dockerfiles |

Trabaja solo en las carpetas de tu rol; si necesitas otra, explícalo en el PR.

## Reglas clave

- No editar código generado ni migraciones ya mergeadas.
- No `UPDATE`/`DELETE` sobre `stock_movements`.
- Nada de `float` para cantidades ni dinero.
- Ningún secreto en el repositorio.
- Dependencias nuevas requieren aprobación de ARQ.
