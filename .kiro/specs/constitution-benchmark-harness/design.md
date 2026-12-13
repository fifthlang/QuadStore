# Design Document

## Overview

M0 gives QuadStore a measured performance baseline and an automated regression gate. It adds one shared benchmark configuration, a policy library that compares runs with baselines, a dataset command for LUBM, BSBM, and a seeded skewed generator, a query catalogue, a CI workflow, and a relocated `docs/performance/` tree. It changes no `QuadStore.Core` code (requirement 6.6).

The design separates three concerns, following ASC-01 and ASC-02 in the Constitution:

- **Orchestration** runs BenchmarkDotNet, loads Stores, runs the concurrency harness, reads host metadata, and writes files. It lives in `benchmark/TripleStore.Benchmarks/`.
- **Policy** decides pass or fail. It covers fingerprints, comparison, budgets, report and catalogue formats. It has no BenchmarkDotNet or file-system dependency, so property tests can exercise it directly. It lives in `benchmark/TripleStore.Benchmarks.Gate/`.
- **Datasets** generates, fetches, and verifies data. It lives in `benchmark/TripleStore.Benchmarks.Datasets/`.

Tests live in `test/TripleStore.Benchmarks.Tests/`. They use xUnit 2.6.6, FluentAssertions, and FsCheck.Xunit 3.3.2, the same packages `test/QuadStore.Tests` already uses (PBT-01, PBT-02).

## Key Decisions

| # | Decision | Chosen | Rejected alternative and reason |
|---|---|---|---|
| D1 | Benchmark configuration | One versioned JSON file, `benchmark/TripleStore.Benchmarks/benchmark-config.json`, bound to `BenchmarkOptions` through the Options pattern. Local runs and CI both read it. | Settings hard-coded in `Program.cs`, as today. Local and CI runs could then diverge. |
| D2 | Where policy lives | A separate library, `TripleStore.Benchmarks.Gate` | Policy inside the BenchmarkDotNet project. Its tests would load BenchmarkDotNet, and policy would mix with orchestration. |
| D3 | Run output | One JSON report per run and Scale, holding Environment Metadata and results together | A separate metadata file. It can drift from the results it describes (3.3). |
| D4 | Baseline layout | One file per Scale, `docs/performance/baselines/baseline_{1m,10m,100m}.json`, each holding one Hardware Fingerprint | Multi-fingerprint files. A fingerprint change forces a reviewed re-baseline (1.5), so M0 does not need multiple fingerprints per file. |
| D5 | Hardware Fingerprint | First 16 hex characters of the SHA-256 of `cpu=<model>;logical=<n>;memoryGiB=<g>`, where `g = floor(totalBytes / 2^30)` | Physical core count (excluded by the glossary). Exact memory bytes (they vary with small OS differences). |
| D6 | Where each Scale runs | 1M in hosted CI on pull requests. 10M and 100M on a Dedicated Benchmark Machine, on schedule or manual dispatch. | 100M in hosted CI. See the memory risk in Open Items. |
| D7 | Dedicated runner trust | Only scheduled and manually dispatched workflows target the dedicated runner. Pull requests never do. | Pull-request runs on a self-hosted machine. Code from untrusted forks would run on the dedicated hardware. |
| D8 | Gate thresholds and baselines come from the base branch | The gate reads its configuration, thresholds, budget register, and baselines from the base branch. The benchmark code under test comes from the pull request. | Reading them from the pull request. A change could then loosen its own gate. |
| D9 | Regression rule | A Gated Operation more than 10% slower is re-measured once. It fails only if the re-measurement is also more than 10% slower. | A single measurement (noise fails good changes). A mean-based rule (one outlier skews it). |
| D10 | Data for Core Operations | The Skewed Dataset at every Scale | LUBM or BSBM. Their triple counts per unit of scale are harder to control, and their expected results are harder to pin. |
| D11 | Concurrency budgets | A custom harness outside BenchmarkDotNet. Each lookup's latency goes into a preallocated sample array. | BenchmarkDotNet `[Benchmark]` with threads. BenchmarkDotNet reports per-invocation statistics, not per-lookup latency. |
| D12 | Query classification | dotNetRDF's SPARQL parser builds the algebra. The classifier subtracts the Query Engine's declared operator set. | Keyword matching on query text. It would misread keywords inside literals and comments (see 6.2 edge case). |
| D13 | Expected row counts | Computed once with dotNetRDF's Leviathan engine over the same Dataset at 1M and 10M, then committed to the Query Catalogue | Counts from `MinimalSparqlEngine` itself. That is not an independent oracle (PBT-13). |
| D14 | Query timing scales | Query-set timings at 1M and 10M. The 100M Scale runs Core Operations only, and the deferral is recorded in the catalogue with its reason. | Query timings at 100M, which need a reference run at that size. Recorded as 6.8. |
| D15 | Dataset format and storage | N-Triples files in `.benchmark-data/`, which is git-ignored. Only generator definitions, pins, and checksums are committed. | Committed datasets (several GB) or Git LFS. |
| D16 | Generator provenance | `tool_pins.json` records the URL, version, and SHA-256 of each Java generator. The skewed generator uses a PRNG implemented in this repository, not `System.Random`. | Latest-release downloads, and `System.Random`. Neither gives output that is repeatable across versions. |
| D17 | Environment metadata sources | CPU model, core counts, OS, .NET runtime, and BenchmarkDotNet version from BenchmarkDotNet's host information. Memory from `GC.GetGCMemoryInfo().TotalAvailableMemoryBytes`, which respects container limits. | Reading `/proc/meminfo`. That works on Linux only. |
| D18 | Budget values | Where a CONST-005 target exists, the stricter of the target and the derived limit applies. Point lookup: the lower of 200 ns and the baseline median times 1.25. Load: the higher of 200,000 quads per second, which applies at every Scale, and the baseline throughput divided by 1.25. Elsewhere, the derived limit alone. Each derivation is recorded. | Fixed numbers chosen without measurement. CONST-001 forbids approximate targets. The 1.25 factor is recorded in each derivation and can be changed at review. |
| D19 | Measurement validity | Release-only validation stays on. M0 removes `DisableOptimizationsValidator` from the shared configuration. | The current setting, which lets Debug-build numbers into baselines. |
| D20 | Toolchain | Keep the existing in-process no-emit toolchain for M0 so local and CI runs match what was already measured. Pilot runs measure its run-to-run spread before the gate is enabled. | Changing the toolchain now. It would add a variable before any baseline exists (AI-008). |
| D21 | Constitution scope | Repository-wide, with no exceptions: every C# project gets `TreatWarningsAsErrors` and analyzers, the whole solution is format-checked, and a version tag is format-checked before packaging (7.3 to 7.5, C11) | Limiting the work to the M0 projects. That leaves known constitution gaps in other projects. |

## Architecture

```mermaid
flowchart LR
  CFG[benchmark-config.json] --> RUN[Benchmark runner]
  RUN --> BDN[BenchmarkDotNet suite]
  RUN --> CONC[Concurrency budget harness]
  RUN --> ENV[Environment collector]
  BDN --> REP[Run report JSON]
  CONC --> REP
  ENV --> REP
  REP --> GATE[Regression gate policy]
  BASE[baselines/baseline_1m.json] --> GATE
  BUD[budget_register.json] --> GATE
  GATE --> JOB[CI job result and summary]
  DSCMD[Dataset command] --> DATA[.benchmark-data/*.nt]
  PINS[tool_pins.json] --> DSCMD
  MAN[dataset_checksums.json] --> DSCMD
  DATA --> RUN
  CAT[query_catalogue.md] --> RUN
```

## Components and Interfaces

### C1. Benchmark configuration

File: `benchmark/TripleStore.Benchmarks/benchmark-config.json`, bound to a typed `BenchmarkOptions` record. It contains:

- `configurationVersion`: recorded in every report.
- `job`: toolchain, warmup count, iteration count, and launch count for the default run.
- `scales`: for `1M`, `10M`, and `100M`, the exact `quadCount`, the `maxRunMinutes` limit, job overrides (for example, one iteration for load at 100M), and the BenchmarkDotNet filter that selects that Scale's benchmarks.
- `regression`: `thresholdPercent` (10) and `confirmationRuns` (1).
- `concurrency`: reader thread count and measurement duration. The reader count defaults to logical cores minus one, so the writer keeps one core.
- `outputDirectory`: `benchmark-results` by default.

Starting values for `maxRunMinutes` and the concurrency duration are set in task 10.2. Task 14.9 replaces them with values measured in the pilot (task 14.1). This design fixes the schema only. The runner validates the options at startup and refuses to run on invalid values (CEL-01).

Every field in this file is read from the base branch in pull-request runs (D8). Windows-only BenchmarkDotNet diagnosers, such as those in `BenchmarkDotNet.Diagnostics.Windows`, are excluded from this file, because the CI runner is Linux.

### C2. Benchmark runner

Entry point: `benchmark/TripleStore.Benchmarks/Program.cs`, which replaces the hard-coded configuration. The command line is:

- `run --scale <1M|10M|100M> --mode <baseline|gate>`

A run does the following, in order:

1. Load and validate `BenchmarkOptions`. Stop if validation fails.
2. Enable BenchmarkDotNet's Release-only validator (D19).
3. Resolve the Scale's Skewed Dataset and verify its digest against the Checksum Manifest. Load it into a Store and check that the Store holds exactly `quadCount` Quads before any timing starts (2.5).
4. Start a watchdog that uses an injected `TimeProvider`. If the run exceeds `maxRunMinutes`, it cancels the run, writes the report with `status = aborted`, and exits non-zero (2.7).
5. Run BenchmarkDotNet with the Scale's filter and job. Keep BenchmarkDotNet's JSON export as raw evidence in `outputDirectory`. It is not committed.
6. At 1M only, run the concurrency harness (C6).
7. Read the host environment (C3). Write the report (C4).
8. In `gate` mode, evaluate the report with the policy library (C5). Write the summary to standard output and, when set, to `$GITHUB_STEP_SUMMARY`. Exit non-zero on any failure.

`gate` mode re-measures only the flagged operations (D9). It passes the same BenchmarkDotNet filter with the names of flagged operations.

**Core Operations.** A new class, `CoreOperationBenchmarks`, covers the four Core Operations at every Scale. Its setup loads the Skewed Dataset once per process. The operations are:

| Core Operation | Implementation | Expected result source |
|---|---|---|
| Load | Ingest the Skewed Dataset into a new empty Store. Each invocation is one full load. At 10M and 100M each measurement is one full load in a separate process, repeated three times (14.6). | Dataset Quad count |
| Point lookup | `Store.Query(subject: probe)` | `expectedPointLookupRows` in the probe file |
| Pattern scan | `Store.Query(predicate: probe)` | `expectedPatternScanRows` in the probe file |
| Join | `MinimalSparqlEngine` executing the basic graph pattern that the Skewed query `S1` defines | Query Catalogue row for `S1` |

Point lookup and pattern scan use the Store's query API because the Query Engine has no join path outside SPARQL. Join uses the Query Engine's basic graph pattern path, which is the only join path the engine supports.

Existing classes (`QuadStoreLoadBenchmarks`, `QuadStoreQueryBenchmarks`, `PersistenceBenchmarks`, `SparqlEngineBenchmarks`, `ScalabilityBenchmarks`, `TriGLoaderBenchmarks`) keep their code (AI-008). The configuration's per-Scale filter decides which of them run at each Scale. Known constraints:

- `QueryAllTriples` calls `ToList()` on the whole store. It runs only at 1M, because at 10M or 100M it would materialize every Quad.
- `ScalabilityBenchmarks` (10M parameter) runs only at 10M, on the dedicated machine.

**Query-set benchmarks (C2a).** A new class, `QuerySetBenchmarks`, times each Executed Query at 1M and 10M. Setup loads one family's dataset at a time into a Store, once per process, outside the timed region, and releases it before the next family. `S1` is timed once, as the join Core Operation, and is skipped here. For each Executed Query, the class runs the 6.5 row-count check first, then times the query on `MinimalSparqlEngine`. The query list is read from the Query Catalogue (C8), so Unsupported Queries never enter it (6.4). Query operations are gated by baseline only, because 4.1 covers budgets for Core Operations.

### C3. Environment collector

Interface `IHostEnvironmentReader` with method `EnvironmentMetadata Read()`. The implementation reads BenchmarkDotNet's host information for CPU model, core counts, OS version, .NET runtime version, and BenchmarkDotNet version. It reads memory from `GC.GetGCMemoryInfo().TotalAvailableMemoryBytes` (D17). It is injected into the runner's constructor and composed at the application root (CDB-02, ASC-08).

The validation rule lives in the policy library (`EnvironmentMetadataValidator`), so it can be tested without BenchmarkDotNet. A missing or empty field produces an error that names the field (3.4).

### C4. Report and baseline schema

Policy library types: `BenchmarkReport`, `EnvironmentMetadata`, `OperationResult`, `ConcurrencyResult`, and `RunStatus` (`completed` or `aborted`). The JSON is generated with System.Text.Json source generation, so no reflection is used (PRD-001, PRD-002).

`schemaVersion` is `1`. A reader rejects any other value and does not guess at the format.

`ReportSerializer` exposes `Serialize` and `Deserialize`. Property 5 checks that the pair round-trips.

### C5. Regression gate (policy library)

Pure functions, each with one responsibility:

- `Compare(baselineMedianNs, measuredMedianNs, thresholdPercent)` returns `Within` or `Regressed(percentChange)`.
- `Decide(first, confirmation?)` returns `Pass` when the first measurement is within the threshold. It returns `Pass` when the confirmation is within the threshold. It returns `Fail` only when both are regressed.
- `CheckFingerprint(baseline, host)` returns `Match` or `Mismatch(expected, actual)` (1.5).
- `Evaluate(report, baseline, budgetRegister, thresholds)` returns one line per operation with the baseline Median, measured Median, and percentage change (1.6). It also returns the failures.
- `CheckBudget(budget, value)` passes a `ceiling` budget when `value <= threshold`, and a `floor` budget when `value >= threshold`.
- `Median(samples)` returns the middle value of a sorted copy, or the mean of the two middle values for an even count. It does not modify its input.

Two failure rules, stated in requirements 1.8 and 1.9:

- An operation in the report with no baseline entry fails the gate. The message tells the author to add the operation to the baseline in the same change (8.5).
- An operation in the baseline that is missing from the report also fails the gate. Silent loss of coverage is treated as a regression.

**Pending budgets.** A Pending Budget has no threshold, so it cannot be checked. In `baseline` mode, the run records the measured value and does not evaluate the budget (4.8). That lets tasks 14.3, 14.6, and 14.7 derive thresholds. In `gate` mode, a Pending Budget for the Scale being run fails the Benchmark Run and is named in the report (4.7). Budgets with a threshold are evaluated in both modes (4.3).

### C6. Concurrency budget harness

Runs at 1M only, on the Skewed Dataset.

- One writer thread appends Quads whose subjects are absent from the probe set, for the configured duration. The writer uses the Store's own append path, which takes the store's `ReaderWriterLockSlim`. The harness adds no locking of its own.
- The configured number of reader threads run point lookups using the probe subjects.
- Each lookup is timed with `Stopwatch.GetTimestamp()`. Samples go into a `long[]` sized before the run, so timing allocates nothing per operation (PMA-001).
- Writer throughput is appended Quads divided by elapsed seconds.
- Every thread runs in a `try` block that records its exception. The run fails if any thread recorded one. No exception is swallowed (UTR-005).
- Output: `concurrent_point_lookup_median_latency_ns` and `concurrent_append_quads_per_second`, both computed with the policy library's `Median` and checked against the Concurrent Read and Concurrent Write Budgets.

### C7. Dataset command

Project: `benchmark/TripleStore.Benchmarks.Datasets/`. Command:

```
dotnet run --project benchmark/TripleStore.Benchmarks.Datasets -c Release -- <lubm|bsbm|skewed> <1M|10M|100M>
```

A `--record` option writes a new checksum entry. Maintainers use it when they add or regenerate a dataset, and the change is reviewed like any other.

Steps. Writes go to a temporary file in the target directory, which keeps the operation commit-or-rollback (CEL-09, CEL-10):

1. Resolve the Scale to its exact Quad count.
2. If `.benchmark-data/<family>/<scale>.nt` exists and its SHA-256 matches `dataset_checksums.json`, exit successfully. This makes repeated runs cheap.
3. Otherwise, generate the dataset:
   - **Skewed:** the in-repo generator writes N-Triples. It uses a SplitMix64 PRNG with a fixed seed and a Zipf sampler based on rejection-inversion. It also writes `<scale>.probes.json`, which holds the probe subjects, predicates, and join query, with their expected row counts computed during generation.
   - **LUBM and BSBM:** check that `java` is on the path. If it is not, fail before any download, with an installation hint (CEL-01). Download the archive named in `tool_pins.json`, verify its SHA-256 (5.6), and extract it under `.benchmark-data/tools/`. Run the generator with the pinned seed. Concatenate the output and keep only the first `quadCount` lines (N-Triples has one triple per line).
4. Verify the temporary file's SHA-256 against the manifest. With `--record`, write the digest instead.
5. Move the file into place atomically. On failure at any step, delete the temporary file and exit non-zero.

**Scales.** The 1M datasets are generated and recorded first (task 9.8). The 10M datasets are generated and recorded before the reference row counts are computed (task 9.10). The 100M datasets are generated and recorded on the Dedicated Benchmark Machine (task 14.6).

**Loader input.** The Store's loader must accept N-Triples. `SinglePassTrigLoader` parses TriG, and N-Triples is a subset of TriG, but this is unverified. The first implementation task confirms it. If it does not hold, the dataset format changes, and this design is revisited.

### C8. Query catalogue and classifier

Query texts live in `benchmark/TripleStore.Benchmarks.Datasets/queries/{lubm,bsbm,skewed}/<id>.rq`.

The catalogue is `docs/performance/query_catalogue.md`. Its single table has these columns: `Id`, `Family`, `Status`, `Missing features`, `Expected rows 1M`, and `Expected rows 10M`. A section below the table lists the 100M deferral and its reason (D14). Each row is one query template. Where a template takes parameters from the pinned generator, the expected rows for each Scale are recorded in that row.

- **Parsing and rendering** happen in the policy library (`QueryCatalogueTable.Parse` and `QueryCatalogueTable.Render`). Property 13 checks that they round-trip.
- **Classification** happens in the Datasets project. dotNetRDF's SPARQL parser builds the algebra for each `.rq` file. The classifier collects the operator names used and subtracts the Query Engine's declared operator set, `QueryEngineCapabilities`. The remainder is the list of missing features (6.3).
- **Verification.** A test classifies every `.rq` file and checks that the result matches its catalogue row (6.1, 6.2). A second test runs every Executed query on `MinimalSparqlEngine` and checks that it does not throw. This confirms that the declared operator set is accurate.
- **Expected row counts** come from dotNetRDF's Leviathan engine over the same dataset (D13). Before the timing run, the runner executes each Executed query on `MinimalSparqlEngine` and checks its row count against the catalogue (6.5).

### C9. Continuous integration

New workflow: `.github/workflows/benchmark.yml`. The existing `publish.yml` changes only to add a format verification step before the build (7.5, C11).

| Job | Runner | Trigger | Work |
|---|---|---|---|
| `gate-1m` | `ubuntu-latest` | `pull_request`, `push` to `main` | Set up Java 21 (as `publish.yml` does) and .NET 10. Restore the dataset cache, keyed by manifest hash. Generate the three 1M datasets if needed. Run `run --scale 1M --mode gate`. Write the summary and upload the report. |
| `baseline-1m` | `ubuntu-latest` | `workflow_dispatch` with `mode=baseline` | Same as the gate, without comparison. The report is uploaded. A maintainer copies it into `docs/performance/baselines/` in a reviewed commit. |
| `scale-dedicated` | `[self-hosted, benchmark-dedicated]` | `workflow_dispatch` with a `mode` input (`baseline` or `gate`). A weekly `schedule` in `gate` mode is added in task 14.7. | Generate and run 10M and 100M. The job condition excludes `pull_request` events (D7). |
| `format-check` | `ubuntu-latest` | `pull_request` and `push` to `main`, as for `gate-1m` | Run `dotnet format QuadStore.sln --verify-no-changes` on the whole solution (7.4). |

Gate integrity (D8): the `gate-1m` job checks out the base branch into a second directory. Until the 1M baseline and the concurrency budgets exist (task 14.4), `gate-1m` runs as informational and is not a required check. It reads the configuration, budget register, and baseline from there, and runs the benchmark code from the pull request.

The dedicated runner is registered by its owner, outside this repository. If it is offline, the scheduled job fails. It does not fall back to hosted runners, because a silent substitution would mix hardware classes (RES-09).

### C10. Documentation layout

```
docs/performance/
  index.md                          entry point (new)
  benchmark_suite.md                moved from benchmark/TripleStore.Benchmarks/README.md
  datasets.md                       dataset commands, pins, families (new)
  budgets.md                        explanation of the budget register (new)
  query_catalogue.md                query classifications and expected counts (new)
  dedicated_machine.md              runbook for the dedicated runner (new)
  trade_off_log.md                  accepted regression trade-offs (7.2) (new)
  performance_context.md            moved from benchmark/PERFORMANCE_CONTEXT.md
  budget_register.json              machine-readable budgets and deferrals (new)
  dataset_checksums.json            machine-readable checksum manifest (new)
  baselines/baseline_1m.json        (new)
  baselines/baseline_10m.json       (new)
  baselines/baseline_100m.json      (new)
  history/2025_12_04_benchmark_results.md
  history/2025_12_04_roaringbms_benchmark_results.md
  history/2025_12_07_single_pass_trig_loader_benchmark_results.md
```

Each moved history file gets a one-line status note at the top. The note says the results were measured on Windows 11 with an Intel Core Ultra 7 265H, are not comparable with CI baselines, and are not gated. The rest of each file is left as written.

Also add `.benchmark-data/` and `benchmark-results/` to `.gitignore`.

Implementation convention: `benchmark/` keeps no Markdown after the move (8.3).

### C11. Repository-wide constitution compliance

The scope is every C# project in the Repository: `src/`, `test/`, `benchmark/`, and `samples/`. No exceptions are recorded (CFT-03, CFT-04, CFT-05).

- **Inventory test.** A test in `TripleStore.Benchmarks.Tests` lists every `*.csproj` in the Repository and every project in `QuadStore.sln`. It fails when a project is missing from the solution, or when it lacks `Nullable`, `TreatWarningsAsErrors`, or `EnableNETAnalyzers` (15.1).
- **Settings.** Every project sets `Nullable` to `enable`, `TreatWarningsAsErrors` to `true`, and `EnableNETAnalyzers` to `true`. Analyzer severities are defined once, in the root `.editorconfig`.
- **Measure, then enable.** Task 15.2 builds each project with warnings reported but not failing, and counts the warnings. It also records the files that fail `dotnet format`. Each warning is then fixed in code, or suppressed by its documented warning ID in the project file with a reason. Generated ANTLR sources (CEL-08) use documented IDs only.
- **Formatting.** `dotnet format QuadStore.sln --verify-no-changes` must pass on the whole solution. Formatting-only changes to existing files are part of this work (15.4).
- **CI.** `format-check` in `benchmark.yml` runs the same command on pull requests and on pushes to `main` (C9). `publish.yml` runs it before it builds packages on a version tag (15.5, 7.5).

## Data Models

**Benchmark report** (`report.json`, one per run):

| Field | Type | Notes |
|---|---|---|
| `schemaVersion` | int | Must be `1` |
| `scale` | string | `1M`, `10M`, or `100M` |
| `quadCount` | int64 | Exact count verified before timing |
| `configurationVersion` | string | From the configuration file |
| `status` | string | `completed` or `aborted` |
| `environment.cpuModel` | string | Required |
| `environment.logicalCores` | int | Required, at least 1 |
| `environment.physicalCores` | int | Required, at least 1 |
| `environment.totalMemoryBytes` | int64 | Required, at least 1 |
| `environment.operatingSystem` | string | Required |
| `environment.dotnetRuntime` | string | Required |
| `environment.benchmarkDotNet` | string | Required |
| `environment.hardwareFingerprint` | string | 16 hex characters |
| `operations[]` | list | Each with `name`, `coreOperation` (null, or `load`, `point_lookup`, `pattern_scan`, `join`), `medianNs`, `meanNs`, `stdErrorNs`, `measurementCount` |
| `concurrency[]` | list | Each with `name`, `metric`, `value`, `readerThreads` |

Times are in nanoseconds. A load operation's Median is the time for one full ingest.

**Budget register** (`docs/performance/budget_register.json`):

- `budgets[]`: `name`, `coreOperation`, `scale`, `kind` (`ceiling` or `floor`), `threshold`, `source` (`constitution_target`, `baseline_headroom`, or `pending_baseline`), and `derivation` (the baseline file and headroom used).
- `deferrals[]`: `budget` (for example, `concurrent_read` at `10M`), `scale`, and `reason`.

Ceiling budgets apply to latency in nanoseconds. Floor budgets apply to load throughput in quads per second.

**Checksum manifest** (`docs/performance/dataset_checksums.json`): one entry per family and Scale with `family`, `scale`, `quadCount`, `sha256`, `generator`, `generatorVersion`, `seed`, and `probesSha256`.

**Tool pins** (`benchmark/TripleStore.Benchmarks.Datasets/tool_pins.json`): one entry per external generator with `family`, `tool`, `version`, `url`, and `sha256`.

**Query catalogue table**: described in C8.

## Error Handling

| Failure | Behaviour | Requirement |
|---|---|---|
| Invalid configuration | Runner stops before any work | CEL-01 |
| Host metadata field unreadable | Run fails. No default is written. | 3.4 |
| Store count differs from `quadCount` | Run fails before timing | 2.5 |
| Run exceeds `maxRunMinutes` | Watchdog cancels, writes an `aborted` report, exits non-zero. An aborted report cannot be promoted to a baseline. | 2.7 |
| Operation over threshold on first measurement | Re-measured once. Fails only if the re-measurement is also over threshold. | 1.3 |
| Fingerprint does not match the baseline | Gate fails and reports the host fingerprint | 1.5 |
| Operation has no baseline entry, or a baselined operation is missing | Gate fails, naming the operation | 1.8, 1.9 |
| Measured value violates a budget | Run fails | 4.3 |
| Concurrency thread throws | Exception recorded and run fails. Nothing is swallowed. | UTR-005 |
| Dataset download fails or digest differs | Temporary file deleted. Nothing is committed. Exit non-zero with expected and actual digests. | 5.6, CEL-09 |
| `java` missing for LUBM or BSBM | Fails before any download, with an installation hint | CEL-01 |
| Generator output shorter than `quadCount` | Fails and deletes the temporary file | 5.4 |
| Query row count differs from catalogue | Run fails before timing | 6.5 |
| Executed query throws in `MinimalSparqlEngine` | Run fails. The query is not skipped. | 6.5 |
| Unknown report `schemaVersion` | Reader rejects the file | C4 |
| Dedicated runner offline | Scheduled job fails. Hosted runners are not substituted. | RES-09 |

## Testing Strategy

**Property tests** (`TripleStore.Benchmarks.Tests`, FsCheck.Xunit, at least 100 iterations each) cover the policy library and the generators. The specific properties follow in Correctness Properties.

**Example tests** cover the following:

- Configuration binding and the rejection of invalid values.
- The LUBM and BSBM command lines, using a fake process runner.
- The download path, using a fake HTTP handler, including a digest mismatch.
- The `java`-missing error.
- Concurrency budget coverage: each budget has a benchmark that checks it (4.2).
- The register's deferral entries for 10M and 100M concurrency, each with a reason (4.6).
- The file-naming check for `docs/performance/` (8.4).
- Query classification of every LUBM and BSBM query file (6.1, 6.2).
- The Scale parser, which maps `1M`, `10M`, and `100M` to exact counts.
- The repository-wide inventory test, which covers every project in the Repository (7.3).

**Integration tests** (CONST-004: end-to-end, realistic volumes):

- Generate the 1M dataset for each family twice, from a clean directory, and check that the digests match (5.5 for LUBM and BSBM).
- Run `run --scale 1M --mode baseline` on a hosted runner, then `run --scale 1M --mode gate` against that baseline. The report must round-trip, and the gate must pass.
- The `QuerySetBenchmarks` run at 1M matches the catalogue row count of every Executed Query (6.5, 6.7).

**Acceptance checks:**

- Deliberate 15% slowdown (1.4): apply an injected delay in a fork of the repository, or in a scratch clone that the source repository does not track. Open a pull request from the fork into the source repository's `main`, so `gate-1m` runs on the base-branch configuration (D8). Confirm that the job fails, then close the pull request without merging. The injected code never enters the source repository's branches (AI-002).
- Pilot stability (D20): run the 1M suite several times on a hosted runner before the gate is enabled. If any Gated Operation's run-to-run spread exceeds 10%, stop and bring the result back for a decision. The threshold is not changed silently.
- Dedicated machine (2.4): run 10M and 100M once, then review and commit the baselines.

**Regression protection.** M0 changes no `QuadStore.Core` code. The existing solution test run, including the W3C compliance tests (CONST-004), must stay green.

## Correctness Properties

A property is a statement that holds for every valid input. Each property below has one FsCheck.Xunit test with at least 100 iterations. FsCheck shrinks failing inputs and prints the replay seed and classification labels, so each failure is reproducible (PBT-08, PBT-10, PBT-16). Properties 1 to 8 and 11 to 13 are reference-model or invariant checks. Properties 9 and 10 are metamorphic checks.

### Property 1: Threshold comparison rule

*For any* baseline Median `b > 0`, measured Median `m >= 0`, and threshold `t >= 0`, `Compare(b, m, t)` returns `Regressed` if and only if `(m - b) / b * 100 > t`, and returns `Within` otherwise.

**Validates: Requirements 1.2, 1.3**

### Property 2: Two-measurement decision

*For any* baseline Median `b > 0`, first measured Median `m1 >= 0`, and threshold `t`:

- If `Compare(b, m1, t)` is `Within`, then `Decide` returns `Pass` without requiring a confirmation.
- If `Compare(b, m1, t)` is `Regressed`, then `Decide` returns `Fail` if and only if the confirmation `m2` is also `Regressed` against the same baseline.

**Validates: Requirements 1.3, 1.4**

### Property 3: Per-operation comparison completeness

*For any* non-empty list of operations with distinct names, each with a baseline Median and a measured Median, `Evaluate` returns exactly one comparison per name. Each comparison uses that name's own baseline Median. The result does not change when the operation list is permuted. When the report's name set and the baseline's name set differ, `Evaluate` reports a failure.

**Validates: Requirements 1.2**

### Property 4: Hardware fingerprint identity

*For any* two host descriptions `a` and `b`, each with a CPU model, a logical core count, a physical core count, and a total memory in bytes:

`Fingerprint(a) = Fingerprint(b)` if and only if `a` and `b` have the same CPU model, the same logical core count, and the same value of `floor(totalMemoryBytes / 2^30)`.

The physical core count never affects the fingerprint. Two hosts with equal fingerprints are treated as the same hardware class.

**Validates: Requirements 1.5**

### Property 5: Report round-trip

*For any* valid `BenchmarkReport` `r`, `Deserialize(Serialize(r))` equals `r`. The Environment Metadata and the operation results in the deserialized report equal those in `r`, and both sections come from the same serialized document.

**Validates: Requirements 2.3, 3.3**

### Property 6: Environment completeness

*For any* Environment Metadata in which a generated subset `S` of the required fields is replaced by a null, empty, or non-positive value, `EnvironmentMetadataValidator.Validate` returns failures that name exactly the fields in `S`. When `S` is empty, validation returns no failures.

**Validates: Requirements 3.4**

### Property 7: Budget check

*For any* measured value `v`, threshold `t`, and budget kind `k` in `{ceiling, floor}`, `CheckBudget` fails if and only if `k = ceiling` and `v > t`, or `k = floor` and `v < t`.

**Validates: Requirements 4.3**

### Property 8: Median

*For any* non-empty finite sequence `xs`, `Median(xs)` equals the middle element of a sorted copy of `xs`, or the mean of the two middle elements when the count is even. The input sequence is not modified.

**Validates: Requirements 1.2, 4.4**

### Property 9: Exact-count truncation

*For any* sequence of `L` lines and any target `N >= 0`, `Truncate(lines, N)` contains exactly `min(L, N)` lines. Those lines are the first `min(L, N)` lines of the input. Truncating twice is the same as truncating once to the smaller target: `Truncate(Truncate(lines, N), M) = Truncate(lines, min(N, M))`.

**Validates: Requirements 2.5, 5.4**

### Property 10: Skewed generator determinism and prefix

*For any* seed `s` and sizes `0 <= n <= m <= 5000`:

- Generating `(s, n)` twice produces byte-identical output.
- The output for `(s, n)` is a byte prefix of the output for `(s, m)`.

Design constraint: the subject universe and sampler parameters depend only on the seed and the fixed configuration, never on the requested size. The prefix property depends on this constraint.

**Validates: Requirements 5.5**

### Property 11: Digest verification

*For any* byte sequence `b` and expected digest string `d`, `Verify(b, d)` succeeds if and only if `d` equals the lowercase hexadecimal SHA-256 of `b`, compared case-insensitively.

**Validates: Requirements 5.6**

### Property 12: Query classification

*For any* query built from a basic graph pattern and any subset of SPARQL operator clauses, with keyword-like text optionally placed inside string literals or comments:

- The missing-feature set returned by the classifier equals the clauses used by the query minus `QueryEngineCapabilities`. Keywords inside literals and comments do not count.
- The status is `Unsupported` if and only if the missing-feature set is non-empty.

**Validates: Requirements 6.2, 6.3**

### Property 13: Query catalogue round-trip

*For any* list of valid catalogue rows, where feature names and notes may contain `|` and `\`, `QueryCatalogueTable.Parse(QueryCatalogueTable.Render(rows))` equals `rows`.

**Validates: Requirements 6.1, 6.3**

## Traceability

| Requirement | Design element | Verification |
|---|---|---|
| 1.1 | D1, C1, C2 | Example test on configuration binding and workflow command |
| 1.2 | C5 `Compare` and `Evaluate`, C9 | Properties 1, 3, 8 |
| 1.3 | C5 `Decide`, Error Handling | Properties 1, 2 |
| 1.4 | C5, acceptance check | Property 2 and the pull request from a fork |
| 1.5 | C3, C5 `CheckFingerprint`, D5 | Property 4; gate example test (12.2) |
| 1.8, 1.9 | C5 failure rules | Example tests in 12.2 |
| 1.6 | C5 `Evaluate` report | Example test on report format |
| 1.7 | C9 `gate-1m` job | Example test on workflow definition |
| 2.1 | C10 baseline files | Example test on the three files |
| 2.2 | C10, Data Models | Repository check |
| 2.3 | C4, D3 | Property 5 |
| 2.4 | C9 `scale-dedicated`, acceptance check | Dedicated run, reviewed |
| 2.5 | C2 step 3, C7 truncation | Property 9 (truncation); store-count example test (11.8) |
| 2.6 | C1 `scales`, C2 | Example test on settings |
| 2.7 | C2 step 4, Error Handling | Example test with a fake `TimeProvider` |
| 3.1, 3.2 | C3, Data Models | Example test on the host reader |
| 3.3 | C2 step 7, C4 | Property 5 |
| 3.4 | C3, C4 validator | Property 6 |
| 4.1 | Budget register, Data Models | Example test: twelve entries |
| 4.2 | C2 `CoreOperationBenchmarks`, C6 | Example test on the mapping |
| 4.3 | C5 `CheckBudget` | Property 7 |
| 4.4 | C6, `Median` | Property 8 and the integration run |
| 4.5 | C6 | Integration run |
| 4.6 | Budget register `deferrals` | Example test: two deferrals, each with a reason |
| 5.1 to 5.3 | C7 command table | Example test on command resolution |
| 5.4 | C7 steps 1 to 5 | Integration run per family, with Property 9 |
| 5.5 | C7, skewed generator | Property 10 and integration run for LUBM and BSBM |
| 5.6 | C7 step 4 | Property 11 |
| 5.7 | D15, `.gitignore` | Repository check |
| 6.1 | C8 catalogue | Property 13 and example test |
| 6.2, 6.3 | C8 classifier | Property 12 |
| 6.4 | C2 query list, C8 | Example test on the list and the rewrite path |
| 6.5 | C8 expected counts, Error Handling | Example test and 1M integration run |
| 6.6 | Overview (no Core changes) | Diff review and regression run |
| 7.1 | This spec's Introduction | Example test |
| 7.2 | C10 `trade_off_log.md` | Review |
| 8.1 to 8.5 | C10 layout, D3, D15 | Example test (8.4), repository checks (8.1 to 8.3, 8.5) |
| 4.7, 4.8 | C5 pending budgets | Gate-mode and baseline-mode tests in 12.2, check in 14.8 |
| 6.7 | C2a `QuerySetBenchmarks` | Example test (11.8), integration run at 1M (11.10) |
| 6.8 | D14, C8 | Catalogue review |
| 7.3 | CFT-03, C11; tasks 2.3, 10.3, 15.1 to 15.3 | Inventory test (15.1) |
| 7.4 | CFT-05, C11; tasks 12.3, 15.4 | Example test (12.4) and whole-solution format run (15.4) |
| 7.5 | CFT-05, C11; task 15.5 | Publish workflow check (16.5) |

## Open Items and Risks

1. **No Dedicated Benchmark Machine exists.** The 10M and 100M baselines (2.4) cannot be produced until one is registered. Its owner, CPU, memory, and disk must be specified before the first scheduled run.
2. **100M memory is unproven.** The 2025-12-04 results list 691 MB at 1M triples under a column labelled "Memory". If that is retained memory, 100M needs about 69 GB. GitHub's standard Linux runner for public repositories has 16 GiB ([GitHub blog announcement](https://blog.github.com/news-insights/product-news/github-hosted-runners-double-the-power-for-open-source/)). The pilot measures peak working set at 1M and 10M before the dedicated machine is sized. Whether the Store stays memory-mapped for 100M is also unresolved.
3. **Hosted-runner noise against the 10% threshold.** D20's pilot runs decide whether the gate is reliable enough to enable. If a Gated Operation's spread exceeds 10%, the design is returned for a decision. The threshold is not changed silently.
4. **Hosted-fleet drift.** If GitHub changes the CPU model of its runners, the fingerprint changes and the gate fails until a reviewed re-baseline (1.5). Expect this to happen occasionally.
5. **External generators.** The LUBM and BSBM command lines, pinned download URLs, and seed handling must be confirmed against the pinned versions in the first implementation task (C7).
6. **N-Triples loading.** The Store's loader must accept N-Triples (C7). This is unverified. If it fails, the dataset format changes.
7. **Core Operation expected results.** The probe counts from the skewed generator are only as good as the generator's bookkeeping. An independent check at 1M must confirm them before they are trusted.
8. **Decisions made in the remediation pass:** D14 is recorded as 6.8. D18 applies the stricter of the CONST-005 target and the derived limit. Confirm both at review.
9. **Gate policy for new and removed operations** is fixed by requirements 1.8 and 1.9. An operation added to the suite must be baselined in the same change, and a removed operation must be removed from the baseline in the same change.
10. **Existing constitution gaps.** No C# project in the Repository sets `TreatWarningsAsErrors`, and no project has a repository-wide format check. Both are fixed in M0 with no exceptions (7.3, 7.4, 7.5, C11).
11. **`QueryAllTriples` materializes every result.** It runs only at 1M (C2).
12. **Historical results are not comparable.** The three history files were measured on Windows 11 with an Intel Core Ultra 7 265H. They are kept for reference and are not gated.
