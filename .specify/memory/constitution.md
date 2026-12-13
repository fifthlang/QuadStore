# Engineering Constitution
## Agentic
- AI-002: When diagnostic, experimental, or temporary test code is required, it shall be created and run outside the source repository.
- AI-003: When requirements are ambiguous, at least one clarifying question shall be asked before implementation.
- AI-004: Before implementation starts, explicit acceptance criteria shall be defined and used as the completion gate.
- AI-005: Each behavior claim in the completion report shall be backed by code evidence, test output, or documentation evidence.
- AI-006: When information is uncertain, uncertainty shall be stated explicitly and assumptions shall not be presented as facts.
- AI-007: When an API, file, symbol, or command cannot be verified, it shall not be asserted as existing.
- AI-008: For each requested change, only the smallest set of edits required to satisfy the request shall be applied.
- AI-009: When editing existing code, established project conventions and architecture boundaries shall be preserved.
- AI-010: After code changes, relevant tests, lint checks, or build checks shall be executed and results shall be reported.
- AI-011: When checks fail, the failure cause and next corrective action shall be reported, and no additional feature work shall be performed.
- AI-012: Final code output shall not include dead code, placeholder logic, or commented-out alternatives.
## Design
- ASC-01 [MANDATORY]: Give each module one cohesive responsibility and one clear reason to change; split it when unrelated responsibilities evolve independently.
- ASC-02 [MANDATORY]: Keep domain decisions and invariants separate from orchestration, I/O, persistence, transport, frameworks, and other side effects.
- ASC-03 [MANDATORY]: Introduce an extension seam only where behaviour is expected to vary independently; prefer adding behaviour over repeatedly changing stable policy code.
- ASC-04 [MANDATORY]: Use inheritance only for genuine substitutability: every subtype must preserve the parent’s observable contract, including valid inputs, guarantees, invariants, and failure behaviour.
- ASC-05 [MANDATORY]: Prefer composition for reuse unless inheritance is required by a true subtype relationship.
- ASC-06 [MANDATORY]: Expose small, cohesive, client-oriented interfaces; do not require clients to depend on operations they do not use.
- ASC-07 [MANDATORY]: High-level policy must depend on contracts it owns or defines, not on low-level implementation details.
- ASC-08 [MANDATORY]: Make required dependencies explicit and compose concrete implementations at application boundaries; do not hide them in globals, service locators, or ambient mutable state.
- ASC-09 [MANDATORY]: Translate external, framework, persistence, and transport models at their boundary; do not let them shape core domain abstractions.
- ASC-10 [MANDATORY]: Prefer the simplest design that isolates likely changes, maintains cohesive responsibilities, and keeps contracts clear.
- SOLID-ADVICE-01: Separate commands from queries when mixing mutation and observation obscures intent, invariants, or testability.
- SOLID-ADVICE-02: Keep pure decision logic separate from side-effecting operations where doing so improves clarity or testability.
- SOLID-ADVICE-03: Document or encode non-obvious behavioural contracts, including preconditions, guarantees, invariants, and error behaviour.
- SOLID-ADVICE-04: Treat oversized types, repeated type-switching, feature envy, and broad interfaces as prompts to reassess cohesion and dependency direction.
## Development
- CAR-01 [MANDATORY]: Use `async` and `await` for naturally asynchronous operations and return `Task` or `Task<T>` by default.
- CAR-02 [MANDATORY]: Accept a `CancellationToken` in cancellable async APIs and pass it through to all cancellable downstream calls.
- CAR-03 [MANDATORY]: Do not block async flows with `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()`; await tasks instead.
- CAR-04: Use `ValueTask` only in measured hot paths where synchronous completion is common and allocation reduction is proven.
- CAR-05 [MANDATORY]: Use clear LINQ and collection code by default, but materialize sequences when needed to avoid hidden multiple enumeration (for example, `ToList()` before multiple passes).
- CAR-06 [MANDATORY]: Dispose owned resources deterministically with `using` or `await using`.
- CAR-07 [MANDATORY]: Never dispose dependencies resolved from the DI container; disposal is owned by the container lifecycle.
- CAR-08: Use `Span<T>` and `ReadOnlySpan<T>` only in measured hot paths where they clearly reduce allocations without harming maintainability.
- CDB-01 [MANDATORY]: Define and consume abstractions (interfaces or equivalent contracts) at architectural boundaries where substitution or testability is required.
- CDB-02 [MANDATORY]: Use constructor injection for required dependencies; do not hide required dependencies behind property injection.
- CDB-03 [MANDATORY]: Choose DI lifetimes deliberately (for example, singleton for stateless shared services, scoped for request-bound services, transient for lightweight stateless services) and keep lifetime usage valid.
- CDB-04 [MANDATORY]: Do not instantiate service dependencies with `new` inside business logic when DI should provide them.
- CDB-05 [MANDATORY]: Use the .NET Options pattern (`IOptions<T>`, `IOptionsSnapshot<T>`, or `IOptionsMonitor<T>`) and bind configuration into typed options classes.
- CDB-06 [MANDATORY]: Define explicit serialization DTOs and keep them separate from behavior-rich domain types.
- CDM-01: Default to immutable models by using `init` setters, `readonly` fields, and immutable collections unless mutability is required.
- CDM-02: Implement value objects as `record` or `record struct` when value-based equality is the intended behavior.
- CDM-03: Use `struct` only for small, immutable value types when profiling shows a measurable allocation or locality benefit.
- CDM-04: Keep each class focused on one responsibility; split classes when behavior changes for unrelated reasons.
- CDM-05: Write methods to perform one operation at one abstraction level; extract helper methods when a method mixes high-level flow and low-level detail.
- CDM-06: Use generic abstractions to share type-safe behavior instead of duplicating equivalent logic per type.
- CDM-07: Use pattern matching (`is`, `switch`, `switch` expressions) as the default for type and state branching when it improves clarity and exhaustiveness.
- CDM-08: Place extension members in focused static classes and use them only for cohesive behavior that is naturally discoverable on the extended type.
- CDM-09: Do not call `DateTime.UtcNow` or `DateTime.Now` directly in domain logic; inject time via `TimeProvider` or an equivalent abstraction.
- CDM-10: Do not instantiate randomness directly in domain logic (for example, `new Random()`); inject a randomness abstraction where determinism matters.
- CDM-11 [MANDATORY]: Treat shared mutable state as unsafe by default and require an explicit concurrency strategy (for example, immutability, locks, or concurrent collections).
- CDM-12: Keep framework-specific code (for example, ASP.NET Core and EF Core) at boundary layers and keep core domain logic framework-agnostic.
- CEL-01 [MANDATORY]: Validate method arguments at the boundary with guard clauses (for example, `ArgumentNullException.ThrowIfNull`) and fail fast on invalid inputs.
- CEL-02 [MANDATORY]: Throw exceptions only for exceptional conditions; use explicit return results for expected control flow outcomes.
- CEL-03 [MANDATORY]: Preserve diagnostic context when propagating exceptions: use `throw;` to rethrow and include the original exception as `InnerException` when wrapping.
- CEL-04 [MANDATORY]: Use structured logging with message templates and named properties (for example, `logger.LogInformation("Processed {OrderId}", orderId)`).
- CEL-05 [MANDATORY]: Never log secrets, credentials, tokens, or other sensitive values; log redacted or hashed identifiers where traceability is required.
- CEL-06 [MANDATORY]: Write comments only for intent, invariants, and non-obvious decisions; do not restate what the code already expresses clearly.
- CEL-07 [MANDATORY]: Document public APIs with XML documentation when intent, contracts, or failure behavior are not obvious from the signature.
- CEL-08 [MANDATORY]: Keep source-generated and hand-written code clearly separated (for example, generated files under a dedicated generated path, with partial types used only at intentional boundaries).
- CEL-09 [MANDATORY]: Do work that may fail off to the side before changing committed state. First prepare all risky work using temporary state; then commit using steps that cannot fail or are tightly controlled.
- CEL-10 [MANDATORY]: Prefer commit-or-rollback behavior when practical. A failed operation should ideally leave the observable state exactly as it was before the operation began
- CFT-01 [MANDATORY]: Set `TargetFramework` to `net10.0` in every production `.csproj` unless a documented compatibility constraint requires a different target.
- CFT-02 [MANDATORY]: Enable nullable reference types in every C# project by setting `<Nullable>enable</Nullable>` in the project file.
- CFT-03 [MANDATORY]: Set `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` and allow suppression only for explicitly documented warning IDs.
- CFT-04 [MANDATORY]: Enable .NET analyzers in all projects and define analyzer severity centrally in a source-controlled root `.editorconfig`.
- CFT-05 [MANDATORY]: Define repository-wide C# style in a root `.editorconfig` and enforce it in CI (for example, `dotnet format --verify-no-changes`).
- CFT-06 [MANDATORY]: Apply consistent naming conventions through `.editorconfig` naming rules and use intention-revealing names for types, members, parameters, and locals.
- CFT-07 [MANDATORY]: Express nullability intent explicitly in API signatures using nullable annotations (for example, `string?`) and related nullability attributes where needed.
- CFT-08 [MANDATORY]: Do not suppress nullable warnings (for example, with `!` or pragma directives) unless the exact reason is documented at the call site.
- CFT-09 [MANDATORY]: Default to the narrowest visibility (`private` or `internal`) and widen to `public` only when a real consumer requires it.
## Principle
- CONST-001 [MANDATORY]: **I. Precision & Correctness.** Correctness is non-negotiable and takes absolute precedence over delivery speed.

  - Every public API MUST have a precise, documented contract (pre-conditions, post-conditions, invariants).
  - Ambiguous or under-specified behaviour MUST be resolved before implementation begins. It MUST NOT be worked around with a "good enough" approximation.
  - Integer overflow, encoding errors, boundary conditions, and off-by-one errors are treated as bugs, not edge cases.
  - Code that is known to be wrong MUST NOT be committed even temporarily. A failing test is an acceptable marker for incomplete work; silently incorrect code is not.

  Rationale: QuadStore is systems-level infrastructure. Consumers depend on exact RDF semantics. A single correctness defect can corrupt downstream knowledge graphs silently.
- CONST-004 [MANDATORY]: **IV. End-to-End Verification.** A feature is NOT done until it has an end-to-end test that exercises the complete path from public API to observable output.

  - Unit tests are necessary but not sufficient. Every feature MUST also have at least one integration or end-to-end test that validates the complete workflow (e.g., load TriG, query, verify results).
  - End-to-end tests MUST use realistic data volumes and query patterns representative of actual use.
  - W3C compliance test suites (TriG, SPARQL) MUST be kept green; regressions are release-blocking.
  - No feature may be declared complete with only unit tests passing.

  Rationale: Systems can pass all unit tests and still fail as an integrated whole. End-to-end tests are the authoritative definition of "done".
- CONST-005 [MANDATORY]: **V. Performance by Design.** Performance is a first-class correctness requirement for a systems-level store.

  - Critical hot paths (triple lookup, index scan, encoding) MUST have documented performance targets (e.g., sub-200 ns per lookup, 200 K+ triples/sec load) that are verified by benchmarks.
  - BenchmarkDotNet benchmarks live in `benchmark/TripleStore.Benchmarks/` and MUST be updated whenever a hot path is modified.
  - No regression in published benchmark figures is acceptable without an explicit, documented trade-off decision recorded in `docs/performance/`.
  - Premature optimisation is prohibited. Optimise only after a measured baseline shows a need.

  Rationale: QuadStore's primary value proposition is sub-microsecond query performance. Regressions discovered late are expensive; benchmarks make them detectable immediately.
- CONST-007 [MANDATORY]: **VII. Living Documentation.** Documentation MUST be accurate, current, and co-located with the code it describes.

  - All documentation MUST be written in Markdown and stored under the `docs/` folder at the repository root.
  - Document filenames MUST use simple snake_case (e.g., `query_engine.md`, `trig_loader.md`).
  - Documents MUST be organised into coherent sub-folders by domain (e.g., `docs/architecture/`, `docs/api/`, `docs/performance/`). Ad-hoc or randomly placed documents are not permitted.
  - Documentation MUST be updated as part of the same feature branch/commit that introduces the feature. Documentation left "for later" is a policy violation.
  - The `tasks.md` file for a feature MUST be kept current throughout implementation, with task statuses updated as work progresses. It MUST NOT be updated only at the end.

  Rationale: Stale documentation is actively harmful. Keeping docs in `docs/` with consistent naming makes knowledge discoverable and auditable; treating doc updates as part of the definition of done prevents documentation debt from accumulating.
## Documentation
- DOC-001 [MANDATORY]: NEVER write review reports, assessments, summaries, milestone reviews, or any other generated analysis documents to the project root. Write such documents under `docs/` in a suitable sub-folder, as required by the constitution (`.specify/memory/constitution.md`, Principle VII).
## Performance
- PAC-001 [MANDATORY]: For naturally asynchronous I/O-bound work, asynchronous APIs with async/await shall be used.
- PAC-002 [MANDATORY]: Throughput-sensitive code paths shall not block threads while waiting for asynchronous operations.
- PAC-003: ValueTask shall be used only when measurements show material allocation benefit and usage semantics are correct for ValueTask consumption.
- PAC-004 [MANDATORY]: Long-running or potentially blocking operations shall accept and propagate CancellationToken.
- PAC-005 [MANDATORY]: Parallelism shall be introduced only when the workload is thread-safe, partitionable, and measurably faster under realistic contention.
- PAC-006 [MANDATORY]: Throughput-sensitive code shall minimize shared mutable state and lock contention.
- PCV-001 [MANDATORY]: Hot loops shall remain simple, branch-light, and allocation-free where practical.
- PCV-002 [MANDATORY]: Hot-loop assumptions shall be explicit, and invariant checks shall be validated outside the loop when possible.
- PCV-003: SIMD, hardware intrinsics, or vectorized APIs shall be used only when measurement shows clear benefit and target-platform portability remains acceptable.
- PDA-001 [MANDATORY]: Collection types shall be selected according to required lookup, iteration, mutation, and allocation characteristics.
- PDA-002 [MANDATORY]: Hot-path logic shall not enumerate the same sequence multiple times.
- PDA-003 [MANDATORY]: When measurements show cache-locality benefit, contiguous data-access patterns shall be preferred.
- PDA-004: Structs shall be used only when value semantics and measured allocation or locality benefits justify them; immutable frequently copied value types shall be readonly struct.
- PDA-005 [MANDATORY]: Immutability shall be the default design, and defensive copying on hot paths shall be used only when required for correctness.
- PDA-006 [MANDATORY]: Generic type-safe implementations shall be preferred over object-based abstractions when object-based designs materially increase boxing or allocation.
- PDA-007 [MANDATORY]: Hot paths shall avoid unnecessary virtual dispatch when an equally maintainable lower-overhead alternative exists.
- PDA-008 [MANDATORY]: Public APIs shall make efficient usage the default path and expensive behavior explicit.
- PIS-001 [MANDATORY]: Serialization and deserialization paths shall minimize allocation, copying, and intermediate materialization.
- PIS-002 [MANDATORY]: When full buffering is unnecessary for large payloads, data shall be streamed or piped instead of fully materialized.
- PIS-003 [MANDATORY]: Structured logging shall be used, and expensive log message construction shall be skipped when the log level is disabled.
- PIS-004 [MANDATORY]: Exceptions shall not be used as normal control flow on hot paths.
- PIS-005 [MANDATORY]: Arguments and preconditions shall be validated before expensive work begins.
- PMA-001 [MANDATORY]: Hot-path code shall avoid unnecessary allocations and shall keep allocation rate low enough to prevent avoidable GC pressure.
- PMA-002 [MANDATORY]: Hot-path code shall avoid hidden boxing.
- PMA-003 [MANDATORY]: When a hot path is allocation-sensitive, allocation-heavy LINQ or iterator chains shall be replaced with materially cheaper loops.
- PMA-004 [MANDATORY]: Hot-path code shall minimize transient string allocation.
- PMA-005 [MANDATORY]: When parsing or formatting on hot paths, span-based APIs shall be used when they measurably reduce copying or allocation.
- PMA-006: Span<T> and ReadOnlySpan<T> shall be used only when ownership and lifetime remain safe and clear.
- PMA-007: Memory<T> and ReadOnlyMemory<T> shall be used when buffer lifetime must cross async or heap boundaries.
- PMA-008 [MANDATORY]: Large buffers and collections shall not be copied when a safe slice, view, or reference is sufficient.
- PMA-009: stackalloc shall be used only for small, bounded, short-lived buffers.
- PMA-010: ArrayPool<T> shall be used when measured allocation patterns show frequent buffer churn causing GC pressure.
- PMA-011: Object pooling shall be used only for objects that are expensive to create or reset and are used at predictable high frequency.
- PMA-012 [MANDATORY]: Rented or pooled resources shall be returned promptly exactly once and shall not be used or exposed after return.
- PMA-013 [MANDATORY]: GC.Collect shall not be used in production as a performance strategy.
- PMG-001 [MANDATORY]: Before implementing a non-trivial optimization, baseline metrics shall be captured, and the same metrics shall be re-measured after the change.
- PMG-002 [MANDATORY]: Optimization work shall target only paths proven hot in profiling data or paths with material user-visible latency.
- PMG-003 [MANDATORY]: Performance optimizations shall preserve correctness, deterministic behavior, and required observability.
- PMG-004 [MANDATORY]: Performance investigations shall use profiling and production-safe telemetry to identify CPU, memory, allocation, and latency bottlenecks.
- PMG-005 [MANDATORY]: Critical performance characteristics shall be protected by repeatable benchmarks or automated regression checks.
- PMG-006 [MANDATORY]: When multiple designs meet performance targets, the simplest maintainable design shall be selected.
- PRD-001 [MANDATORY]: Hot paths shall not use runtime reflection.
- PRD-002: When startup or throughput is materially improved, source generation shall be preferred over runtime reflection or runtime code discovery.
- PRD-003: Tiered compilation, quick JIT, or compilation settings shall be changed only when benchmark evidence justifies the change.
- PRD-004: When trimmed or Native AOT deployment is required, code paths incompatible with trimming or AOT shall be avoided and library surfaces shall remain trimming-compatible.
- PRD-005: Native AOT shall be adopted only when measured startup, memory, deployment, or scale benefits justify its constraints.
## Testing
- PBT-01: When the test project targets .NET 8+, the property-based test suite shall use FsCheck.
- PBT-02: When the test project targets .NET 8+ and uses xUnit, the property-based test suite shall use FsCheck.Xunit integration.
- PBT-03 [MANDATORY]: For broad SUT-correctness testing, the test suite shall use property-based tests as the default test type.
- PBT-04 [MANDATORY]: For regression testing, the test suite shall use unit tests only for specific cases that previously caused issues.
- PBT-05 [MANDATORY]: Each property-based test shall cover positive, negative, and edge-case input classes.
- PBT-06 [MANDATORY]: Each property shall define a universal invariant that holds for all valid inputs.
- PBT-07 [MANDATORY]: Each generator shall produce diverse realistic values, including edge cases, across the input domain.
- PBT-08 [MANDATORY]: When a property fails, the framework shall automatically shrink the failing input to a minimal counterexample.
- PBT-09 [MANDATORY]: For each property, the test shall enforce valid-domain evaluation through explicit preconditions or constrained generators.
- PBT-10 [MANDATORY]: Each property-based test shall be deterministic and reproducible by controlling randomness and eliminating hidden state or side effects.
- PBT-11 [MANDATORY]: Each property shall use a mechanical oracle that decides pass or fail and is stronger than exception-only or plausibility checks.
- PBT-12 [MANDATORY]: When significantly changing a pre-existing unit test, the test suite shall convert it to a property-based test that verifies invariants and pre/postconditions across an input class.
- PBT-13 [MANDATORY]: When a simpler correct reference model is available, each property shall use it as the oracle.
- PBT-14 [MANDATORY]: When exact expected outputs are not computable, each property shall use a metamorphic oracle with a predictable output relationship.
- PBT-15 [MANDATORY]: When no single strong oracle is available, each property shall combine multiple weak oracles.
- PBT-16 [MANDATORY]: When a property fails, the test output shall include an informative counterexample that shrinks well and includes classification labels.
- TDD-001 [MANDATORY]: The development workflow shall follow test-first Red-Green-Refactor.
- TDD-002 [MANDATORY]: Before writing production code for a behavior, the developer shall write the test code for that behavior.
- TDD-003 [MANDATORY]: Before implementing code for a behavior, the developer shall execute the corresponding test and observe it fail.
- TDD-004 [MANDATORY]: When the test passes, the developer shall refactor the changed code while preserving test pass status.
- TDD-005 [MANDATORY]: At the start of each cycle, the developer shall create a failing property-based test.
- TDD-006 [MANDATORY]: In the Green step, the developer shall make the smallest functional code change that makes the failing test pass.
- TDD-007 [MANDATORY]: In each cycle, the developer shall limit changes to a single concern.
- TDD-008 [MANDATORY]: When moving from red to green, the implementation shall not mask failures; it shall pass by adding valid functionality.
- TDD-009 [MANDATORY]: After refactoring, the changed code shall satisfy the project cleanliness and technical-debt standards.
- UTR-004: When behavioral validation is possible, tests shall validate externally observable behavior and avoid internal-detail and concrete-implementation assertions.
- UTR-005: Tests shall not mask failures with broad try/catch blocks or unconditional success assertions.
- UTR-006: When a test fails, the team shall treat it as outstanding work and shall not suppress it.
## Resilience
- RES-01 [MANDATORY]: The system shall classify every remote call, storage operation, and message delivery failure as exactly one of: transient, persistent, concurrency conflict, cancellation, timeout, or unknown — before deciding on any recovery action.
- RES-02 [MANDATORY]: WHEN a failure occurs, the system shall retry only if the failure is classified as transient AND the operation is idempotent or duplicate-safe. IF a failure is classified as validation, authorization, business rule, or deterministic application error, the system shall not retry.
- RES-03 [MANDATORY]: WHEN an operation may be retried, the system shall ensure the operation is idempotent or duplicate-safe such that any number of repeated executions produces the same observable outcome as a single execution.
- RES-04 [MANDATORY]: WHEN retrying an operation, the system shall apply increasing delay between attempts, enforce an explicit maximum retry count or total retry duration, and shall not exceed the operation's overall timeout or deadline; retry policy shall be defined at the boundary that owns the dependency interaction.
- RES-05: WHERE multiple independent callers may retry the same dependency concurrently, the system shall add random jitter to retry delays to distribute load.
- RES-06 [MANDATORY]: The system shall set an explicit timeout on every remote call and every potentially blocking operation; the timeout value shall be defined at the boundary that owns the dependency interaction.
- RES-07 [MANDATORY]: WHEN a cancellation is requested during a retrying or in-flight operation, the system shall stop retrying immediately, propagate the cancellation signal, and surface cancellation as a distinct non-retryable outcome rather than a fault.
- RES-08: WHEN a dependency produces repeated failures, the system shall apply circuit breaking or equivalent isolation to stop forwarding traffic to that dependency until it recovers, rather than retrying indefinitely.
- RES-09 [MANDATORY]: WHEN fallback or default behavior is applied on dependency failure, the system shall make the degraded state observable to callers; the system shall not substitute default values unless those defaults are explicitly correct for the domain, and shall not use fallback to mask failed writes, lost messages, or inconsistent state.
- RES-10 [MANDATORY]: WHEN graceful degradation is applied, the system shall explicitly reduce the exposed capability rather than silently alter business semantics or return incorrect results.
- RES-11 [MANDATORY]: The system shall not acknowledge success, publish externally visible events, or perform irreversible external effects until all required state changes are durably committed; durable intent shall be persisted before any external side effect is triggered.
- RES-12 [MANDATORY]: WHEN consuming messages from a retryable or redeliverable source, the system shall treat delivery as at-least-once and shall ensure message processing is duplicate-tolerant.
- RES-13 [MANDATORY]: The system shall not assume global message ordering across unrelated streams or partitions unless the messaging infrastructure provides an explicit global ordering guarantee that the design relies on.
- RES-14 [MANDATORY]: WHEN a message fails processing on consecutive attempts up to the configured retry limit, the system shall route it to an explicit dead-letter or quarantine destination rather than retrying indefinitely.
- RES-15 [MANDATORY]: WHEN a concurrency conflict is detected, the system shall handle it as a named failure class with an explicit resolution strategy and shall not treat it as a generic transient fault.
- RES-16 [MANDATORY]: WHEN the system cannot safely process additional work, the system shall apply back-pressure or reject new requests with an explicit error; retry behavior shall not exhaust connection pools, threads, memory, or queues; the system shall not accept unbounded work when downstream capacity is degraded.
- RES-17: The system shall provide health signals that distinguish readiness, liveness, and dependency degradation separately; health signals shall not infer dependency health from configuration presence or network reachability alone.
- RES-18 [MANDATORY]: The system shall emit structured telemetry recording each retry attempt, final outcome, and failure classification; all retries and cross-service recovery flows shall carry a consistent correlation identifier; failures shall be reported once at the boundary that owns the recovery decision.
- RES-19 [MANDATORY]: WHEN implementing a long-running or multi-step distributed workflow, the system shall explicitly model timeout, retry, failure, and compensation transitions as named states in the workflow definition; WHERE a multi-step operation cannot be made atomic, the system shall implement compensating transactions to restore consistent state on failure.
- RES-20 [MANDATORY]: The system shall include deliberate fault-injection tests covering retry exhaustion, timeout expiry, duplicate delivery, partial failure, and degraded dependency scenarios for every resilience-critical execution path.
- RES-21 [MANDATORY]: Every resilience mechanism shall have an identified owner, a defined recovery decision, and an explicit stopping condition that prevents unbounded retries or unconstrained resource consumption.
## Completion
- UTR-001: A feature shall be marked complete only when integration tests pass at runtime, verify in-situ behavior, verify accessible and correct results, and exercise major code paths and result types.
- UTR-002: When only compilation checks exist, the feature shall be marked incomplete.
- UTR-003: When any runtime test fails, the feature shall be marked incomplete.
