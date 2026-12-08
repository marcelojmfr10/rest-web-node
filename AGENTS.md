# AGENTS.md — 07-RestWeb

API REST de TODOs con Express, arquitectura limpia, Prisma y archivos estáticos.

## Stack

- Express 5.1.0
- TypeScript 5.8.3
- Prisma 6.6.0
- Jest 29.7.0

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm run dev` | `tsnd --respawn --clear src/app.ts` |
| `pnpm run build` | `rimraf ./dist && tsc && npm run prisma:migrate:prod` |
| `pnpm start` | `npm run build && node dist/app.js` |
| `pnpm run prisma:migrate:prod` | `prisma migrate deploy` |
| `pnpm run prisma:migrate:test` | `dotenv -e .env.test -- npx prisma migrate deploy` |
| `pnpm test` | `npm run prisma:migrate:test && jest` |
| `pnpm run test:watch` | `npm run prisma:migrate:test && jest --watch` |
| `pnpm run test:coverage` | `npm run prisma:migrate:test && jest --coverage` |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/domain/` | DTOs, entidades, contratos, errores, casos de uso |
| `src/infraestructure/` | Implementaciones de datasource y repositorio |
| `src/presentation/` | Server, rutas y controllers |
| `src/app.http.ts · app.http2.ts` | Ejemplos HTTP/1 y HTTP/2 |
| `keys/` | Certificados de desarrollo para HTTP/2 |
| `tests/` | Servidor de pruebas |

## Arquitectura

- Arquitectura limpia: `domain` (entidades, contratos, casos de uso) ← `infrastructure` (implementaciones) ← `presentation` (HTTP).
- Inyección manual en `presentation/todos/routes.ts`.
- `controller.ddd.ts` usa casos de uso.

## Convenciones

- Recurso nuevo: contrato en domain → impl → controller → routes.

## Precauciones

- La carpeta se llama `infraestructure` (así en el código).
- `keys/` contiene claves solo para desarrollo.
- Tests usan `.env.test`.
- Variables de entorno: `PORT`, `PUBLIC_PATH`, `POSTGRES_URL`, `POSTGRES_USER`, `POSTGRES_DB`, `POSTGRES_PORT`, `POSTGRES_PASSWORD`, `NODE_ENV`, `DEBUG`, `DOTENV_KEY`, `PRISMA_QUERY_ENGINE_LIBRARY`, `PRISMA_DISABLE_WARNINGS`, `PRISMA_CLIENT_ENGINE_TYPE`, `DOTENV_CONFIG_DEBUG`, `PRISMA_QUERY_ENGINE_BINARY`, `PRISMA_CLIENT_DATA_PROXY_CLIENT_VERSION`, `PRISMA_CLIENT_GET_TIME`, `NO_COLOR`. No versionar valores reales.

Más detalle en [README.md](./README.md).
