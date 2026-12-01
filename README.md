# atto-telemetry-engine.atto

Telemetry ingestion, bounded queues, buffering and routing.

## Proof of concept

Apply a burst of synthetic metrics and verify backpressure and delivery accounting.

## Status

This repository currently documents the proposed scope.

<!-- atto-poc-roadmap-v1 -->
## Implementation roadmap

Proposed work, not verified functionality. Preserve existing evidence and holds.

**First executable demo:** Generate synthetic metrics, overload ingestion and query aggregates.

### Architecture
- ingest actor
- bounded buffer
- aggregation worker
- query adapter

Use typed operations, explicit state ownership, bounded queues and replaceable I/O adapters.

### Milestones
1. Define state, operations, errors, package entry point and deterministic reference fixture.
2. Implement the components above and compare the demo against the reference.
3. Add applicable concurrency, cancellation, backpressure, resource bounds and negative tests.
4. Add applicable persistence and networking; exercise interruption, duplication and recovery.
5. Check domain invariants through property tests and bounded model checking or SMT where appropriate; record assumptions and counterexamples.
6. Qualify real guest execution and benchmark throughput, p50/p95/p99 latency, peak memory and allocations on pinned workloads.

### Acceptance
- Explicit drop accounting; bounded memory; correct aggregation.
- Distinguish planned, implemented, executed, host-only, unsupported and NOT_EXECUTED; zero-step CI is not evidence.
- Test applicable Java, Rust, LLVM, Forge, Cranelift, .NET, WASM and JS independently. AOT/zero guest GC are targets where supported; pin source/compiler SHAs and runner receipts.
- Keep reproducible fixtures and report compiler/runtime/library gaps upstream.

Layout: `src/` domain/adapters, `tests/` fixtures, `formal/` models, `bench/` workloads, `docs/` evidence. See [spec](https://github.com/atto-lang/atto-spec) and [POC conformance](https://github.com/atto-poc/atto-poc-conformance).
<!-- /atto-poc-roadmap-v1 -->

<!-- atto-poc-implementation-v2 -->
## Detailed implementation design (proposed)

**Components:** Ingestion gateway, bounded metric aggregation shards, trace correlator, export adapter. Use explicit owners and bounded typed messages.

### Algorithm and implementation order
Begin with synthetic counters and histograms; partition by metric and bounded label set, reject cardinality overflow explicitly; preserve trace IDs, export asynchronously.

### Executable acceptance workload
Replay fixed synthetic workload with overloaded sink; verify totals, histogram buckets, drop policy and recovery.

### Formal obligations
Conservation of accepted samples, bounded labels and buffers, coherent snapshots. Record model scope, assumptions and counterexamples; model-only evidence is not guest evidence.

### Performance experiment
Samples/sec, drop rate, aggregation p99 and memory. Pin workload and source/compiler SHAs; record actual runner, allocation and peak memory.

### Delivery gates
1. Deterministic Atto fixture and independent oracle with negative cases.
2. Real guest integration, bounded-resource and interruption tests.
3. Formal checks and applicable backend parity; AOT and zero-guest-GC require measured evidence. Zero-step CI is NOT_EXECUTED.
<!-- /atto-poc-implementation-v2 -->
