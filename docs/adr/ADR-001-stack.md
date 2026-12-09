# ADR-001: Stack tecnológico y arquitectura

- Estado: Aceptado
- Fecha: 2026-12-09
- Tarea: S0-02

## Contexto

Foxy Inventario es un sistema web de inventario para cafeterías (insumos, stock por ubicación, compras, recetas, alertas y reportes). Será construido por varios agentes en paralelo (ARQ, DB, BE, FE, QA, OPS), por lo que necesita un stack con fronteras claras, tipado fuerte y un contrato único de API.

## Decisión

| Capa | Tecnología | Versión |
| --- | --- | --- |
| Frontend | Angular + Angular Material | 22.x |
| Backend | Go | 1.27.x |
| BD relacional | PostgreSQL | 18.x |
| BD no relacional | MongoDB | 9.0.x |
| Contenedores | Docker Engine + Docker Compose v2 | última estable |
| Servidor | Ubuntu Server LTS + Nginx | 24.04 / 26.04 LTS |

- **Clean Architecture** con tres capas en el backend: `api` (HTTP), `domain` (entidades, casos de uso y puertos) e `infrastructure` (implementaciones de puertos). Domain no depende de nada externo; la inyección de dependencias ocurre en `cmd/api/main.go`.
- **Contrato primero:** `api/openapi.yaml` (OpenAPI 3.1) es la fuente única de la API. De él se generan los tipos de Go (`oapi-codegen`) y los servicios de Angular (`ng-openapi-gen`).
- **Versiones fijas** en `go.mod`, `package.json` y etiquetas de imagen en `deploy/` (nunca `latest`).
- **Dependencias** limitadas a la lista aprobada en CLAUDE.md §1; agregar una requiere aprobación de ARQ y, si es estructural, un ADR.

## Alternativas consideradas

- **Backend en Node/NestJS:** comparte lenguaje con el frontend, pero se prefirió Go por su binario único, bajo consumo y tipado estático simple para despliegue en un servidor pequeño.
- **Monolito sin capas:** más rápido al inicio, pero mezcla reglas de stock con transporte y persistencia, lo que dificulta probar las reglas críticas.

## Consecuencias

- Las reglas de negocio (stock no negativo, FEFO, costo promedio) se prueban en Domain sin infraestructura.
- Cambiar de framework HTTP o driver de BD afecta solo a Api o Infrastructure.
- Es obligatorio mantener sincronizados contrato y código generado; CI falla si difieren.
