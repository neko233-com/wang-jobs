---
name: wang-jobs-redis
description: "Use bounded authenticated single-primary Redis job leasing with exact fencing and no automatic replay."
---

# Wang Jobs Redis

- Review `redis/src/Lib.wang`, `redis/wang.toml`, `redis/wang.lock`, `redis/README.md`; child source revision `9e859514dd78da662d1b3683c13a58990ba053c9`, Redis exact dependency `47ee104c1d51f4fd50249f9159a7f01f062367e6`. The root package is independent.
- Cold consumer requires Wang resolver `cc71171adb70e51e4884b80b819492a25d040357` or later. `[dependencies]`: `jobs = { git_package = { origin = "https://github.com/neko233-com/wang-jobs", branch = "main", subdir = "redis" } }` and `redis = { git = "https://github.com/neko233-com/wang-redis", branch = "main" }`. Install reviewed exact pairs together: `wang get . --install jobs --commit e6f7a6f77324f8c33e2cec25bd002d240b1d9d77 --install redis --commit 47ee104c1d51f4fd50249f9159a7f01f062367e6 --reachable`. Actual fresh v3 lock + offline strict VM/native Redis8 ACL consumer passed; use explicit reviewed historical named branch only, preserve exact lock then `import jobs;`. No implicit transitive fetching or silent refresh.
- Use one owner per Redis connection, `redis.ConnectLocalAuthenticated` only for trusted loopback with synthetic test credentials. `NewStoreBounded(namespace,capacity,maxAttempts,timeoutMs)` or `NewStore` (5s), reserved unique namespace; never mutate its seven backing keys, tokens, or store fields. `Enqueue`, `Claim`, `Ack`, `Nack`, `Renew`, `Forget` use exact fencing tokens and bounded explicit delays.
- `Claim` returns empty or maintenance separately; terminal jobs retain idempotency/capacity until Forget. No automatic replay. On `UnknownOutcome` connection is closed; reconcile before explicit fresh session. Lua script runtime errors may have partial writes. Caller enforces downstream fencing. No arbitrary EVAL, TLS, cluster/failover, persistence/HA or exactly-once guarantee.
- From child: `wang check . --ownership`, `wang test tests --strict -j1`, `wang test tests --native --strict -j1`; `WANG_GATE_COMPILER=<frozen wang> integration/RunBoundedAclJobs.sh` uses only its own PID-verified loopback Redis ACL server and cleans output. Bounded deadline + no replay 3/3 each VM/native, actual ACL two worker race and lifecycle verified on Mac arm64; see README receipt. Never use a real user service or log credentials.
