# wang-jobs-redis (opt-in package)

Single-primary Redis-backed jobs, independent of the root in-memory
`wang-jobs` package. Own manifest and exact lock for
[wang-redis c9b0811](https://github.com/neko233-com/wang-redis/commit/c9b0811202bae01f45d86691a7221a3214296a75).
No dependency is added to the root package.

## Contract

Use a reserved, stable queue namespace of 1–96 ASCII letters/digits,
colon, underscore or hyphen. Configure capacity 1–4096 and attempts 1–1000;
all callers to that namespace must use identical configuration. The queue
reserves seven explicit Redis keys with suffixes meta, payload, state, attempt,
token, ready and lease. Do not manipulate these keys, evict them, reset
the meta token or use a shared unrelated namespace. Configure and operate the
Redis server separately; importing this package does not contact a service.

- `NewStore(namespace, capacity, maxAttempts)` validates policy locally.
- `Enqueue(client, store, key, payload, delayMs)` is atomic and idempotent
  for the same key and payload; conflicting payload returns conflict.
  Keys 1–128 ASCII identifier bytes, UTF-8 payload ≤16 KiB, delay 0–7 days.
  Terminal jobs retain their key and capacity until explicitly forgotten.
- `Claim(client, store, leaseMs)` atomically refreshes at most 64 expired
  leases, then claims the earliest ready job (lexicographic key tie-break).
  If additional expired leases remain, returns `maintenance` instead of
  claiming out of deadline order; call Claim again explicitly. An expired
  attempt consumes its attempt count; at max attempts it becomes Failed.
  Lease range 1 ms–24 hours. Empty queue returns `Ok=true, Claimed=false`.
- `Ack(client, store, key, token)` succeeds only on the current unexpired
  lease token; an expired or superseded token cannot acknowledge a job.
- `Nack(client, store, key, token, retryDelayMs)` requires the same current
  unexpired lease, and schedules an explicit 0–7 day retry or terminal Failed
  at the attempt limit. No automatic retry/backoff.
- `Renew(client, store, key, token, leaseMs)` requires the current unexpired
  lease, preserves token and attempts and cannot shorten the absolute expiry.
  Returns `Code="renewed"` and the new server millisecond `ExpiresAt`.
- `Forget(client, store, key)` removes terminal Completed/Failed entries only,
  releasing capacity/idempotency key, without resetting the persistent token
  counter. A newly enqueued reuse of the key receives a larger fencing token.

Time comes from Redis TIME, clamped to the previously observed nondecreasing
server milliseconds stored in meta. No claim of clock synchronization after
a failed-over or data-losing primary. Queue-wide fencing tokens are exact
decimal strings: increment with Redis HINCRBY, then HGET to avoid Lua double
rounding. Invalid or missing metadata fails closed; the counter cannot wrap
or reset silently. Callers must enforce monotonic fencing at their downstream
resource; tokens do not provide authentication.

All server operations use single-primary atomic Lua scripts with explicit
keys. Redis script errors do **not** roll back writes. `UnknownOutcome=true`
on transport/server-script/malformed reply or detected corruption; do not
replay unknown writes automatically. Only the caller can reconcile outcomes.
This package does not implement a quorum lock, cluster/failover management,
durable broker delivery, persistence configuration, exactly-once semantics,
automatic reconnect, authentication/TLS or crash-recovery verification.
Backing data survives across clients on the same running Redis service;
crash durability depends on the deployment, not this API.

## Verify (2026-12-29)

```sh
cd redis
wang get .
wang check .
wang test tests --strict -j 1
wang test tests --native --strict -j 1
```

Current Mac arm64 compiler: strict consumer check single-owner OK and
2/2 VM/native each. Standalone `integration/JobsRedis.wang` passed VM and
native AOT against an explicitly PID-verified isolated local Redis 8.0.2
process (16 MiB maxmemory/no persistence, random loopback port). Two
independent client workers start claims against the same job, exactly one
wins; delay, idempotency, capacity-policy mismatch, stale ack, expiry/retry,
attempt exhaustion, exact fencing above 2^53 and corrupt counter rejection
verified. No production throughput, restart durability or other-platform
acceptance. Test process and scratch removed.

中文：同仓库可选 Redis 子模块；根包仍无依赖。真实本机 Redis 双客户端
竞争唯一领取、延迟任务、幂等键、租约超时、陈旧令牌、重试上限和超过 2^53
的精确 fencing 已验证。不等于集群高可用、崩溃持久化、分布式共识或 exactly-once。

## Lifecycle and multi-module receipt (2026-12-29)

The public initial subpackage stage
[26913afa6eddbb5e1948a060f8a24b32a8d60e8f](https://github.com/neko233-com/wang-jobs/commit/26913afa6eddbb5e1948a060f8a24b32a8d60e8f)
was installed in an independent temporary consumer using:

```toml
[dependencies]
jobs = { git_package = { origin = "https://github.com/neko233-com/wang-jobs", branch = "main", subdir = "redis" } }
```

With `wang get . --install jobs --commit <reviewed full commit>`, the actual
initial public commit generated a v3 lock for subdir redis at that exact SHA
and transitive Wang Redis root dependency at
[c9b0811202bae01f45d86691a7221a3214296a75](https://github.com/neko233-com/wang-redis/commit/c9b0811202bae01f45d86691a7221a3214296a75).
Strict single-owner check, VM and standalone native AOT consumer passed.
Temporary app removed; reusable exact dependency cache retained. The newer
lifecycle APIs require the reviewed commit containing this stage.

Child package and integration strict ownership check passed; local strict
VM/native tests 2/2 each. Both `JobsRedis.wang` and `LifecycleRedis.wang`
passed VM and standalone native AOT in another disposable PID-verified
Redis 8.0.2 instance (16 MiB/no persistence/loopback). Two distinct clients
verified current-vs-stale renew/Nack, non-shrinking renewed expiry, delayed
retry and attempt exhaustion, terminal-only Forget releasing full capacity,
key reuse with a strictly larger fencing token and expired lease rejection.
Process and scratch removed. No cluster, cross-primary, crash persistence,
consensus, real external service or platform-complete guarantee.

[Generated bilingual API HTML](docs/API.html) covers all seven exported
functions. Regenerate inside this subpackage with `wang run tools/GenerateApi.wang`.
