# Clerk, Prisma, and Neon Integration Facts

Type: research
Status: resolved

## Question

What current integration facts must the architecture decision account for across Clerk authentication, Prisma/Postgres, Neon, the Express backend, and Vite deployment?

## Answer

Research checked against official documentation on 2026-12-20. The repository currently locks Express 5.2.1, React/React DOM 19.2.7, and Vite 8.1.4. Clerk, Prisma, their adapters, and any Neon client are not in `package-lock.json`; their versions and any version-specific integration choices remain to be selected. No application code was changed.

### Clerk identity and Express API

- The current Clerk Express SDK is `@clerk/express`. Install `clerkMiddleware()` before other Express middleware; it reads session JWTs from request cookies/headers and attaches an auth object. Use `getAuth(req)` inside API routes to make explicit 401 authentication and authorization decisions. `requireAuth()` is deprecated for new route protection. Auth middleware makes request state available; it does not make every route protected automatically. [Express quickstart](https://clerk.com/docs/expressjs/getting-started/quickstart), [middleware reference](https://clerk.com/docs/expressjs/reference/clerk-middleware), [SDK overview](https://clerk.com/docs/expressjs/reference/overview)
- Database ownership should be derived on the server from the verified Clerk `userId` returned by `getAuth`, not from a browser-submitted owner ID. A local user/profile row is an application decision, not an automatic Clerk-to-Postgres sync. Clerk advises against syncing user data unless the app needs it; webhook synchronization is eventually consistent, can fail/retry, and events can be duplicated or out of order. If syncing is chosen, handle those conditions idempotently and store Clerk's user ID as the external identifier. [Clerk webhook syncing guide](https://clerk.com/docs/guides/development/webhooks/syncing)

### React/Vite session and token handling

- Clerk's current React setup uses `<ClerkProvider>` at the app entry point and `useAuth()` for auth state and `getToken()`. Current React docs use `@clerk/react`; Clerk's setup guide notes older Core 2 projects use `@clerk/clerk-react`, so follow the SDK generation actually selected rather than mixing package generations. [React provider reference](https://clerk.com/docs/react/reference/components/clerk-provider), [React `useAuth()` reference](https://clerk.com/docs/react/reference/hooks/use-auth), [Clerk setup guide](https://clerk.com/docs/react/getting-started/quickstart)
- For same-origin frontend/API requests, Clerk says the browser sends the session cookie automatically. For a cross-origin API, request a current session token with `getToken()` and send it as `Authorization: Bearer <token>`; await the promise rather than storing a long-lived copy in app state. The API must still verify the incoming token and enforce authorization. [Authenticated requests guide](https://clerk.com/docs/react/guides/development/making-requests), [Express `getAuth()` reference](https://clerk.com/docs/expressjs/reference/get-auth)
- In production, configure Express `authorizedParties` with the trusted frontend origins; Clerk recommends this allowlist to protect against subdomain cookie-leaking/CSRF risks. [Clerk production deployment guide](https://clerk.com/docs/guides/development/deployment/production), [middleware options](https://clerk.com/docs/expressjs/reference/clerk-middleware)

### Prisma and Neon Postgres

- Neon is PostgreSQL-compatible; its generated connection URL includes credentials and requires SSL/TLS. Neon recommends the pooled endpoint (hostname contains `-pooler`) for application/web workloads and direct connections for migrations and operations needing a continuous session. PgBouncer uses transaction pooling, so session state such as `SET`, `LISTEN/NOTIFY`, and session-level advisory locks is not suitable on the pooled connection. [Neon connect guide](https://neon.com/docs/connect/connect-from-any-app), [Neon pooling guide](https://neon.com/docs/connect/connection-pooling)
- The Prisma Neon guide currently documents a PostgreSQL datasource and Neon URLs; its Prisma ORM v6-specific setup uses the pooled `DATABASE_URL` for runtime with `@prisma/adapter-neon` and a direct `DIRECT_URL` for Prisma CLI commands in `prisma.config.ts`. Because Prisma/adapter packages are absent from this repository and the Neon-specific guide is explicitly v6, confirm the chosen Prisma major and adapter setup before implementing; do not assume the v6 config is interchangeable with a different major. [Prisma ORM v6 Neon guide](https://www.prisma.io/docs/orm/v6/overview/databases/neon)
- Use Prisma Migrate's `migrate dev` for development only; production/staging should apply committed migrations with `prisma migrate deploy` from CI/CD. It applies pending migrations rather than generating them. Keep production database credentials in the deployment/CI secret store, and ensure the deployment pipeline actually has the Prisma CLI available. [Prisma development/production workflow](https://www.prisma.io/docs/orm/v7/prisma-migrate/workflows/development-and-production), [Prisma deployment guide](https://www.prisma.io/docs/orm/v7/prisma-client/deployment/deploy-database-changes-with-prisma-migrate)
- Neon branches can isolate development, test, and preview databases, but are copy-on-write clones of parent data. Treat previews as potentially containing parent data; use sanitized data or schema-only branching where appropriate. [Neon branching guide](https://neon.com/docs/introduction/branching)

### Deployment and environment configuration

- Keep Clerk publishable and secret keys distinct: publishable keys (`pk_test_`/`pk_live_`) initialize the browser provider; secret keys (`sk_test_`/`sk_live_`) belong only in the backend environment. Clerk production uses production-instance keys, production domain/DNS settings, and production OAuth credentials as applicable. Never put the secret key or database URLs in frontend configuration. [Clerk production deployment guide](https://clerk.com/docs/guides/development/deployment/production)
- Vite exposes `VITE_*` variables to bundled client code and statically substitutes them at build time. `VITE_CLERK_PUBLISHABLE_KEY` is appropriate for the public key; `CLERK_SECRET_KEY`, `DATABASE_URL`, `DIRECT_URL`, and any webhook signing secret must remain server/CI secrets without the `VITE_` prefix. Build with the correct environment values for each deployment target. [Vite env variables and modes](https://vite.dev/guide/env-and-mode)
- A provider-neutral configuration set is therefore: frontend `VITE_CLERK_PUBLISHABLE_KEY` and API base URL; backend `CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, and pooled `DATABASE_URL`; direct `DIRECT_URL` for Prisma CLI/migrations when the selected Prisma version needs it; and a webhook signing secret only if webhook synchronization is implemented. Use separate development/production values and deploy-time environment configuration. The repository does not yet select a hosting provider, so platform-specific build/start/health-check behavior remains an architecture decision.

## Repository / branch context

Findings are recorded in [Ganesh-Kumatole/study-assistant, branch `research/clerk-prisma-neon-facts`](https://github.com/Ganesh-Kumatole/study-assistant/tree/research/clerk-prisma-neon-facts). This branch contains only the research ticket update; no map or unrelated tickets were changed.
