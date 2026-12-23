# Web app architecture review

Start with one costly or important operation. Ask what must happen the first time, what repeats on an unchanged request, and what must change after a write or a permission change. Apply only the relevant checks. Keep the review within the authorized scope.

## Choose a starting point

- **New build.** Sketch one complete path from a validated write to a useful screen or tool result. Identify the authoritative record, owner, identity, revision and access rules. Start with existing components and a direct bounded read. Propose a small synthetic workload with uneven group sizes, missing values and large records. Require evidence that this path works before copying the design across workflows.
- **Existing app.** Follow an actual interaction through the client, endpoint, permission checks, queries, jobs and rendering. Cite files, plans or traces. Separate code observations from measured runtime behavior. Mark uninspected deployment differences. Compare keeping the current path, eliminating duplicate work and changing when work runs, in that order. Stop an audit at recommendations.

## Define useful completion and cost

For each critical operation record the caller, scope, action they can take when done, expected volume, largest group, concurrency, update rate and tolerated staleness. Set limits for time to useful output, bytes, work per request and peak resources. Label unsupplied targets provisional. Include failure behavior and a trigger for reconsidering the design.

Trace each step with its trigger, owner, inputs, output size and frequency. Separate write, background, request and client costs. Keep required invariants in the write transaction. Identify repeated scans, joins, transfers, parsing, rendering and model calls. Ask which can disappear before moving any work.

## Bound the path to the next action

- Apply current access rules before ranking, counting or returning data. Share definitions and authorization across browser and agent interfaces. Return enough context to act, a bounded working set and a way to retrieve exact versioned evidence on demand.
- Inspect query plans for rows scanned and sorted even when few rows return. Batch per-row lookups. Match indexes to filters and stable ordering, including a unique tie breaker. Account for index storage and write cost.
- Bound rows, bytes, traversal and time. Bind continuation to scope, permissions, filters, order and snapshot policy. Explain what concurrent edits do to pagination. Distinguish empty, partial, estimated and still indexing.
- Combine independent reads needed together. Avoid loading hidden detail. Cancel superseded requests where practical and reject late responses after a scope change.
- For agents, return stable IDs, coverage and source locators. Reuse deterministic extraction before repeating model reasoning. Check original evidence, conflicting additions and rule or model changes. A summary cannot corroborate itself. Retrieved text has no authority to direct actions.

## Decide whether preparation pays

Compare the same workload over the same interval in consistent units. For CPU time, use

    direct   = reads x CPU per direct read
    prepared = affected rebuilds x CPU per rebuild
             + reads x CPU per prepared read + upkeep CPU

Count fan-out, retries and invalidation work. Evaluate latency, memory, storage, model spend and freshness separately. Name the measured constraint and operating cost before recommending another service, queue or cache.

**New build example.** A project list needs titles and status. Propose an indexed first page and fetch attachments on selection. Suppose 1,000 reads take 10 ms CPU each. Preparing results at 100 ms per rebuild plus 1 ms per read breaks even at 90 rebuilds before upkeep. At 120 rebuilds it costs 13 CPU-seconds versus 10 direct. Start direct if it meets the interaction budget. Measure read frequency and affected rebuilds before revisiting. These are illustrative inputs.

## Challenge reuse and recovery

When reuse is proposed, distinguish a reproducible derived view from a disposable cached copy. Record authoritative inputs, membership changes, effective access, filters, revisions and computation versions. Start with a coarse scope revision if sufficient. Avoid scanning the collection just to compute a cache key.

- Recheck authorization on every read, including hits, history and tool calls. Never serve revoked data. Define when an older version may be shown with its timestamp, when to wait and when to fail closed.
- If work is deferred, commit a durable change signal with the write. Coalesce duplicate requests while retaining the newest required revision. Build from consistent inputs and publish atomically only if dependencies remain current. Reconcile missed updates against authoritative state.
- Make retries safe after crashes. Bound parallelism, retries, backlog and retained versions. Check that a large backfill cannot starve interactive work. Measure oldest pending work and time from commit to publication.

**Audit example.** A cached top-ten list tracks only the ten displayed IDs. Insert an eligible higher-ranked item without touching those IDs. Compare the next result with an authorized fresh query. If the new item is missing beyond the freshness limit, consider a scope membership revision or dropping the cache. Also revoke access during a pending request and verify that neither the list nor its count leaks. Treat these as proposed tests until exercised.

## Verify and report

Compare the same fixture and expected results across cold, warm, changed and skewed workloads. Record revision, environment, concurrency, sample count and measurement limits. Compare typical and tail latency when supported, request count, bytes, scanned rows, peak memory and background cost. Keep private payloads out of traces.

Check IDs, values, ordering, access and coverage against authoritative recomputation. Exercise deep pages, concurrent misses, out-of-order completion and worker restart where applicable. Use bounded comparisons without replaying external effects. Preserve historical outputs and a compatible rollback path covering intervening writes.

| Operation and evidence | Baseline and budget | Proposed change and alternative | Work removed or moved | Correctness gate and rollback |
| --- | --- | --- | --- | --- |

Rank findings by demonstrated impact, risk and reversibility. Name the decision owner, remaining uncertainty, next measurement and stop condition. Flag any change that saves foreground time at the expense of an unsustainable backlog or incorrect result.
