---
name: wang-jobs-redis
description: "Use bounded authenticated single-primary Redis job leasing with exact fencing and no automatic replay."
---

# Wang Jobs Redis

- Review `redis/src/Lib.wang`, `redis/wang.toml`, `redis/wang.lock`, `redis/README.md`; child source revision `cac8c4058909c50eddc6a6c057481ce2a3b51509`, exact canonical Redis source `12e245c2157366ceee25e6de001748e82aaf1411`. Root package independent.
- Canonical consumer keys `JobsRedis = { git_package = { origin = "https://github.com/neko233-com/wang-jobs", branch = "main", subdir = "redis" } }` and `Redis = { git = "https://github.com/neko233-com/wang-redis", branch = "main" }`. Install exact pair with `wang get . --install JobsRedis --commit cac8c4058909c50eddc6a6c057481ce2a3b51509 --install Redis --commit 12e245c2157366ceee25e6de001748e82aaf1411 --reachable`; verify lock, then `import JobsRedis;`. No silent update or old aliases. Current CWANG=0 primary b7c9 strict ownership clean and VM3/3 local synthetic; previous live ACL receipt remains historical.
- Use one owner per Redis connection, `Redis.ConnectLocalAuthenticated` only for trusted loopback with synthetic test credentials. `NewStoreBounded(namespace,capacity,maxAttempts,timeoutMs)` or `NewStore` (5s), reserved unique namespace; never mutate its seven backing keys, tokens, or store fields. `Enqueue`, `Claim`, `Ack`, `Nack`, `Renew`, `Forget` use exact fencing tokens and bounded explicit delays.
- `Claim` returns empty or maintenance separately; terminal jobs retain idempotency/capacity until Forget. No automatic replay. On `UnknownOutcome` connection is closed; reconcile before explicit fresh session. Lua script runtime errors may have partial writes. Caller enforces downstream fencing. No arbitrary EVAL, TLS, cluster/failover, persistence/HA or exactly-once guarantee.
- From child: `wang check . --ownership`, `wang test tests --strict -j1`, `wang test tests --native --strict -j1`; `WANG_GATE_COMPILER=<frozen wang> integration/RunBoundedAclJobs.sh` uses only its own PID-verified loopback Redis ACL server and cleans output. Bounded deadline + no replay 3/3 each VM/native, actual ACL two worker race and lifecycle verified on Mac arm64; see README receipt. Never use a real user service or log credentials.
