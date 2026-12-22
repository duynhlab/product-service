# AGENTS.md

`product-service` owns products, categories and current prices. It is the
platform's price authority at checkout time. Stock and availability belong to
`inventory-service`, and reviews belong to `review-service`. Both appear on
the product detail page as optional read-only enrichments. Product's own
stock surface was removed, schema included. This file holds what is true of
this repository; the shared Go rules live in the
[duynhlab plugin](https://github.com/duynhlab/skills) (`go-*` skills).

## Contract

- **Canonical contract:** [`homelab/docs/api/product.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/product.md);
  shared rules in [`api.md`](https://github.com/duynhlab/homelab/blob/main/docs/api/api.md).
- This repository implements the contract and does not define it. When the two
  disagree, classify the mismatch with
  [Resolving a mismatch](https://github.com/duynhlab/homelab/blob/main/docs/api/README.md#resolving-a-mismatch)
  before changing either side. An implementation that violates the intended
  contract blocks the release tag.
- The contract and this code change together, in one change set or a PR pair;
  designed but undeployed behaviour is marked `Planned` in the contract.
- No route, RPC, payload or error inventory belongs here. Manifests, gateway
  routing, NetworkPolicy and database topology live in
  [homelab](https://github.com/duynhlab/homelab).

## Build, test, lint

CI runs these; a green local run means a green pipeline.

```bash
go build ./...
go vet ./...
go test -race ./...
go test -tags=integration ./internal/core/repository/...   # needs Docker (testcontainers)
golangci-lint run
```

Sonar new-code coverage must be ≥80%. The shared Sonar workflow excludes
`**/cmd/**`, `**/internal/core/database.go`, `**/db/migrations/**` and mocks;
repository code counts through the merged integration coverage, so a new
repository method needs an integration test.

To build against an unreleased `pkg`, add one commented `replace` line per
`pkg` module, as the trailer in `go.mod` shows.

## Architecture

Three layers, dependencies one way: transport (`internal/web/v1/` for the
public HTTP catalog, one internal create and the review and inventory gRPC
clients, `internal/grpc/v1/` for the price RPC that checkout depends on) →
logic (`internal/logic/v1/` for business rules and detail-page assembly) →
core (`internal/core/` for the domain model, Postgres repository and Valkey
cache-aside reads).

This service is both a gRPC server and a gRPC client. The server is built by
`github.com/duynhlab/pkg/grpcx`. Client transport stays in the web layer;
logic sees only narrow interfaces, so the detail aggregation can be tested
without a network.

The migration init container reuses the app image with `args: ["migrate"]`.

## Invariants

Rules an implementer can violate at the keyboard.

- **The price RPC deliberately bypasses the cache.** Product is the price
  authority at checkout time, so the answer must be the current row, not a
  possibly-stale copy. Adding it to the cache-aside path would be the single most
  expensive "optimisation" available here.
- **Money converts from float dollars to integer minor units exactly once, at the
  gRPC boundary.** The catalog has no per-product currency column — this is a
  single-currency platform, and the constant says so.
- **The price batch is capped.** The RPC is callable by any in-network workload
  with no gateway in front, so the cap is what stops an oversized query from
  being a denial-of-service amplifier.
- **The cache fails open.** A cache error is treated as a miss and the read
  degrades to the database, so a Valkey outage slows the catalog rather than
  breaking it.
- **The stampede lock is released by compare-and-delete**, so a fetch that
  overran its lock TTL cannot delete a successor's lock. A plain delete
  reintroduces exactly the stampede the lock prevents.
- **List cache keys are hashed over the canonical filter tuple, and the prefix is
  preserved.** Hashing stops a free-text search containing the separator from
  colliding with a different filter set and serving the wrong results; keeping the
  prefix is what lets invalidation still match every variant.
- **Invalidation covers the list cache only.** Single-product entries have no
  invalidation hook and are stale until their TTL. That is a known, documented
  boundary — do not quietly widen it without updating the contract.
- **Availability is inventory's answer, always wired, and soft-fails.** The flag
  that used to gate it was deliberately deleted: a flag whose off position
  silently removes information from a customer-facing page is worse than no flag,
  because "turned off" and "inventory is down" become the same code path.
- **Unknown availability is omitted, never zeroed.** A zero would be
  indistinguishable from genuinely no stock. The storefront treats unknown as
  purchasable on purpose — checkout is where availability is enforced, and it
  fails closed there.
- **There is exactly one availability answer on the detail page.** Never re-add a
  stock block alongside it: two answers with one of them stale is how a caller
  ends up trusting the wrong one.
- **Reviews soft-fail to an empty list and a zero summary** — a review outage must
  not take down a product page.
- **Sort input never reaches `ORDER BY` raw** — it goes through an allowlist with
  a safe fallback.
- **Pooler-safe database settings live in `pkg/dbx`.** One DSN serves the app and
  migrations so both connect identically.
- **`seed` is development-only** and refuses production, and seeds live outside
  the migration chain on purpose — `migrate` runs everywhere, including
  production, and must never insert demo products.
- **The one down migration is hand-applied only.** It is committed for the record
  but unreachable at runtime, because the migrate CLI cannot read an `embed.FS`
  compiled into another binary. It restores shape, not data.
- **Graceful-shutdown ordering is load-bearing:** fail readiness → drain delay →
  HTTP → gRPC `GracefulStop` → cache → pool → OTel last.
- **Metric labels are a bounded enum.** The cache hit/miss counter exists because
  the Redis client's own instrumentation sees GETs, not their semantic outcome.
- **Probe suppression is one contract across spans, RED metrics and logs**, driven
  by the same skip list; a **failing** probe is still recorded. 4xx logs at warn,
  5xx at error.
- **No service-level CORS.** A hardcoded localhost allowlist once turned every
  browser call into a 403 on the cluster. The edge owns CORS.

## Repository map

- `cmd/main.go` — wiring, subcommand dispatch, HTTP + gRPC bootstrap, graceful shutdown
- `config/config.go` — env config and validation
- `internal/web/v1/` — HTTP handlers plus the review and inventory gRPC clients
- `internal/grpc/v1/` — the `ProductService` server
- `internal/logic/v1/` — business rules and the detail-page assembly
- `internal/core/domain/` — models, repository interface, sentinel errors
- `internal/core/repository/` — Postgres implementation
- `internal/core/cache/` — Valkey client, cache-aside with stampede lock, cache metrics
- `db/migrations/` — golang-migrate SQL, embedded
- `db/seed/` — development-only demo seed, embedded separately from migrations
- `middleware/` — tracing and logging only

## Gotchas

- A dead `insufficient stock` sentinel error is still mapped in the HTTP handler
  and can no longer be returned. It is harmless, but do not treat it as evidence
  that this service still knows about stock.

## Contribution workflow

- **Integrate on `dev`.** Branch from `dev`, open the PR into `dev`, and
  squash-merge it once CI is green. `main` only takes release promotions
  ([branching and release](https://github.com/duynhlab/homelab/blob/main/docs/platform/ci-cd/branching-and-release.md)).
  Never push to `dev` or `main` directly.
- **One logical change per PR.** Branch names are `<type>/<short-desc>`
  with a prefix CI accepts: `feat/`, `fix/`, `docs/`, `chore/`, `refactor/`,
  `perf/`, `test/`, `ci/`, `build/`.
- **Commits follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)**
  with the `@commitlint/config-conventional` types: `build`, `chore`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.
  The header is `type(scope): description`: an optional scope, a lower-case
  imperative description, no trailing period, at most 72 characters. Mark a
  breaking change with `!` after the type or scope. The body explains what
  and why, wrapped at 72 characters.
- **Author every commit** as
  `duynhne <108656040+duynhne@users.noreply.github.com>` (pass `--author`;
  agent machines default to the bot) and end the message with exactly one
  trailer, `Co-Authored-By: duynhbot <bot@duynh.me>`. No other attribution
  trailer, issue reference or `@`-mention goes in a commit; put issue links
  in the PR description.
- Agents with the [duynhlab plugin](https://github.com/duynhlab/skills)
  follow its `git-pr` skill and Ship runbook for the rest.
