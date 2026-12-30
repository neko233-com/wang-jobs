# wang-jobs-redis (opt-in package)

Single-primary Redis-backed jobs, independent of the root in-memory
`wang-jobs` package. Own manifest and exact lock for
[wang-redis 12e245c](https://github.com/neko233-com/wang-redis/commit/12e245c2157366ceee25e6de001748e82aaf1411).
No dependency is added to the root package.

## Contract

Use a reserved, stable queue namespace of 1–96 ASCII letters/digits,
colon, underscore or hyphen. Configure capacity 1–4096 and attempts 1–1000;
all callers to that namespace must use identical configuration. The queue
reserves seven explicit Redis keys with suffixes meta, payload, state, attempt,
token, ready and lease. Do not manipulate these keys, evict them, reset
the meta token or use a shared unrelated namespace. Configure and operate the
Redis server separately; importing this package does not contact a service.

- `NewStore(namespace, capacity, maxAttempts)` validates policy locally and uses a 5-second script dispatch deadline. `NewStoreBounded(namespace, capacity, maxAttempts, timeoutMs)` chooses 1–60,000 ms. Use a separate idle single-owner Redis connection with explicit trusted localhost `Redis.ConnectLocalAuthenticated` where authentication is required.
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

All server operations use a single reviewed fixed Lua script in the exact pinned Redis package, with seven explicit scoped keys and six allowlisted operations. Requests and replies are bounded to 64 KiB; one dispatch deadline is not reset on each I/O. Redis script errors do **not** roll back writes. `UnknownOutcome=true`
on transport/server-script/malformed reply or detected corruption after attempted dispatch; the owner closes. Local prevalidation or already closed owner returns a known failure without sending. Never replay unknown writes automatically. Only the caller can reconcile outcomes.
This package does not implement a quorum lock, cluster/failover management,
durable broker delivery, persistence configuration, exactly-once semantics,
automatic reconnect, remote/TLS authentication or crash-recovery verification. Trusted loopback ACL auth is available through the pinned Redis client.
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

[Generated bilingual API HTML](docs/API.html) covers all eight exported
functions. Regenerate inside this subpackage with `wang run tools/GenerateApi.wang`.

## Bounded authenticated queue transport

The script was moved once into the Redis package's private fixed `TryJobOperation` bridge; it is not client-supplied and no arbitrary EVAL endpoint was added. This child retains typed queue/lease policy and operation-specific shape checking. Exact lock points to `47ee104c1d51f4fd50249f9159a7f01f062367e6`. A closed session or invalid store is known predispatch failure; timeout, server script error and corrupt/malformed response close the owner and are uncertain. Explicit new session only; no retry guarantee.

Actual strict owner check and focused VM/native tests 3/3 each (including one bounded deadline, no replay, closed classification). `integration/RunBoundedAclJobs.sh` verifies disposable PID-checked local Redis 8.0.2 ACL process (16 MiB/no persistence/loopback), VM/native: two concurrent separately authenticated claim workers exactly one wins, >2^53 precise fencing token, stale lease/renew/Nack/Forget and delayed expiry, wrong password and ACL denied namespace close with redacted unknown outcome. Synthetic credentials, process and scratch removed. Compiler SHA-256 `79251bf5f36cb1ff54f16182f518d38103c456a23763c7a124bf640db4c7e2b2`. No service/cluster failure durability or platform-complete claim.

中文：固定脚本、有界期限、精确 ACL 和租约 fencing，真实本机双客户端争抢；发生未知结果直接关闭连接，绝不自动重放。

Historical cold independent application acquisition limitation (before Wang resolver cc71171a): a fresh empty Wang cache failed single-alias exact child install with `E_GIT_PACKAGE_PATH` for its external Redis root dependency. Existing checked child lock/consumer and ACL integration remain verified; that historical single-alias proof did not establish cold transitive acquisition.

## Cold exact consumer acceptance (Wang cc71171a)

With Wang mixed root/member resolver [cc71171a](https://github.com/neko233-com/wang-mig/commit/cc71171adb70e51e4884b80b819492a25d040357), declare both reviewed sources as direct aliases:

```toml
[dependencies]
jobs = { git_package = { origin = "https://github.com/neko233-com/wang-jobs", branch = "main", subdir = "redis" } }
redis = { git = "https://github.com/neko233-com/wang-redis", branch = "main" }
```

```sh
wang get . --install jobs --commit e6f7a6f77324f8c33e2cec25bd002d240b1d9d77 --install redis --commit 47ee104c1d51f4fd50249f9159a7f01f062367e6 --reachable
```

Actual fresh separate application/cache acquired both exact snapshots, v3 lock SHA256 `d747927336d1cc04a387840283dd35dba451395aa6f02ce311dbb60f36ba5cc1`, then with Git transport disabled strict ownership check (4 modules / 140 functions / 25 structs), native AOT and actual VM/native ACL Redis 8.0.2 lease lifecycle incl. concurrent claim passed. Final compiler SHA256 `0cf58e4e6eaface4b2efcdf5170d82c671f40d6db3d50ecd458b576900914248`. Both exact sources explicitly named, old commits verified reachable from named branches; no automatic transitive network, silent repin, private remote or all-platform claim. Separate temporary application/cache and disposable Redis process removed. Root package remains independent.

## Current canonical graph

Use `JobsRedis` (subdir `redis`) and `Redis` package aliases. The old lowercase examples and 47ee104 historical pins above are historical receipts only, not instructions for the canonical compiler. Current exact Redis pin 12e245c2157366ceee25e6de001748e82aaf1411; generated v3 lock SHA-256 67880c111dfa2cca80032cd164474bcc530203d2b1222d75e2b47bee28aae5a5. CWANG=0 Mac primary development compiler b7c9c8a64b3e: strict 3 modules/203 functions/34 structs, ownership clean; local synthetic VM 3/3 for prevalidation, deadline and unknown no replay. Eight API articles regenerated from an isolated ordinary project entry for GenerateApi; no new live Redis or native acceptance claim.

## Exact canonical installed source receipt

Exact public source cac8c4058909c50eddc6a6c057481ce2a3b51509 and Redis12e245c two-row canonical v3 lock 4bdcb8ac1bb227baf2b97b5feabecb74c41f0f6223ad032ebd94b408e5ee1073 strict retirement19f2689 4/204/34 ownership clean and unchanged lock, Git-only PATH/network denied after acquisition. No live DB contact.
