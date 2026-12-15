# 0001 — Java and Spring Boot instead of the planned NestJS stack

**Status:** accepted

## Context

The system was fully designed before it was built, and the original design was not the one that shipped.

The planned stack was a Turborepo monorepo:

```
apps/
  api/        NestJS — offer pipeline, queue, integrations
  web/        Next.js — public storefront + admin
packages/
  db/         shared Supabase types and client
  templates/  React template for the offer image
```

with BullMQ and Redis for the job queue, Supabase for Postgres and storage, and a `StoreAdapter` interface with one implementation per marketplace.

That plan was detailed down to phases, data model and per-store affiliate-link rules. It was not a sketch.

## Decision

The system was built in **Java with Spring Boot**, on PostgreSQL and Redis, deployed with Docker Compose. The pipeline design survived almost unchanged — the adapter-per-store shape, the queue, the short-code redirect and the click tracking all made it across. What changed was the language and the framework underneath them.

The NestJS plan is kept in the application repository rather than deleted, because a design that was rejected is part of the record.

## Rationale

**The plan was drawn for a smaller system than the one that now exists.**

The original goal was a lean personal tool: paste a link, get a formatted offer, send it to my own groups. For that, a quick monorepo with a job library is the right shape — the fastest path from idea to something that works.

The scope moved while it was being built. Each step added weight: three stores with different affiliate rules, scheduling constraints per rule, failures that had to be recoverable rather than retried blindly. At some point it stopped being a tool for one operator and became something worth selling to other people.

That shift changed the requirements, not the feature list. A product serving multiple accounts needs isolation between their data, credentials held in a way that survives scrutiny, and failures that surface instead of disappearing. Those are not things to retrofit onto a stack chosen for speed of first draft.

Java and Spring Boot were chosen for that version, for three reasons:

- **It is the stack I work in daily.** Building a commercial system in the same stack as my professional work means the two compound rather than compete for attention.
- **It is the stack I am aiming at.** I intend to work as a backend engineer in Java, and deliberate practice in the target stack is worth more than breadth across stacks I am not going to be hired for.
- **I am faster and more careful in it.** This had to run in production, not serve as a study exercise. Where correctness mattered most — concurrency in the dispatcher, transaction boundaries around external calls — I make fewer mistakes in Java than I would in a stack I know less well.

The third reason is the one most often left unsaid, and it is a real engineering argument. A stack you know well is a stack whose failure modes you have already met.

## Consequences

**The frontend split from the backend.** The monorepo was the plan's main structural idea — shared types between `api` and `web` from a single `packages/db`. Java on the backend ends that. The panel and the storefront are separate deployments and the contract between them is the HTTP API, not a shared type package.

**Supabase became plain Postgres.** The plan leaned on Supabase for database, auth and storage together. The implementation runs Postgres directly, with row level security and composite keys written by hand.

**BullMQ became a Spring scheduler.** The queue became `DispatchScheduler` on a 60-second tick with its own policy object, rather than a Redis-backed job library.

**The design work carried over anyway.** Doing the full design first and changing the stack second cost less than it looks like, because what the plan actually fixed — the pipeline stages, the data model, the per-store rules — was language-independent. That is an argument for designing before choosing a framework, not against it.
