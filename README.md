# wang-jobs

Bounded, deterministic, single-owner in-memory scheduling with idempotency keys, leases and retry limits, written in Wang. This is **not** a distributed or persistent message queue. No implicit host clock, network, threads, or storage.

中文：有界、确定性、单所有者的进程内任务队列，支持幂等键、租约、重试次数；不提供分布式持久化、网络或多线程安全保证。

## API / 接口

[English + 中文 generated HTML API](docs/API.html) is generated from the exported Wang signatures and `// @api English | 中文` source metadata. Run from the repository root:

```sh
wang run tools/GenerateApi.wang
```

The generator rejects missing paired metadata and escapes HTML. It documents all eight module-level exported functions (owner methods are the same operations); it does not generate class field descriptions.

## Contract / 契约

- Construct with `NewQueue(capacity, maxAttempts)`: capacity 1–4096, attempts 1–1000. Check `Ok`.
- Explicit nonnegative monotonic `int64` clock, caller-chosen units. Deadlines are absolute, lease expires at `now >= expiresAt`. Valid clock updates are retained even when an operation returns another error.
- Earliest ready `AvailableAt` wins; insertion order breaks ties. Key length 1–128 and payload length ≤16384 in Wang string length units. Scan is O(capacity), no background worker.
- Same key and payload is idempotent (`duplicate`), different payload yields `conflict`. Terminal jobs retain capacity and idempotency until `Forget`.
- Lease tokens are monotonically increasing per queue; no token reuse after `Forget`. `Ack` and `Nack` require the current unexpired token. Renew requires the current unexpired token and an absolute nondecreasing expiry; repeated equal expiry is idempotent, shrinking is rejected. Renewal keeps the token and attempt unchanged. A timed-out attempt counts toward the maximum; after its expiry a job is ready again unless the maximum is reached.
- `Nack` accepts an explicit absolute retry time; applications can derive it from an existing retry policy. No separate backoff algorithm or automatic timer; `Dequeue` and `Inspect` refresh expired leases.
- `JobResult` is a detached snapshot. Its `State` is one of `Ready`, `Leased`, `Completed`, `Failed`. Failures carry `Ok=false`, fixed `Code`, empty payload. Inspect and dequeue return raw payload on success; callers must protect sensitive payloads.
- Single-owner contract: Queue controls mutation through owner methods; internal items, clock and token are private. Do not share the queue with multiple tasks; this is not a hostile-caller security boundary. Tokens are scoped to queue identity and not credentials.

中文：到期时间为绝对非负整数，时钟只能前进；租约右端点不包含。最早到期优先，同时间按插入顺序。重复幂等键保留原任务，内容不一致拒绝。完成或失败任务必须显式 Forget 才释放容量和幂等键。重试时间由调用方策略决定，不内置后台定时器。单所有者维护 Queue，不得外部写入内部字段或跨任务并发使用。未实现 Redis、分布式持久化、崩溃恢复或消费者协调。

## Example and validation / 示例与验证

```sh
wang run examples/Main.wang
wang test tests/Jobs.test.wang --strict -j 1
wang test tests/Jobs.test.wang --strict --native -j 1
```

Wang 1.0.9 macOS arm64: 5 VM and 5 native tests verified. The example uses the repo-local import; use the PascalCase consumer alias Jobs. Uses `var` (no `let` or `val`) until a stable compiler supports the upcoming `const` grammar. Remaining platform validation and any external durable backend are separate acceptance.

2026-12-29: lease heartbeat via `Renew` is verified on the current canonical Mac arm64 compiler; strict VM/native 7/7 each. No new distributed or persistence guarantee.

中文：Renew 延长未过期租约；必须使用当前令牌、绝对截止时间不可缩短；相同截止时间可幂等重复，不增加尝试次数。

## Optional Redis-backed package

The dependency-free root in-memory queue is unchanged. The independent
[`redis/` package](redis/README.md) provides opt-in single-primary Redis
delayed enqueue, atomic claim/fencing, ack/nack, renew and terminal forget with its own manifest and
exact dependency lock. It is a separate package in this Git repository,
not a second repository or a mandatory root dependency. The current code
is not a production-complete distributed queue.

## Canonical single-owner migration

The existing module operations delegate to explicit owning Queue methods; Job mutation is internal, Forget removes the owned list element without retaining a borrowed entry, and returned snapshots are independent. Existing clock/expiry/token/order semantics remain unchanged. CWANG=0 Mac primary development compiler b7c9c8a64b3e: ownership check clean, seven strict VM tests passed, exactly the same seven runnable test identities (before/after list JSON SHA-256 805c753d0c0baeeea3ec1b9bf4d0a2a11e6b12f9f0170a185751a41261d0c23c), eight module API HTML entries byte-identical. No Redis server, native or release qualification claim for this stage.
