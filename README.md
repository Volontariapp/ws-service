# ws-service

Real-time service of Volontariapp: pushes domain events to connected clients over Socket.IO and closes the scatter-gather sagas of the platform.

## Overview

- **WebSocket server.** Socket.IO gateway (`src/gateways/app.gateway.ts`). Each authenticated socket joins a room named after its user id; a new connection of the same user disconnects the previous one. Connected users are tracked in Redis.
- **Authentication.** The handshake carries either an internal token (`x-internal-token` header, or `internalToken` query parameter) or an access token (`token` query parameter). In the platform, clients connect through the [`api-gateway`](https://github.com/Volontariapp/api-gateway) WebSocket proxy, which verifies the access token and forwards an internal token.
- **Redis Streams consumer.** Post-processors built on `@volontariapp/post-processors` (`src/post-processors/`) read the event streams of the domains and notify users: the emitter, everyone else, or a single target user depending on the event (likes, comments, badges, impact score, storage results, attendance, job outcomes).
- **Scatter-gather.** For sagas such as account deletion, ws-service waits for the feedback events of every domain (`scatterGather.aggregations` in `config/default.config.json`), keeps the progress in the `gather_state` table, then writes the completion event (`*_successfull` or `*_failed`) to its own `event_queue` outbox, which `outbox-ws` ([`outbox-runners`](https://github.com/Volontariapp/outbox-runners)) publishes. `GatherReaperService` fails gathers still pending after 60 seconds (disabled when `NODE_ENV=test`).
- **Live location sharing.** `src/modules/live`: a `live.position` socket message stores and relays a participant's position for an event; the api-gateway grants and revokes access through internal HTTP endpoints (`PUT /internal/live/grants`, `DELETE /internal/live/grants/:eventId/:userId`). Coordinates are masked in logs.
- **Horizontal scaling.** The Socket.IO Redis adapter (`@socket.io/redis-adapter`) shares rooms and broadcasts between pods.

## Architecture

```mermaid
flowchart LR
    GW[api-gateway] -- WebSocket proxy, x-internal-token --> WS[ws-service]
    GW -- live grants, HTTP --> WS
    GR[(global Redis)] -- domain event streams --> WS
    WS -- Socket.IO --> App[nativapp]
    WS -- gather completion --> PG[(PostgreSQL: event_queue, gather_state)]
    PG -- outbox-ws --> GR
```

### Two Redis connections

| Config key    | Used for                                                                                                  | Local default    |
| :------------ | :-------------------------------------------------------------------------------------------------------- | :--------------- |
| `globalRedis` | Platform Redis: event streams read by the post-processors, and the Socket.IO adapter (`src/main.ts`).    | `localhost:6379` |
| `redis`       | Service Redis (`RedisBridgeModule`): tracked users, live sharing grants, positions and cadence, health check. | `localhost:6380` |

### PostgreSQL

The database (`ms_ws` locally) only holds the outbox tables (`event_queue`, `jobs_outbox`, `job_audit`) and `gather_state`. Migrations live in `src/migrations/`.

## Getting started

### Prerequisites

- Node.js >= 24.14.0
- Yarn 4 (`corepack enable`)
- PostgreSQL and two Redis instances (the local stack is in [`ci-tools`](https://github.com/Volontariapp/ci-tools))
- The key files `certs/internal.pub` and `certs/access.pub` (paths set in `config/default.config.json`)

### Install and run

```bash
yarn install

# Apply the migrations (NODE_ENV=local)
yarn migration:run:local

# Hot reload, NODE_ENV=local (config/local.config.json)
yarn start:local

# Hot reload, NODE_ENV=development
yarn start:dev

# Production build
yarn build
yarn start:prod
```

The service listens on `PORT` (3005 by default) and exposes `GET /health`.

### Tests and checks

```bash
# Unit and integration tests (src/test)
yarn test
yarn test:cov

yarn lint
```

Migration helpers: `yarn migration:generate`, `yarn migration:run:<local|dev|test|prod>`, `yarn migration:revert:<local|dev|test|prod>`.

## Configuration

Configuration is loaded by `@volontariapp/config` from `config/default.config.json`, overridden by `config/<NODE_ENV>.config.json`, then by the environment variables mapped in `config/custom-env-vars.json`. It is validated against `CustomConfig` (`src/config/custom-config.ts`).

| Variable                                  | Config key                            | Default (`default.config.json`) |
| :---------------------------------------- | :------------------------------------ | :------------------------------ |
| `PORT`                                    | `port`                                | `3005`                          |
| `LOGGER_LEVEL`, `LOGGER_FORMAT`           | `logger.level`, `logger.format`       | `info`, `text`                  |
| `DB_HOST`, `DB_PORT`                      | `db.host`, `db.port`                  | `localhost`, `5436`             |
| `DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`   | `db.username`, `db.password`, `db.database` | `user`, `password`, `ms_ws` |
| `DB_MAX_POOL_SIZE`, `DB_SSL`              | `db.maxPoolSize`, `db.ssl`            | `10`, `false`                   |
| `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`, `REDIS_DB` | `redis.*` (service Redis) | `localhost`, `6380`, `password`, `0` |
| `GLOBAL_REDIS_HOST`, `GLOBAL_REDIS_PORT`, `GLOBAL_REDIS_PASSWORD`, `GLOBAL_REDIS_DB` | `globalRedis.*` (platform Redis) | `localhost`, `6379`, `password`, `0` |
| `AUTH_INTERNAL_PUBLIC_KEY_PATH`           | `auth.internalPublicKeyPath`          | `certs/internal.pub`            |
| none                                      | `auth.accessTokenPublicKeyPath`       | `certs/access.pub`              |
| `POST_PROCESSOR_GROUP_NAME`               | `postProcessor.groupName`             | `post-processor-ws`             |
| `POST_PROCESSOR_BATCH_SIZE`               | `postProcessor.batchSize`             | `1`                             |
| `POST_PROCESSOR_BLOCK_TIMEOUT`            | `postProcessor.blockTimeout` (ms)     | `5000`                          |
| `POST_PROCESSOR_IDEMPOTENCY_TTL_SECONDS`  | `postProcessor.idempotencyTtlSeconds` | `86400`                         |
| `POST_PROCESSOR_MAX_RETRIES`              | `postProcessor.maxRetries`            | `3`                             |
| `POST_PROCESSOR_RETRY_DELAY_MS`           | `postProcessor.retryDelayMs`          | `1000`                          |
| `SCATTER_GATHER_AGGREGATIONS`             | `scatterGather.aggregations`          | see `config/default.config.json` |

Each aggregation names a `trigger` event, the feedback events it `expects`, and the `successEvent` and `failureEvent` to emit.

## Project structure

```text
src/
├── adapters/          # Socket.IO Redis adapter
├── config/            # CustomConfig, AppConfigService, TypeORM data source
├── core/              # gather state repository and services, reaper, socket tracking
├── gateways/          # AppGateway (connection, authentication) and NotificationService
├── modules/live/      # live location sharing: socket gateway, internal HTTP controller, Redis repositories
├── post-processors/   # stream consumers by domain (users, events, posts, storage, jobs) and gather base classes
├── migrations/        # TypeORM migrations
├── test/              # unit and integration tests
└── main.ts
```

More detail (in French): [ARCHITECTURE.md](ARCHITECTURE.md).

## CI/CD

GitHub Actions (`.github/workflows/ci.yml`) builds and tests the service against databases started in CI (after running the migrations), runs the shared security scan, checks that no temporary package versions are pinned, and builds and pushes the Docker image with the shared `ci-tools` workflow. Deployment to the K3s cluster goes through the [`deploy`](https://github.com/Volontariapp/deploy) repository (ArgoCD).

## Related repositories

- [`api-gateway`](https://github.com/Volontariapp/api-gateway): WebSocket proxy and live grants
- [`outbox-runners`](https://github.com/Volontariapp/outbox-runners): `outbox-ws` publishes the gather completions
- [`post-processors-runner`](https://github.com/Volontariapp/post-processors-runner): domain consumers that emit the feedback events awaited by the gathers
- [`nativapp`](https://github.com/Volontariapp/nativapp): the mobile client
- [`npm-packages`](https://github.com/Volontariapp/npm-packages): `@volontariapp/messaging` (event and WebSocket types, gather registry), `post-processors`, `outbox`, `auth`
- Organization: [github.com/Volontariapp](https://github.com/Volontariapp)
