---
id: constitution
title: QuadStore Constitution
---

# QuadStore Constitution

:::rule id="CONST-001" mandatory="true" category="principle" tags="correctness,principles"
**I. Precision & Correctness.** Correctness is non-negotiable and takes absolute precedence over delivery speed.

- Every public API MUST have a precise, documented contract (pre-conditions, post-conditions, invariants).
- Ambiguous or under-specified behaviour MUST be resolved before implementation begins. It MUST NOT be worked around with a "good enough" approximation.
- Integer overflow, encoding errors, boundary conditions, and off-by-one errors are treated as bugs, not edge cases.
- Code that is known to be wrong MUST NOT be committed even temporarily. A failing test is an acceptable marker for incomplete work; silently incorrect code is not.

Rationale: QuadStore is systems-level infrastructure. Consumers depend on exact RDF semantics. A single correctness defect can corrupt downstream knowledge graphs silently.
:::

:::rule id="CONST-004" mandatory="true" category="principle" tags="testing,end-to-end,w3c,principles"
**IV. End-to-End Verification.** A feature is NOT done until it has an end-to-end test that exercises the complete path from public API to observable output.

- Unit tests are necessary but not sufficient. Every feature MUST also have at least one integration or end-to-end test that validates the complete workflow (e.g., load TriG, query, verify results).
- End-to-end tests MUST use realistic data volumes and query patterns representative of actual use.
- W3C compliance test suites (TriG, SPARQL) MUST be kept green; regressions are release-blocking.
- No feature may be declared complete with only unit tests passing.

Rationale: Systems can pass all unit tests and still fail as an integrated whole. End-to-end tests are the authoritative definition of "done".
:::

:::rule id="CONST-005" mandatory="true" category="principle" tags="performance,benchmarks,principles"
**V. Performance by Design.** Performance is a first-class correctness requirement for a systems-level store.

- Critical hot paths (triple lookup, index scan, encoding) MUST have documented performance targets (e.g., sub-200 ns per lookup, 200 K+ triples/sec load) that are verified by benchmarks.
- BenchmarkDotNet benchmarks live in `benchmark/TripleStore.Benchmarks/` and MUST be updated whenever a hot path is modified.
- No regression in published benchmark figures is acceptable without an explicit, documented trade-off decision recorded in `docs/performance/`.
- Premature optimisation is prohibited. Optimise only after a measured baseline shows a need.

Rationale: QuadStore's primary value proposition is sub-microsecond query performance. Regressions discovered late are expensive; benchmarks make them detectable immediately.
:::

:::rule id="CONST-007" mandatory="true" category="principle" tags="documentation,principles"
**VII. Living Documentation.** Documentation MUST be accurate, current, and co-located with the code it describes.

- All documentation MUST be written in Markdown and stored under the `docs/` folder at the repository root.
- Document filenames MUST use simple snake_case (e.g., `query_engine.md`, `trig_loader.md`).
- Documents MUST be organised into coherent sub-folders by domain (e.g., `docs/architecture/`, `docs/api/`, `docs/performance/`). Ad-hoc or randomly placed documents are not permitted.
- Documentation MUST be updated as part of the same feature branch/commit that introduces the feature. Documentation left "for later" is a policy violation.
- The `tasks.md` file for a feature MUST be kept current throughout implementation, with task statuses updated as work progresses. It MUST NOT be updated only at the end.

Rationale: Stale documentation is actively harmful. Keeping docs in `docs/` with consistent naming makes knowledge discoverable and auditable; treating doc updates as part of the definition of done prevents documentation debt from accumulating.
:::

