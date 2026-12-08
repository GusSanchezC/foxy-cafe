# CLAUDE.md — Foxy Inventario

Sistema de inventario web para cafeterías (insumos, stock por ubicación, compras, recetas, alertas y reportes).
Este archivo es la fuente de convenciones para todos los agentes y personas que trabajan en el repositorio. Si algo aquí contradice una instrucción de un chat, avisa antes de actuar.

- Plan de desarrollo (sprints, subtareas, estados): https://claude.ai/artifact/AV25ZTXsNQUsz4WDVUBLTv
- Cada tarea tiene un ID con el formato `S<sprint>-<nn>` (ej. `S3-03`). Usa siempre ese ID en ramas, commits y PRs.

---

## 1. Stack y versiones

| Capa | Tecnología | Versión |
| --- | --- | --- |
| Frontend | Angular + Angular Material | 22.x |
| Backend | Go | 1.27.x |
| BD relacional | PostgreSQL | 18.x |
| BD no relacional | MongoDB | 9.0.x |
| Contenedores | Docker Engine + Docker Compose v2 | última estable |
| Servidor | Ubuntu Server LTS + Nginx | 24.04 / 26.04 LTS |
| Arquitectura | Clean Architecture (capas Api, Domain, Infrastructure) | — |

Fija las versiones exactas en `go.mod`, `package.json` y en las etiquetas de imagen de `deploy/` (nunca `latest`).

### Dependencias aprobadas

**Backend:** `go-chi/chi/v5`, `jackc/pgx/v5`, `sqlc`, `golang-migrate`, `go.mongodb.org/mongo-driver/v2`, `golang-jwt/jwt/v5`, `golang.org/x/crypto` (argon2id), `go-playground/validator/v10`, `oapi-codegen`, `shopspring/decimal`, `log/slog` (stdlib), `testify`, `testcontainers-go`, `air` (solo desarrollo).

**Frontend:** Angular CLI 22, Angular Material + CDK, `ng-openapi-gen`, `ng2-charts` (Chart.js), Vitest, Playwright.

Agregar una dependencia nueva requiere aprobación de ARQ en el PR y una línea en `docs/adr/` si es estructural.

---

## 2. Estructura del repositorio

```text
foxy-inventario/
├── api/openapi.yaml            # contrato único de la API (dueño: ARQ)
├── backend/
│   ├── cmd/api/main.go          # arranque e inyección de dependencias
│   ├── internal/
│   │   ├── api/                 # capa Api: handlers HTTP, middleware, DTOs, mapeos
│   │   ├── domain/              # capa Domain: entidades, reglas, casos de uso, puertos
│   │   │   ├── catalog/  stock/  purchasing/  recipes/  alerts/  users/  reports/
│   │   └── infrastructure/      # capa Infrastructure: implementaciones de puertos
│   │       ├── postgres/  mongo/  auth/  scheduler/
│   ├── migrations/              # golang-migrate (NNNNNN_descripcion.up.sql / .down.sql)
│   └── queries/                 # SQL para sqlc
├── frontend/
│   └── src/app/
│       ├── api/                 # GENERADO por ng-openapi-gen — no editar a mano
│       ├── core/                # auth, interceptores, guardas, layout
│       ├── features/            # catalogo, stock, compras, recetas, ventas, alertas, reportes, usuarios
│       └── shared/              # componentes, pipes y utilidades comunes
├── e2e/                         # Playwright
├── bruno/                       # colección de peticiones para probar la API a mano
├── deploy/                      # docker-compose.dev.yml, docker-compose.prod.yml, nginx/
├── docs/                        # adr/, DEMO.md, permisos.md, kpis.md, manuales/
├── .env.example                 # variables de entorno de ejemplo (sin secretos reales)
├── Makefile
└── CLAUDE.md
```

---

## 3. Reglas de arquitectura (Clean Architecture)

1. **Domain no depende de nada externo.** Los paquetes en `internal/domain` no importan `internal/api`, `internal/infrastructure`, `net/http`, `pgx`, el driver de Mongo ni nada de transporte o persistencia.
2. **Los puertos se definen en Domain** como interfaces (ej. `stock.MovementRepository`, `stock.Clock`, `alerts.Notifier`). Infrastructure los implementa.
3. **Api solo llama a casos de uso.** Un handler valida la entrada, convierte el DTO a un comando de dominio, llama al caso de uso y convierte el resultado a DTO. Sin SQL ni reglas de negocio en handlers.
4. **La inyección de dependencias ocurre en `cmd/api/main.go`.** Nada de variables globales ni `init()` con efectos.
5. **Transacciones:** el caso de uso define el límite transaccional a través de un puerto `UnitOfWork`/`TxManager`; Infrastructure lo implementa con `pgx`.
6. **Errores de dominio** tipados (`domain.ErrInsufficientStock`, `domain.ErrNotFound`, …). La capa Api los traduce a códigos HTTP en un único lugar.
7. Cada módulo de `domain/` es independiente; si un módulo necesita otro, lo hace por un puerto, no importando sus repositorios.

---

## 4. Reparto de datos: PostgreSQL vs MongoDB

| Dato | Base |
| --- | --- |
| Insumos, categorías, unidades, conversiones, ubicaciones | PostgreSQL |
| Saldos (`stock_balances`) y movimientos (`stock_movements`) | PostgreSQL |
| Proveedores, órdenes de compra, recepciones, lotes | PostgreSQL |
| Productos de venta, recetas, ventas | PostgreSQL |
| Usuarios, roles, refresh tokens | PostgreSQL |
| Bitácora de auditoría (`audit_logs`) | MongoDB |
| Alertas y notificaciones (`alerts`, con TTL) | MongoDB |
| Ventas crudas importadas del POS (`sales_raw`) | MongoDB |
| Snapshots de reportes (`report_snapshots`) | MongoDB |

Regla: todo lo que afecte stock, costo o dinero va en PostgreSQL dentro de una transacción. MongoDB nunca es fuente de verdad del stock.

---

## 5. Reglas de negocio que no se pueden romper

- **El stock nunca queda negativo.** Toda salida bloquea la fila de saldo (`SELECT … FOR UPDATE`) y falla con `ErrInsufficientStock` si no alcanza.
- **Los movimientos son inmutables.** `stock_movements` es de solo inserción: no hay `UPDATE` ni `DELETE`. Una corrección es un movimiento nuevo (ajuste o reversión) que referencia al original.
- **Todo se guarda en la unidad base del insumo** (g, ml, unidad). Las conversiones se aplican al registrar, usando `unit_conversions`.
- **Costo promedio ponderado:** se recalcula en cada entrada; las salidas usan el costo promedio vigente.
- **Lotes con FEFO:** las salidas consumen primero el lote que vence antes.
- **Ventas idempotentes:** una venta con un `ticket_id` ya registrado no vuelve a descontar insumos.
- **Anular una venta** genera movimientos inversos; nunca borra los originales.
- **Cantidades y dinero nunca en `float`.** PostgreSQL: `NUMERIC(18,4)`. Go: `shopspring/decimal`. JSON: string decimal (`"150.0000"`). Moneda por defecto: bolivianos (Bs).
- **Multi-sucursal preparado:** las tablas de negocio llevan `branch_id` aunque la interfaz use una sola sucursal.
- **Toda escritura queda auditada** en `audit_logs` (usuario, acción, entidad, antes, después, fecha, request id).

---

## 6. Contrato primero (OpenAPI)

- `api/openapi.yaml` es la fuente única de la API. **Solo ARQ lo modifica.** Si BE o FE necesitan un cambio, lo piden en el PR o al ARQ antes de implementar.
- Tras cambiar el contrato: `make gen` regenera los tipos de Go (`oapi-codegen`) y los servicios de Angular (`ng-openapi-gen`). El código generado no se edita a mano.
- FE puede trabajar contra el mock (`make mock`, Prism en `:4010`) mientras BE implementa.
- CI falla si el código generado no coincide con el contrato.

### Convenciones REST

- Prefijo: `/api/v1`. Recursos en plural y en inglés: `/api/v1/items`, `/api/v1/stock-movements`, `/api/v1/purchase-orders`.
- JSON en `camelCase`. Fechas en ISO 8601 UTC (`2026-12-05T17:00:00Z`); fechas sin hora como `YYYY-MM-DD`.
- Paginación: `?page=1&pageSize=20` → respuesta `{ "data": [...], "page": 1, "pageSize": 20, "total": 134 }`.
- Errores en formato RFC 9457 (`application/problem+json`) con `type`, `title`, `status`, `detail` y `errors` por campo cuando aplique.
- Operaciones no idempotentes que puedan repetirse (ventas, recepciones) aceptan la cabecera `Idempotency-Key`.

---

## 7. Autenticación y roles

- Login con contraseña hasheada con argon2id. JWT de acceso de 15 minutos y refresh token rotativo guardado en `refresh_tokens`.
- Roles: `admin`, `manager` (Encargado), `barista`. La matriz de permisos vive en `docs/permisos.md` y se aplica en un middleware; el frontend solo oculta opciones, nunca es la única barrera.
- Usuarios demo (solo desarrollo y staging): `admin@foxy.local`, `encargado@foxy.local`, `barista@foxy.local`. Contraseñas en `.env.example`, nunca en código.

---

## 8. Convenciones de base de datos

- Tablas y columnas en `snake_case`, tablas en plural e inglés (`items`, `stock_movements`).
- Claves primarias `id UUID DEFAULT uuidv7()` (nativo en PostgreSQL 18).
- Toda tabla de negocio tiene `created_at`, `updated_at` (`timestamptz`, UTC) y, si admite baja lógica, `deleted_at`.
- Migraciones numeradas con `golang-migrate`, siempre con `up` y `down`. **Nunca se edita una migración ya mergeada en `develop`**: se crea una nueva.
- Las consultas viven en `backend/queries/` y se generan con `sqlc` (`make gen`). Sin SQL armado con concatenación de strings.
- Índices nuevos se justifican en el PR con la consulta que los usa.
- MongoDB: colecciones en `snake_case`, campos en `camelCase`; índices declarados en código al arrancar (`infrastructure/mongo/indexes.go`).

---

## 9. Convenciones de código

### Go

- `gofmt`/`goimports` y `golangci-lint` sin advertencias.
- `context.Context` como primer parámetro en todo lo que haga I/O.
- Errores envueltos con `fmt.Errorf("…: %w", err)`; nada de `panic` fuera de `main`.
- Logs con `log/slog` en JSON, incluyendo `request_id` y `user_id`. Nunca registrar contraseñas, tokens ni datos personales completos.
- Identificadores en inglés; mensajes al usuario en español.
- Pruebas: tablas de casos (`table-driven`) para Domain; integración con `testcontainers-go` contra PostgreSQL y MongoDB reales. Sin mocks de la base para lógica de stock.

### Angular

- Componentes standalone, signals y detección de cambios sin zone.js.
- Cada feature en `features/<nombre>/` con rutas lazy-loaded.
- Llamadas HTTP solo a través de los servicios generados en `src/app/api/`.
- Interfaz en español, locale `es-BO`, moneda con el pipe de moneda en Bs.
- Pantallas de barra y conteo diseñadas primero para tablet (mínimo 768 px de ancho, botones táctiles grandes).
- Pruebas unitarias con Vitest; flujos completos con Playwright en `e2e/`.

---

## 10. Git y flujo de trabajo

- Ramas:
  - `main` → producción (solo recibe merges desde `develop` al cerrar un release).
  - `develop` → integración; se despliega a staging automáticamente.
  - Ramas de tarea: `s<sprint>/<AGENTE>-<nn>-<descripcion-corta>` — ej. `s3/BE-03-registrar-movimiento`.
- Commits con Conventional Commits y el ID de tarea: `feat(stock): registrar mermas con motivo [S3-03]`. Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`, `ci`.
- Un PR por subtarea, hacia `develop`, con: ID de tarea, qué cambia, cómo probarlo y capturas si hay interfaz.
- Merge con squash. Requisitos: CI en verde y aprobación de ARQ.
- Al cerrar cada sprint se etiqueta `develop` como `v0.<sprint>` (ej. `v0.3`).
- Cada agente trabaja en su propio worktree o clon; nunca se hace push directo a `develop` ni a `main`.

---

## 11. Agentes y carpetas

| Código | Agente | Carpetas que le pertenecen |
| --- | --- | --- |
| ARQ | Arquitecto / líder técnico | `api/`, `docs/`, `CLAUDE.md` |
| DB | Datos | `backend/migrations/`, `backend/queries/`, `backend/internal/infrastructure/postgres/`, `backend/internal/infrastructure/mongo/` |
| BE | Backend Go | `backend/internal/domain/`, `backend/internal/api/`, `backend/cmd/`, resto de `infrastructure/` |
| FE | Frontend Angular | `frontend/` |
| QA | Calidad | `e2e/`, `bruno/`, `docs/DEMO.md`, pruebas de integración |
| OPS | DevOps | `deploy/`, `.github/`, `Makefile`, Dockerfiles |

- Trabaja solo en las carpetas de tu rol. Si necesitas tocar otra, explícalo en el PR y avisa al dueño.
- Orden dentro de cada sprint: **Ola 1** ARQ (contrato) + DB (migraciones) → **Ola 2** BE y FE en paralelo → **Ola 3** integración, QA y demo.
- Antes de empezar una tarea, verifica que sus dependencias (columna "Depende de" del plan) ya estén mergeadas en `develop`.
- Al abrir el PR, cambia el Estado de la tarea a "En revisión" en el plan; ARQ la pasa a "Hecho" al mergear.

---

## 12. Comandos

| Comando | Qué hace |
| --- | --- |
| `make up` | Levanta todo el entorno de desarrollo con Docker Compose |
| `make down` | Detiene el entorno |
| `make migrate-up` / `make migrate-down` | Aplica / revierte migraciones |
| `make gen` | Regenera código desde `openapi.yaml` y `sqlc` |
| `make seed` | Carga la cafetería de demo (30 insumos, 3 ubicaciones, 2 proveedores, 8 productos con receta, usuarios por rol) |
| `make seed-month` | Agrega un mes de movimientos y ventas para reportes |
| `make test` | Pruebas unitarias e integración de backend y frontend |
| `make e2e` | Pruebas Playwright |
| `make lint` | Linters de Go y Angular |
| `make mock` | Servidor mock de la API (Prism) |
| `make demo` | `up` + `migrate-up` + `seed` en un paso |

### Puertos en desarrollo

| Servicio | URL |
| --- | --- |
| Web (Angular) | http://localhost:4200 |
| API | http://localhost:8080/api/v1 |
| Swagger UI | http://localhost:8080/docs |
| Adminer (PostgreSQL) | http://localhost:8081 |
| mongo-express | http://localhost:8082 |
| Mock Prism | http://localhost:4010 |

---

## 13. Definición de terminado (cada subtarea)

- [ ] Compila, pasa lint y tiene pruebas que cubren la regla principal.
- [ ] El endpoint está en `openapi.yaml` y aparece en Swagger UI.
- [ ] Los datos semilla incluyen casos para probar la función.
- [ ] `docs/DEMO.md` explica en pasos cómo verla funcionando.
- [ ] `make demo` sigue levantando todo desde cero en una máquina limpia.
- [ ] CI en verde y PR aprobado por ARQ.

---

## 14. Seguridad y secretos

- Ningún secreto en el repositorio. Variables en `.env` (ignorado por git); `.env.example` documenta cada una con valores ficticios.
- Validar toda entrada en la capa Api; el dominio vuelve a validar sus invariantes.
- Límite de intentos en login, cabeceras de seguridad en Nginx y CORS restringido al dominio de la web.
- Ejecutar `govulncheck` y `npm audit` en CI.

---

## 15. Qué no hacer

- No modificar `api/openapi.yaml` si no eres ARQ.
- No editar código generado (`frontend/src/app/api/`, salidas de `sqlc` y `oapi-codegen`).
- No editar migraciones ya mergeadas.
- No hacer `UPDATE` ni `DELETE` sobre `stock_movements`.
- No usar `float32`/`float64` para cantidades ni dinero.
- No poner lógica de negocio en handlers, componentes de Angular ni SQL.
- No hacer push directo a `develop` o `main`.
