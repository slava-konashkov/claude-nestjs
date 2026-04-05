# TypeScript & NestJS Code Style

## Strict TypeScript

- All files must use TypeScript (`strict: true` in tsconfig)
- Explicit return types required on all functions and methods
- No `any` type — use `unknown` with type guards, or proper generics
- Use `===` instead of `==` (strict comparisons)
- Use modern ES features: optional chaining (`?.`), nullish coalescing (`??`), `at()`
- Prefer `const` over `let`, never use `var`
- Trailing commas in multiline arrays, objects, and parameters

## Class Organization

Specific order for class members:
1. Static properties
2. Instance properties
3. Constructor
4. Public methods
5. Private/protected methods

## NestJS Conventions

- Modules organize features by domain — one module per domain area
- Controllers are **thin**: receive request → validate via DTO → delegate to service → return response
- Services contain **all business logic** — no logic in controllers
- DTOs with `class-validator` decorators for all input validation
- Use `@Injectable()` and constructor-based dependency injection
- Guards for authorization, Interceptors for cross-cutting concerns
- `ValidationPipe` with `whitelist: true, forbidNonWhitelisted: true` globally
- Never access `req.user` without proper typing via `@CurrentUser()` decorator

## Prisma Conventions

- Use Prisma Client methods — never raw SQL unless `$queryRaw` is unavoidable
- Use `select`/`include` to control what data is loaded (prevent over-fetching)
- Use `prisma.$transaction()` for multi-step atomic operations
- Prefer `findUnique` over `findFirst` when querying by unique fields
- Use `upsert` for create-or-update patterns

## Next.js / React Conventions

- App Router with **Server Components by default** — no `'use client'` unless required
- `'use client'` only for: state (`useState`), effects (`useEffect`), event handlers, browser APIs
- Use `loading.tsx` and `error.tsx` for loading/error boundaries
- Prefer `<Link>` over `<a>` for internal navigation
- Use `next/image` for all images (optimization)
- Use TanStack Query for all client-side data fetching/mutation
- Prefer server actions over API routes for simple mutations in Next.js 14+

## Code Quality Tools

| Tool | Purpose | Config |
|------|---------|--------|
| ESLint | Linting | `@typescript-eslint` + NestJS rules |
| Prettier | Formatting | Project-wide `.prettierrc` |
| TypeScript | Type checking | `strict: true`, `noUncheckedIndexedAccess: true` |
| Husky + lint-staged | Pre-commit | Auto-lint and format staged files |
