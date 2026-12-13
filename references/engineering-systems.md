# Engineering Systems · Turn Promises into Falsifiable Conditions

Define system boundaries, failure models, observation points, and acceptable trade-offs first. A single passing test does not prove all schedules are correct.

## Duplication & Consistency

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Double-charged / duplicate entry | Idempotency | Retry concurrently with the same business key; verify a single persistent effect | Disabling the button only on the frontend |
| Same ID, different payload | Payload binding | Reject mismatched payloads for an existing key per contract | Silently returning the old success response |
| Changed, then reverted | Linearizability | Record invoke/return intervals; verify a valid sequential history respecting non-overlapping order | Checking only the final value |
| Half-written on crash | Atomicity | Inject failure mid-write; observe full commit or full rollback | Testing only the happy path |
| Two people overwrite each other | Optimistic concurrency | Stale-version write produces an explicit conflict error | Silent last-write-wins overwrite |
| Totals don't add up | Invariants | Check conservation (e.g., stock) and non-negativity at every step | Checking only the end state |

## Progress & Resources

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Spinning forever | Liveness | State fair scheduling and dependency recovery assumptions; track accepted jobs to completion or explicit failure | Treating a timeout as proof |
| Waiting on each other | Deadlock freedom | Check lock ordering and wait-for graphs; construct reverse contention | Asserting safety after one smooth run |
| Never gets a turn | Starvation | Measure oldest-task wait time under sustained high-priority load | Reporting only queue averages |
| Slower as load grows | Backpressure | Bound queues and observe upstream throttling or explicit rejection | Unbounded queue growth |
| One failure takes down the site | Graceful degradation | Disable non-critical dependencies; main flow still works with stale data clearly marked | Silently faking success |
| Retry storm | Retry budget | Measure total attempts and deadlines across every layer | Unbounded retries at multiple layers |

## Finding Bottlenecks

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Slower as list grows | N+1 / batching | Scale input 10x; verify query count grows per batch and order holds | Loading the entire database at once |
| Occasionally very slow | Tail latency | Report sample size, p95, and error rate under equal load | Reporting only the mean |
| Stale or wrong cache | Invalidation | Test read-after-write, TTL expiry, and tenant isolation separately | Sharing cache keys across users |
| Memory grows over time | Object retention | Compare live heap sets while idle after equal iteration counts | Watching only transient peaks |
| Don't know where time goes | Distributed tracing | Chain queue, compute, and external call durations | Summing parallel spans directly |

## Pipelines & Recovery

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Resuming skips rows | Checkpoint | Interrupt at batch boundaries and resume; compare source and target key sets | Advancing cursor before durable write |
| Late data gets dropped | Watermark | Inject late events and verify backfill/recomputation policy | Mixing processing time and event time |
| One bad row stalls the batch | Quarantine / Dead-letter | Reconcile succeeded + quarantined == total input | Swallowing exceptions and continuing |
| Can't roll back a release | Backward-compatible rollback | Verify on a replica that the old binary can read new data | Rolling back only application code |
| Jobs vanish | Durability | Restart after acknowledgement and re-query persisted records | Treating in-memory acceptance as persisted |

## Are Tests Actually Testing?

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Always green | Vacuously true | Assert filtered sample set is non-empty, then feed a counterexample to confirm failure | Universal quantification over an empty set |
| Ran, but missed the bug | Coverage witness | Verify execution counts of critical branches and assertions | Looking only at total line coverage |
| Passes mocked, fails live | Contract test | Validate requests and responses against real boundaries in isolation | Mocking both sides to verify yourself |
| Flaky random failures | Deterministic replay | Record seed, clock, and schedule; minimize the failing sequence | Re-running until green |
| Pretty numbers, wrong answer | Test oracle | Cross-check against an independent calculation or human-verified sample | Copying implementation logic into expectations |
