# ADR-002: Reparto de datos entre PostgreSQL y MongoDB

- Estado: Aceptado
- Fecha: 2026-12-09
- Tarea: S0-02

## Contexto

El sistema maneja datos transaccionales críticos (stock, costos, dinero) y datos de volumen alto o forma variable (auditoría, alertas, ventas crudas del POS, snapshots de reportes). Necesitamos garantías ACID para los primeros y flexibilidad/TTL para los segundos.

## Decisión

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

Reglas:

1. **Todo lo que afecte stock, costo o dinero va en PostgreSQL dentro de una transacción.** MongoDB nunca es fuente de verdad del stock.
2. Las salidas de stock bloquean la fila de saldo (`SELECT … FOR UPDATE`); `stock_movements` es de solo inserción.
3. Cantidades y dinero en `NUMERIC(18,4)` (Go: `shopspring/decimal`), nunca `float`.
4. PostgreSQL: tablas en `snake_case` y plural, claves `UUID DEFAULT uuidv7()`, migraciones con `golang-migrate`. MongoDB: colecciones en `snake_case`, campos en `camelCase`, índices declarados en código al arrancar.
5. Las consultas SQL viven en `backend/queries/` y se generan con `sqlc`.

## Alternativas consideradas

- **Solo PostgreSQL (JSONB):** simplifica la operación, pero el TTL nativo y el volumen de auditoría/ventas crudas encajan mejor en MongoDB sin cargar la base transaccional.
- **Solo MongoDB:** no ofrece el mismo nivel de garantías transaccionales y de bloqueo por fila que exige el stock.

## Consecuencias

- Una operación que escribe en ambas bases no es atómica entre ellas: la auditoría y las alertas se registran después del commit en PostgreSQL y deben ser reintentables; un fallo en Mongo nunca revierte ni corrompe el stock.
- Se opera y respalda dos motores; `deploy/` define ambos servicios y el endpoint `/health` reporta el estado de cada uno.
