---
name: wang-jobs
description: "Use bounded single-owner job scheduling and optional Redis fenced queue."
---

<!-- wang-library-agent-skill:v1 -->
# wang-jobs

Use the exact package API, not a guessed standard-library equivalent.

- Package: `wang-jobs`, manifest version `0.1.0`, entry `src/Lib.wang`.
- Source revision: `fcb763b26bc242631c23372832fa0d1b92e8a76c` (reviewed source, not a release tag).
- Catalog source evidence: `9e859514dd78da662d1b3683c13a58990ba053c9` (historical proof may differ from the source revision).
- Declared dependency aliases: none. Preserve a checked lock and the configured shared cache.
- Read `wang.toml`, `src/Lib.wang`, and `README.md` before implementing a consumer; exact signatures and limitations live there. Relative imports are case-sensitive.
- For a new consumer, the named-ref descriptor is `Jobs = { git = "https://github.com/neko233-com/wang-jobs", branch = "main" }` under `[dependencies]`. Verify the resolved commit against the source you reviewed and retain its exact lock. Import with `import Jobs;`. Do not silently update an existing lock.

## Choose the API

`NewQueue`, `Enqueue`, `Dequeue`, `Renew`, `Ack`, `Nack`, `Forget`

- Root package is in-memory; use current token to acknowledge, renew or retry. For opt-in distributed single-primary Redis use separate redis/ manifest and lock, read redis/README.md.
- For redis/ use NewStoreBounded or the 5s default, ConnectLocalAuthenticated only for trusted loopback ACL, and inspect UnknownOutcome before explicit reconnect/reconciliation. Read redis/.agents/skills/wang-jobs-redis/SKILL.md; the root package remains independent.

## Boundaries

- No automatic replay; lease fencing is not exactly-once or durable/HA delivery. Redis integration is single-primary with reserved keys, not cluster/failover.

## Local validation

- Owner-safe root source migration: strict ownership check and 7/7 VM tests actual with CWANG=0 Mac primary development compiler b7c9c8a64b3e. Test list and eight module-level API entries unchanged. No service/native/release acceptance claimed.

- Start with `wang check .`; run only the affected existing test group(s): `tests/Jobs.test.wang`.
- Example from repo root: `wang test tests/Jobs.test.wang --strict -j 1` and `wang test tests/Jobs.test.wang --strict --native -j 1`. These are commands, not new verification receipts. Use only the changed test group during development; use explicit synthetic/local service fixtures and remove only owned scratch processes/files.
- If the checked compiler or dependency rejects older syntax, migrate intentionally with tests; never disable ownership to hide a diagnostic. Do not claim TLS, live service, platform or production acceptance beyond actual evidence.
