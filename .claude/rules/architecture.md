# Architecture Patterns

## Backend (NestJS)

- **NestJS Modules** — features organized by domain modules (one module per domain)
- **Service Layer**: all business logic in injectable Service classes
- **Controller Layer**: thin controllers — validate input via DTOs, delegate to services, return responses
- **Repository Pattern**: not used — rely on Prisma Client directly in services
- **Guards**: authorization logic via NestJS Guards + CASL
- **Interceptors**: cross-cutting concerns (logging, response transformation, caching)
- **Pipes**: input transformation and validation via `ValidationPipe` + `class-transformer`
- **Events**: side effects via `EventEmitter2` or CQRS `CommandBus`/`QueryBus`

## Frontend (Next.js)

- **Next.js App Router** — file-based routing with React Server Components (RSC) by default
- **Domain Organization**: features organized by domain in `app/` directory
- **Server Components**: default choice — fetch data directly, no client JS overhead
- **Client Components**: `'use client'` only when needed (interactivity, browser APIs, hooks)
- **Data Fetching**: TanStack Query for client-side server state; `fetch()` in Server Components
- **Client State**: Zustand for global UI state that doesn't belong on the server

## API Communication

- **REST API** between Next.js and NestJS
- **OpenAPI/Swagger** — auto-generated from NestJS decorators (`@nestjs/swagger`)
- **DTOs** shared via `packages/shared` — single source of truth for request/response shapes
- **Validation**: `class-validator` + `class-transformer` on backend; Zod on frontend

## Database

- Every DB structure change → new Prisma migration (`npx prisma migrate dev`)
- Every DB data change → update seed file (`prisma/seed.ts`)
- Prefer Prisma Client over raw SQL (`$queryRaw` only when necessary)
- Prefer Prisma `include`/`select` over manual joins
- Prefer Prisma `include` for eager loading (N+1 prevention)
- Prefer Prisma cursor or offset pagination over manual implementations
- Use Prisma transactions for multi-step atomic operations

## Queue / Async Processing

- **BullMQ** with Redis for background jobs
- Jobs dispatched from Services, processed by Processors (`@Processor` decorator)
- Bull Board for queue monitoring in development

## Performance

- **Node.js** event-loop — avoid blocking operations, use async/await throughout
- **Redis** — caching (`@nestjs/cache-manager`), sessions, BullMQ queues
- **PostgreSQL** with proper indexing
- **Next.js ISR/SSG** for static content optimization; `revalidate` tags for on-demand ISR

## Development Tools

- **Prisma Studio** — database GUI (`npx prisma studio`)
- **Swagger UI** — API documentation (auto-generated, available at `/api/docs`)
- **ESLint + Prettier** — code quality and formatting
- **Vitest** — unit and integration testing
