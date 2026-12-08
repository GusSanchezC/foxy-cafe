# Foxy Inventario

Sistema de inventario web para cafeterías: insumos, stock por ubicación, compras, recetas, alertas y reportes.

Las convenciones del proyecto viven en [CLAUDE.md](CLAUDE.md); el flujo de contribución en [CONTRIBUTING.md](CONTRIBUTING.md).

## Stack

| Capa | Tecnología |
| --- | --- |
| Frontend | Angular 22 + Angular Material |
| Backend | Go 1.27 (Clean Architecture: Api, Domain, Infrastructure) |
| Bases de datos | PostgreSQL 18 · MongoDB 9.0 |
| Infraestructura | Docker Compose v2 · Nginx · Ubuntu Server LTS |

## Estructura

```text
api/         contrato OpenAPI (fuente única de la API)
backend/     API en Go (cmd, internal/{api,domain,infrastructure}, migrations, queries)
frontend/    aplicación Angular
e2e/         pruebas Playwright
bruno/       colección de peticiones de la API
deploy/      docker-compose y Nginx
docs/        ADRs, DEMO, permisos, KPIs, manuales
```

## Inicio rápido

```bash
cp .env.example .env
make demo
```

> Los comandos `make` se añadirán en tareas posteriores del plan (OPS). Ver la tabla de comandos y puertos en CLAUDE.md §12.

| Servicio | URL |
| --- | --- |
| Web | http://localhost:4200 |
| API | http://localhost:8080/api/v1 |
| Swagger UI | http://localhost:8080/docs |

## Plan de desarrollo

Sprints y subtareas (ID `S<sprint>-<nn>`): https://claude.ai/artifact/AV25ZTXsNQUsz4WDVUBLTv
