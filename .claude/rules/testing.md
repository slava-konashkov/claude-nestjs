# Testing Rules

## Prisma Model Testing Policy

**DO NOT** create unit tests for Prisma-generated models or basic CRUD operations.

Rationale:
- Prisma's generated client is extensively tested by the Prisma team
- Testing basic `findMany`, `create`, `update`, `delete` provides no value
- Models are excluded from coverage metrics

What NOT to test:
- Basic CRUD operations via Prisma
- Simple Prisma relations
- Generated TypeScript types
- Factory/seed data creation without custom logic

Exceptions — What TO test:
- Custom service logic that orchestrates Prisma calls
- Complex queries with business rules
- Transaction logic and rollback behavior
- Observer/event side effects

Where to test model functionality instead:
- Integration tests via HTTP endpoints (Supertest)
- Service unit tests with mocked Prisma client
- E2E tests for full user flows (Playwright)

## Framework & Tools

- **Vitest** — BDD-style syntax (`describe()` + `it()` + `expect()`)
- **Supertest** — HTTP integration testing for NestJS endpoints
- **Testing Library** — React component testing (`@testing-library/react`)
- **Playwright** — E2E browser testing (via `qa` agent)
- **Prisma Mock** — `vitest-mock-extended` or `@prisma/client/testing` for unit tests

## Test Structure

```
apps/api/
└── src/
    └── feature/
        ├── feature.service.spec.ts   # Unit tests
        └── feature.e2e-spec.ts       # Integration tests (Supertest)

apps/web/
└── src/
    └── components/
        └── Component.test.tsx         # Component tests

tests/e2e/                             # Playwright E2E tests (root level)
```

## Running Tests

All tests run in Docker.

```bash
docker compose exec api npm test                          # unit tests (Vitest)
docker compose exec api npm run test:cov                  # with coverage
docker compose exec api npm run test:e2e                  # integration tests (Supertest)
docker compose exec web npm test                          # frontend component tests
```

## Test Configuration

- **Database**: Separate test database, reset between test runs
- **Environment**: `.env.test` with testing-specific settings
- **Mocking**: Mock Prisma client for unit tests; real DB for integration tests

## Writing Tests

```typescript
import { describe, it, expect, beforeEach, vi } from 'vitest';

describe('CreatePostService', () => {
  let service: CreatePostService;

  beforeEach(() => {
    service = new CreatePostService(mockPrisma, mockEventEmitter);
  });

  it('creates a post with valid data', async () => {
    const result = await service.execute(validDto, mockUser);

    expect(result).toMatchObject({ title: validDto.title });
  });

  it('throws when user has no permission', async () => {
    await expect(service.execute(validDto, unprivilegedUser))
      .rejects.toThrow(ForbiddenException);
  });
});
```

### Testing NestJS Endpoints (Supertest)

```typescript
import { INestApplication } from '@nestjs/common';
import * as request from 'supertest';

describe('POST /posts', () => {
  let app: INestApplication;

  beforeEach(async () => {
    app = await createTestApp();
  });

  it('creates a post', async () => {
    const response = await request(app.getHttpServer())
      .post('/posts')
      .set('Authorization', `Bearer ${token}`)
      .send(validPayload)
      .expect(201);

    expect(response.body).toMatchObject({ title: validPayload.title });
  });
});
```

## Architectural Testing

Enforced rules via dedicated arch test file:
- No `console.log` in production code (use NestJS `Logger`)
- Services must be `@Injectable()`
- Controllers must use DTOs for request body
- No direct Prisma calls in controllers
