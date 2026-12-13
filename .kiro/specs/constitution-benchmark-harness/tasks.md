# Implementation Plan: Constitution and Benchmark Harness (M0)

## Overview

Implement milestone M0 in layers. First, the policy library is built test-first, with each property test written and seen to fail before its implementation. Second, the dataset command produces reproducible datasets. Third, the benchmark runner, the Core Operations, and the CI gate are built. Last, baselines, budgets, and documentation are finalized. Each layer ends with a checkpoint. Repository-wide compliance (group 15) makes the whole solution pass the warnings-as-errors and format checks, with no exceptions.

The work follows the Constitution's test-first rule (TDD-001 to TDD-003), its acceptance-criteria gate (AI-004), and its rule that diagnostic and experimental code lives outside the repository (AI-002). The decisions in the design are used as written: D14 (no query timings at 100M), D18 (the stricter of the CONST-005 target and the 1.25 headroom), and the rule that the gate fails on operations that have no baseline (C5).

## Tasks

- [ ] 1. Resolve external unknowns in a spike outside the repository
  - [ ] 1.1 Confirm the LUBM and BSBM generators
    - In a scratch directory outside the repository, download the candidate LUBM UBA and BSBM generator versions
    - Record the version, URL, and SHA-256 of each for `tool_pins.json`
    - Confirm the generator invocation, the seed option, and that two runs with the same seed produce identical output at a small size
    - Confirm that the BSBM query generator produces Explore and Business Intelligence query instances for a given Scale
    - _Requirements: 5.1, 5.2, 5.5_

  - [ ] 1.2 Confirm that the Store loader accepts N-Triples
    - Load a small N-Triples file through the Store's loader path, outside the repository, and check the resulting Quad count and terms
    - If the loader rejects N-Triples, stop and bring the result back, because the dataset format in D15 changes
    - _Requirements: 5.4, 2.5_

  - [ ] 1.3 Confirm host metadata fields in BenchmarkDotNet 0.14.0
    - Check that `HostEnvironmentInfo` and its `CpuInfo` expose the CPU model, logical core count, and physical core count, by reading the package source or running a scratch program outside the repository
    - Record any missing field, so that task 10.6 can take it from another source
    - _Requirements: 3.1, 3.2_

  - [ ] 1.4 Checkpoint: spike results reviewed
    - Record the spike outcomes in the design's Open Items
    - Confirm that D15 and C3 still hold, and ask the user if any result changes a decision
    - _Requirements: 5.5, 3.1_

- [ ] 2. Create the new projects and test scaffolding
  - [ ] 2.1 Create the `TripleStore.Benchmarks.Gate` class library
    - Create `benchmark/TripleStore.Benchmarks.Gate/TripleStore.Benchmarks.Gate.csproj` targeting `net10.0`, with `Nullable` enabled and `TreatWarningsAsErrors` set (CFT-02, CFT-03)
    - Add the project to `QuadStore.sln`, enable .NET analyzers (`EnableNETAnalyzers`), and make severities follow the root `.editorconfig` (CFT-04)
    - _Requirements: 1.2, 1.5_

  - [ ] 2.2 Create the `TripleStore.Benchmarks.Datasets` console project
    - Create `benchmark/TripleStore.Benchmarks.Datasets/` with a `net10.0` project file set up as in 2.1, including analyzers, and a reference to `QuadStore.Core`, which brings in dotNetRDF. Confirm the dotNetRDF version before relying on it
    - Create the `queries/lubm`, `queries/bsbm`, and `queries/skewed` folders and an empty `tool_pins.json`
    - Add the project to the solution
    - _Requirements: 5.1, 6.1_

  - [ ] 2.3 Create the `TripleStore.Benchmarks.Tests` xUnit project
    - Create `test/TripleStore.Benchmarks.Tests/` referencing the Gate and Datasets projects, with xUnit 2.6.6, FluentAssertions, FsCheck.Xunit 3.3.2, and Microsoft.NET.Test.Sdk. Set `Nullable` enabled, `TreatWarningsAsErrors` set, and .NET analyzers enabled (CFT-02, CFT-03, CFT-04). Do not copy `QuadStore.Tests.csproj` as it is, because it does not set `TreatWarningsAsErrors`
    - Add the project to the solution and confirm that an empty test run passes
    - _Requirements: 4.2, 7.3_

  - [ ] 2.4 Update `.gitignore` for generated data and results
    - Add `.benchmark-data/` and `benchmark-results/`
    - _Requirements: 5.7_

- [ ] 3. Implement comparison, the gate decision, and the median
  - [ ] 3.1 Write property test for the threshold comparison rule
    - **Property 1: Threshold comparison rule**
    - Create `ComparisonPropertyTests` with a generator for baseline `b > 0`, measured `m >= 0`, and threshold `t >= 0`
    - Write the test before `Compare` exists, and observe it fail (TDD-003)
    - **Validates: Requirements 1.2, 1.3**

  - [ ] 3.2 Implement `Compare`
    - Implement `ComparisonOutcome` (`Within` or `Regressed(percentChange)`) and `Compare(baseline, measured, thresholdPercent)` as a pure function
    - Make the test from 3.1 pass with the smallest change (TDD-006)
    - _Requirements: 1.2, 1.3_

  - [ ] 3.3 Write property test for the two-measurement decision
    - **Property 2: Two-measurement decision**
    - Test that `Decide` returns `Pass` without a confirmation when the first measurement is within the threshold, and returns `Fail` only when both measurements are regressed
    - **Validates: Requirements 1.3, 1.4**

  - [ ] 3.4 Implement `Decide`
    - Implement `GateDecision` and `Decide(first, confirmation?)`
    - Make the test from 3.3 pass
    - _Requirements: 1.3, 1.4_

  - [ ] 3.5 Write property test for the median
    - **Property 8: Median**
    - Test the median against a sort-based reference, and check that the input is not modified
    - **Validates: Requirements 1.2, 4.4**

  - [ ] 3.6 Implement `Median`
    - Implement the median on a copied array, using the mean of the two middle values for an even count
    - Make the test from 3.5 pass
    - _Requirements: 4.4_

- [ ] 4. Implement budgets, fingerprints, and environment validation
  - [ ] 4.1 Write property test for budget checks
    - **Property 7: Budget check**
    - Generate values, thresholds, and ceiling or floor kinds, and check the exact failure rule
    - **Validates: Requirements 4.3**

  - [ ] 4.2 Implement the budget model and `CheckBudget`
    - Implement `Budget` (name, coreOperation, scale, kind, threshold, source, derivation) and `CheckBudget`
    - Make the test from 4.1 pass
    - _Requirements: 4.1, 4.3_

  - [ ] 4.3 Write property test for hardware fingerprints
    - **Property 4: Hardware fingerprint identity**
    - Generate pairs of host descriptions. Check that fingerprints are equal exactly when the CPU model, logical core count, and whole GiB of memory are equal, and that the physical core count never matters
    - **Validates: Requirements 1.5**

  - [ ] 4.4 Implement the fingerprint and `CheckFingerprint`
    - Implement the 16-character SHA-256 fingerprint with the D5 key, and `CheckFingerprint`, which returns `Match` or `Mismatch(expected, actual)`
    - Make the test from 4.3 pass
    - _Requirements: 1.5_

  - [ ] 4.5 Write property test for environment completeness
    - **Property 6: Environment completeness**
    - Generate subsets of required fields to blank, and check that the failure list names exactly that subset
    - **Validates: Requirements 3.4**

  - [ ] 4.6 Implement `EnvironmentMetadataValidator`
    - Implement validation of the required fields, with a named failure for each field that is null, empty, or non-positive
    - Make the test from 4.5 pass
    - _Requirements: 3.4_

- [ ] 5. Implement the report schema and gate evaluation
  - [ ] 5.1 Write property test for report round-trip
    - **Property 5: Report round-trip**
    - Generate valid `BenchmarkReport` values with environment, operations, concurrency results, and both statuses. Check that `Deserialize(Serialize(r))` equals `r`
    - **Validates: Requirements 2.3, 3.3**

  - [ ] 5.2 Implement the report model and serializer
    - Implement `BenchmarkReport`, `EnvironmentMetadata`, `OperationResult`, `ConcurrencyResult`, `RunStatus`, and `ReportSerializer` with System.Text.Json source generation (PRD-001, PRD-002)
    - Add an example test that rejects any `schemaVersion` other than `1`
    - Make the test from 5.1 pass
    - _Requirements: 2.2, 2.3, 3.3_

  - [ ] 5.3 Write property test for gate evaluation
    - **Property 3: Per-operation comparison completeness**
    - Generate operation lists with distinct names. Check that each operation gets one comparison that uses its own baseline, that permuting the list does not change the results, and that mismatched name sets fail
    - **Validates: Requirements 1.2**

  - [ ] 5.4 Implement `Evaluate`
    - Implement `Evaluate(report, baseline, budgets, thresholds)`. It returns one line per operation with the baseline Median, the measured Median, and the percentage change, plus the failures, the ungated operations, and the missing operations
    - Make the test from 5.3 pass
    - _Requirements: 1.2, 1.6_

  - [ ] 5.5 Checkpoint: policy library complete
    - Run the Gate test project and confirm that Properties 1 to 8 pass
    - _Requirements: 1.2, 1.5, 3.4, 4.3_

- [ ] 6. Implement the query catalogue table and the classifier
  - [ ] 6.1 Write property test for the catalogue round-trip
    - **Property 13: Query catalogue round-trip**
    - Generate valid rows whose feature names and notes may contain `|` and `\`. Check that `Parse(Render(rows))` equals `rows`
    - **Validates: Requirements 6.1, 6.3**

  - [ ] 6.2 Implement `QueryCatalogueTable` parse and render
    - Implement escaping for `|` and `\`, strict parsing that rejects malformed rows, and rendering
    - Make the test from 6.1 pass
    - _Requirements: 6.1, 6.3_

  - [ ] 6.3 Write example tests for `QueryEngineCapabilities`
    - For each operator the engine is declared to support, run an example query on `MinimalSparqlEngine` and check that it executes without throwing
    - _Requirements: 6.2_

  - [ ] 6.4 Declare `QueryEngineCapabilities`
    - Declare the operator set that `MinimalSparqlEngine` supports, based on its tested behaviour, in the Datasets project
    - Make the tests from 6.3 pass
    - _Requirements: 6.2, 6.6_

  - [ ] 6.5 Write property test for query classification
    - **Property 12: Query classification**
    - Generate basic graph pattern queries with random clause subsets, and keyword-like text inside string literals and comments. Check the missing-feature set and the status rule against the reference
    - **Validates: Requirements 6.2, 6.3**

  - [ ] 6.6 Implement the classifier with dotNetRDF
    - Implement the classifier. It parses with dotNetRDF, collects the operator names in the algebra, and subtracts `QueryEngineCapabilities`
    - Make the test from 6.5 pass
    - _Requirements: 6.2, 6.3_

- [ ] 7. Author the standard query sets and build the catalogue
  - [ ] 7.1 Author the Skewed query set
    - Write the Skewed query files under `benchmark/TripleStore.Benchmarks.Datasets/queries/skewed/`, including `S1`, the join that serves as the Core Operation
    - _Requirements: 6.1, 5.3_

  - [ ] 7.2 Author the LUBM query set
    - Write the 14 LUBM query files, with the instance parameters that the pinned LUBM generator uses
    - _Requirements: 6.1, 5.1_

  - [ ] 7.3 Author the BSBM query set
    - Write the BSBM Explore and Business Intelligence query templates. Bind each template to the parameters that the pinned query generator, confirmed in task 1.1, produces for each Scale, and record the expected rows for each Scale in the template's catalogue row (C8)
    - _Requirements: 6.1, 5.2_

  - [ ] 7.4 Generate the Query Catalogue
    - Run the classifier over every `.rq` file, and write `docs/performance/query_catalogue.md` with one row per query template, its status, and its missing features
    - Add the 100M deferral section with its reason (D14)
    - _Requirements: 6.1, 6.2, 6.3, 6.8_

  - [ ] 7.5 Record expected row counts
    - Compute the expected row count of every Executed query at 1M and 10M, using a one-time reference run with dotNetRDF's Leviathan engine over the datasets from tasks 9.8 and 9.10. Keep the reference code outside the repository (AI-002)
    - Write the counts into the catalogue's expected-row columns. They are the only oracle for 6.5
    - _Requirements: 6.5_

  - [ ] 7.6 Write the catalogue consistency test
    - Example test: every `.rq` file has exactly one catalogue row, its status matches the classifier, and every Unsupported row names its missing features, and the catalogue records the 100M deferral with its reason (6.8)
    - _Requirements: 6.1, 6.2, 6.3, 6.8_

  - [ ] 7.7 Checkpoint: catalogue consistent
    - Run the Datasets and Tests projects, and confirm that the consistency test and the catalogue round-trip pass
    - _Requirements: 6.1, 6.5_

- [ ] 8. Implement the Skewed generator and dataset primitives
  - [ ] 8.1 Write property test for generator determinism and prefix
    - **Property 10: Skewed generator determinism and prefix**
    - Generate seeds and sizes up to 5,000. Check that repeated generation gives identical bytes, and that the output for a smaller size is a prefix of the output for a larger size. The subject universe must depend only on the seed
    - **Validates: Requirements 5.5**

  - [ ] 8.2 Implement the SplitMix64 PRNG and the Zipf sampler
    - Implement the fixed PRNG and a rejection-inversion Zipf sampler. Do not use `System.Random`
    - _Requirements: 5.5_

  - [ ] 8.3 Implement the Skewed generator and the probe file
    - Implement N-Triples output with a subject universe that does not depend on the requested size. Write the `<scale>.probes.json` sidecar, with probe subjects, predicates, and expected row counts computed during generation
    - Make the test from 8.1 pass
    - _Requirements: 5.5, 2.5_

  - [ ] 8.4 Write example tests for the probe expected counts
    - At a small size, check each probe's expected count against an independent count from a separate scan of the generated output
    - _Requirements: 2.5_

  - [ ] 8.5 Write property test for exact-count truncation
    - **Property 9: Exact-count truncation**
    - Generate line sequences and targets. Check the line count, the prefix relation, and the idempotence rule
    - **Validates: Requirements 2.5, 5.4**

  - [ ] 8.6 Implement `Truncate`
    - Implement line truncation over a streamed input, so that a 100M-line file is never loaded into memory
    - Make the test from 8.5 pass
    - _Requirements: 2.5, 5.4_

  - [ ] 8.7 Write property test for digest verification
    - **Property 11: Digest verification**
    - Generate byte sequences and expected digests, using both upper and lower case hex. Check that verification accepts exactly when the digests match
    - **Validates: Requirements 5.6**

  - [ ] 8.8 Implement `Verify`
    - Implement the SHA-256 verification with a case-insensitive comparison
    - Make the test from 8.7 pass
    - _Requirements: 5.6_

- [ ] 9. Implement the dataset command
  - [ ] 9.1 Write example tests for scale resolution and the command surface
    - Check that `1M`, `10M`, and `100M` resolve to their exact counts, that every family and Scale combination resolves, and that unknown inputs are rejected
    - _Requirements: 5.1, 5.2, 5.3_

  - [ ] 9.2 Implement the command surface and the idempotent fast path
    - Implement the `<family> <scale>` command, the `--record` option, and a fast path that exits successfully when the existing file's digest matches the manifest
    - Make the test from 9.1 pass
    - _Requirements: 5.4, 5.1, 5.2, 5.3_

  - [ ] 9.3 Write example tests for atomic writes and rollback
    - Check that a failure at any step leaves no temporary file and exits non-zero. Check that a digest mismatch reports the expected and actual digests
    - _Requirements: 5.6, 5.4_

  - [ ] 9.4 Implement atomic writes and rollback
    - Write to a temporary file in the target directory, verify it, and move it into place atomically. Delete the temporary file on any failure
    - Make the tests from 9.3 pass
    - _Requirements: 5.6, 5.4_

  - [ ] 9.5 Write example tests for the external generator path
    - Using a fake process runner and a fake HTTP handler, check that a missing `java` fails before any download, that the pinned archive is downloaded, that a digest mismatch aborts, and that the generator arguments are correct
    - _Requirements: 5.2, 5.6, 5.4_

  - [ ] 9.6 Implement the LUBM and BSBM adapters
    - Write `tool_pins.json` with the versions and digests confirmed in task 1.1. Then implement the `java` check, the pinned download and extraction under `.benchmark-data/tools/`, the generator run with the pinned seed, and the concatenate-and-truncate step
    - Make the tests from 9.5 pass
    - _Requirements: 5.1, 5.2, 5.4, 5.6_

  - [ ] 9.7 Write integration test for dataset reproducibility at 1M
    - Generate each family at 1M twice, from a clean directory, and check that the digests match. This needs Java and network access
    - _Requirements: 5.5, 5.4_

  - [ ] 9.8 Record the manifests
    - Run `--record` to write `dataset_checksums.json` for all families at 1M. Review the diff in a pull request
    - _Requirements: 5.6, 5.7, 8.2_

  - [ ] 9.9 Checkpoint: datasets reproducible
    - Confirm that 9.7 passes and the manifest matches, and that a clean machine regenerates each 1M dataset with one command
    - _Requirements: 5.4, 5.5_

  - [ ] 9.10 Generate and record the 10M datasets
    - Generate each family at 10M and record its manifest entry with `--record`. Dataset files stay in `.benchmark-data/`. Review the 10M digests in `dataset_checksums.json` alongside the 1M digests from 9.8
    - Run after 9.9, so that the 10M reference row counts in 7.5 have their input
    - _Requirements: 5.1, 5.2, 5.3, 5.6, 8.2_

- [ ] 10. Implement the benchmark configuration and the runner
  - [ ] 10.1 Write example tests for configuration binding
    - Check that a valid `benchmark-config.json` binds to `BenchmarkOptions`, and that invalid values (missing Scales, non-positive quad counts, a negative threshold) stop the runner. Place the `BenchmarkOptions` model in the Gate library so the tests can reference it
    - _Requirements: 1.1, 2.6_

  - [ ] 10.2 Create `benchmark-config.json` and the options binding
    - Create `benchmark/TripleStore.Benchmarks/benchmark-config.json` with the schema from C1, and set the values the design fixes: the threshold, confirmation runs, output directory, and Scale quad counts. Bind it through the Options pattern, and validate it at startup. Set starting values for the pilot-measured fields (`maxRunMinutes` and the concurrency duration), which task 14.9 replaces with measured values. Exclude Windows-only diagnosers, such as those in `BenchmarkDotNet.Diagnostics.Windows`, from the configuration (C1)
    - Make the tests from 10.1 pass
    - _Requirements: 1.1, 2.6_

  - [ ] 10.3 Replace the hard-coded Benchmark Run entry point
    - Replace `Program.cs` with the `run --scale <1M|10M|100M> --mode <baseline|gate>` command. Remove `DisableOptimizationsValidator`, keep the Release-only validator, and read the artifact directory from configuration
    - Set `TreatWarningsAsErrors` on `TripleStore.Benchmarks.csproj`. Fix any warning in `Program.cs` and the new classes. A warning in an existing benchmark class that must stay unchanged is suppressed by its warning ID in the project file, with a reason, not by a pragma (CFT-03)
    - _Requirements: 1.1, 2.6, 7.3_

  - [ ] 10.4 Write example tests for the watchdog
    - Use a fake `TimeProvider` to check that a run exceeding `maxRunMinutes` is cancelled, writes an `aborted` report, and exits non-zero
    - _Requirements: 2.7_

  - [ ] 10.5 Implement the watchdog
    - Implement the watchdog and the aborted-report path
    - Make the tests from 10.4 pass
    - _Requirements: 2.7_

  - [ ] 10.6 Implement the environment collector
    - Implement `IHostEnvironmentReader` with BenchmarkDotNet's host data and `GC.GetGCMemoryInfo().TotalAvailableMemoryBytes`. Use the source confirmed in task 1.3 for any missing field. Pass the result through the Gate library's validator, and fail on any missing field
    - _Requirements: 3.1, 3.2, 3.4_

  - [ ] 10.7 Implement the report writer
    - Write example tests first: one `report.json` holds the CPU model, core counts, memory, OS, .NET runtime, and BenchmarkDotNet version (3.1, 3.2), and the results in the same file (3.3). Then build a `BenchmarkReport` from the environment and the results, and write it to one `report.json` under `outputDirectory`
    - _Requirements: 2.3, 3.1, 3.2, 3.3_

  - [ ] 10.8 Write example tests for per-Scale job settings
    - Check the 10M and 100M overrides, such as a single load iteration, and the 1M defaults, against the configuration file
    - _Requirements: 2.6_

  - [ ] 10.9 Checkpoint: the runner writes a report locally
    - Run `run --scale 1M --mode baseline` on a generated 1M dataset. Confirm that `report.json` holds both the environment and the results, and that the Release-only validator is active
    - _Requirements: 3.3, 1.1_

- [ ] 11. Implement the Core Operations, query checks, and the concurrency harness
  - [ ] 11.1 Implement `CoreOperationBenchmarks` for load, point lookup, pattern scan, and join
    - Load the Skewed dataset once per process. Implement load as one full ingest per invocation. Implement point lookup and pattern scan through the Store query API, using the probe file. Implement join through `MinimalSparqlEngine`, using `S1`. This measurement is the only timing of `S1`
    - _Requirements: 2.1, 4.2, 2.6_

  - [ ] 11.2 Add the pre-timing checks to the Core Operations
    - Before timing, check the exact Quad count (2.5), the probe expected row counts, and the catalogue row count of `S1` (6.5). Fail the run if any check fails
    - _Requirements: 2.5, 6.5_

  - [ ] 11.3 Write example tests for the query list and the rewrite path
    - Check that the query list contains only Executed queries, and that no code path rewrites query text
    - _Requirements: 6.4_

  - [ ] 11.4 Implement the query list and the per-Scale filters
    - Implement the list of Executed queries only. Apply the per-Scale filters from configuration. Restrict `QueryAllTriples` to 1M, and `ScalabilityBenchmarks` to 10M
    - Make the tests from 11.3 pass
    - _Requirements: 6.4, 2.6_

  - [ ] 11.5 Write example tests for the concurrency harness
    - Check that a thread that throws makes the run fail, that no exception is swallowed, and that a concurrent value outside its budget fails the run (4.4, 4.5)
    - _Requirements: 4.4_

  - [ ] 11.6 Implement the concurrency budget harness
    - Implement one writer and the configured number of readers, with preallocated sample arrays and `Stopwatch.GetTimestamp()`. Use the Store's own append path. Capture every thread's exception. Compute the reported Medians with `Median`, check the Median point-lookup latency and the sustained append throughput against their budgets with `CheckBudget`, and fail the run on violation
    - Make the tests from 11.5 pass
    - _Requirements: 4.4, 4.5_

  - [ ] 11.7 Checkpoint: Core Operations and concurrency run at 1M
    - Run the 1M Core Operations and the concurrency harness locally with a short duration. Confirm that the pre-timing checks pass and that the concurrent Medians appear in the report
    - _Requirements: 4.4, 4.5, 6.5_

  - [ ] 11.8 Write example tests for query-set eligibility
    - Check that only Executed Queries enter the list, that each query resolves to its family's dataset, and that a row-count mismatch stops the run before timing, and that a Store whose Quad count differs from its Scale fails before timing (2.5) (test first)
    - _Requirements: 2.5, 6.4, 6.5, 6.7_

  - [ ] 11.9 Implement `QuerySetBenchmarks` for LUBM, BSBM, and Skewed queries
    - Load one family's 1M or 10M dataset at a time, once per process, outside the timed region, and release it before loading the next family. Skip `S1`, which is timed once as the join Core Operation (11.1). Run the 6.5 check for each Executed Query, then time it on `MinimalSparqlEngine`
    - Make the tests from 11.8 pass
    - _Requirements: 6.5, 6.7_

  - [ ] 11.10 Checkpoint: query set runs at 1M
    - Run `QuerySetBenchmarks` at 1M locally. Confirm that every Executed Query passes its row-count check and that each Median appears in the report
    - _Requirements: 6.5, 6.7_

  - [ ]* 11.11 Optional: smoke-test the concurrency harness at 10M
    - On the dedicated machine, run the concurrency harness at 10M without a budget, to confirm that the harness works at that size. This adds no budget, so the 10M and 100M concurrency deferrals in requirement 4.6 stay in place
    - _Requirements: 4.6_

- [ ] 12. Implement gate mode and the CI workflow
  - [ ] 12.1 Implement gate-mode orchestration
    - In `gate` mode, check the host's Hardware Fingerprint with `CheckFingerprint`, and fail on a mismatch that names both fingerprints (1.5). Fail any operation that is missing from the baseline or the report, and name it (1.8, 1.9). Then re-measure only the flagged operations once, merge the results, decide with the policy library, and write the summary to standard output and to `$GITHUB_STEP_SUMMARY` when it is set
    - _Requirements: 1.2, 1.3, 1.5, 1.6, 1.8, 1.9, 4.3_

  - [ ] 12.2 Write example tests for gate orchestration
    - Using fake results, check that a 15% slowdown fails the gate, that a noisy first measurement that recovers passes, that a missing baseline fails with a clear message, that a fingerprint mismatch fails and names both fingerprints (1.5), that an operation with no baseline entry, or missing from the report, fails and is named (1.8, 1.9), that the report lists the baseline Median, measured Median, and percentage change for each operation (1.6), and that a Pending Budget fails a gate-mode run but not a baseline-mode run (4.7, 4.8)
    - _Requirements: 1.3, 1.4, 1.5, 1.6, 1.8, 1.9, 4.7, 4.8_

  - [ ] 12.3 Create `.github/workflows/benchmark.yml`
    - Add `gate-1m` for pull requests and pushes to `main`. It checks out the base branch to read the configuration, budget register, and baselines, and it runs the pull request's benchmark code
    - Add `baseline-1m` for manual dispatch, and `scale-dedicated` for manual dispatch with a `mode` input (`baseline` or `gate`) and a condition that excludes pull requests. Task 14.7 adds the weekly schedule
    - `publish.yml` changes only in task 15.5
    - Add a `format-check` job with the same triggers as `gate-1m`. It runs `dotnet format QuadStore.sln --verify-no-changes` on the whole solution. The job runs only after task 15.4 makes the solution format-clean
    - Until task 14.4, mark `gate-1m` informational, not a required check. The missing 1M baseline and the Pending Budgets would otherwise block every pull request
    - _Requirements: 1.1, 1.7, 2.4, 7.4_

  - [ ] 12.4 Write example tests for the workflow definition
    - Check that `gate-1m` runs only the 1M Scale, that `scale-dedicated` cannot run for pull requests, and that the gate reads its configuration from the base branch, and that the workflow has a `format-check` job that runs `dotnet format QuadStore.sln --verify-no-changes` on the whole solution
    - _Requirements: 1.7, 2.4, 1.1, 7.4_

  - [ ] 12.5 Checkpoint: the gate runs end to end at 1M in a pull request
    - Open a draft pull request, confirm that `gate-1m` runs and uploads the report, and confirm that the summary appears in the job
    - _Requirements: 1.2, 1.6, 1.7_

- [ ] 13. Relocate and write the performance documentation
  - [ ] 13.1 Move the existing Performance Documentation
    - Move the files in `benchmark/` and `benchmark/TripleStore.Benchmarks/README.md` into `docs/performance/`, using the mapping in C10 and snake_case names. Use `git mv` to keep history
    - Add the one-line status note to each history file, and leave the rest of each file unchanged
    - _Requirements: 8.1, 8.3, 8.4_

  - [ ] 13.2 Write the file-naming and location checks
    - Example tests: every file under `docs/performance/` has a lowercase snake_case name, including files in subfolders, and no Markdown file remains under `benchmark/`, and no file under `.benchmark-data/` is tracked by Git
    - _Requirements: 5.7, 8.3, 8.4_

  - [ ] 13.3 Write the Constitution reference check
    - Example test: the Introductions of this spec's `requirements.md`, `design.md`, and `tasks.md` contain `.specify/memory/constitution.md`
    - _Requirements: 7.1_

  - [ ] 13.4 Write the new performance documents
    - Write `index.md`, `datasets.md`, `dedicated_machine.md`, `budgets.md`, and `trade_off_log.md` under `docs/performance/`. The `dedicated_machine.md` runbook records the machine's owner, CPU, memory, and disk, and whether it is registered as the `benchmark-dedicated` runner
    - _Requirements: 8.1, 8.5, 7.2_

  - [ ] 13.5 Write the budget register scaffold and its tests
    - Create `budget_register.json` with twelve Core Operation budgets (one per Core Operation per Scale), the two concurrency budgets at 1M (`concurrent_read` and `concurrent_write`) as Pending Budgets, and the two concurrency deferrals at 10M and 100M with their reasons
    - Mark budgets that have no measured baseline yet with `source` set to `pending_baseline` and no threshold. Tasks 14.3 and 14.7 replace these. Their gate behaviour follows requirements 4.7 and 4.8
    - Write the mapping test from each budget to a benchmark method first, and observe it fail
    - _Requirements: 4.1, 4.2, 4.4, 4.6, 4.7, 4.8_

  - [ ] 13.6 Write the parse checks for the register and manifest
    - Example tests: `budget_register.json` and `dataset_checksums.json` parse, and every budget names a benchmark method
    - _Requirements: 8.2, 4.2_

- [ ] 14. Measure baselines and set budgets
  - [ ] 14.1 Run the pilot stability study
    - Run `baseline-1m` on a hosted runner several times. Record the run-to-run spread of each Gated Operation, and choose the numeric values for `benchmark-config.json`
    - _Requirements: 1.2, 1.3_

  - [ ] 14.2 Checkpoint: pilot stability decision
    - If any Gated Operation's spread is above 10%, stop and bring the result back for a decision. Do not change the threshold silently
    - If every spread is within 10%, continue
    - _Requirements: 1.3, 1.4_

  - [ ] 14.3 Promote the 1M baseline and set the 1M budgets
    - Copy the accepted 1M report into `docs/performance/baselines/baseline_1m.json` in a reviewed commit
    - Set the 1M point lookup ceiling and the 1M load floor by the D18 rule, the stricter of the CONST-005 target and the derived limit. Derive the other 1M ceilings as the baseline Median times 1.25, recording each derivation
    - _Requirements: 2.1, 2.2, 4.1, 1.5_

  - [ ] 14.4 Measure the 1M concurrency budgets
    - Run the concurrency harness on the hosted runner. Derive the `concurrent_read` and `concurrent_write` budgets at 1M with the same method, and record them in the register, replacing their Pending Budget entries. After this commit, make the gate a required status check
    - _Requirements: 4.4, 4.5_

  - [ ] 14.5 Measure peak working set at 1M
    - On the hosted runner, record the peak working set at 1M. Take the 10M measurement on the dedicated machine, and only after the dedicated runner is registered (14.6). Use both results to size the dedicated machine, and record them in the 100M memory risk in the design's Open Items
    - _Requirements: 2.4, 2.2_

  - [ ] 14.6 Run the 10M and 100M baselines on the dedicated machine
    - Start only after the dedicated runner is registered and recorded in `dedicated_machine.md`. Run `scale-dedicated` with `--mode baseline`, so Pending Budgets are recorded but not evaluated (4.8). Run the 10M query set and the 10M Core Operations, and record the 100M manifest entry. Repeat each 10M and 100M load three times in separate processes, and record the spread with each derived budget. Review the reports, and commit `baseline_10m.json` and `baseline_100m.json` with their metadata
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.6, 4.8, 5.6, 6.7_

  - [ ] 14.7 Set the 10M and 100M budgets
    - Derive the Core Operation budgets for 10M and 100M with the D18 rule, using the CONST-005 targets where they apply, and record each derivation. Add the 10M and 100M concurrency deferrals with their reasons. Set these budgets before any gate-mode run of those Scales. The baseline-mode runs in 14.6 do not evaluate Pending Budgets (4.8). Add the weekly `schedule` trigger to `scale-dedicated`, in `gate` mode at 03:00 UTC on Mondays, and record it in `dedicated_machine.md`
    - _Requirements: 2.4, 4.1, 4.6, 2.3, 4.7_

  - [ ] 14.8 Write the budget result check
    - Example test: every budget in the register has a baseline value to check against, and the baseline files contain the metadata block. No budget whose Scale is run in gate mode is still `pending_baseline`. Every Core Operation has a Median in each Baseline Artifact (2.1)
    - _Requirements: 2.1, 4.2, 4.7_

  - [ ] 14.9 Write the measured values into the configuration
    - Replace the starting values for `maxRunMinutes` and the concurrency duration in `benchmark-config.json` with the values measured in 14.1. Record the derivation in `budgets.md`
    - _Requirements: 1.1, 2.6_

  - [ ]* 14.10 Optional: check for fleet drift on a second hosted runner type
    - Run `baseline-1m` on a second hosted runner type and record whether its fingerprint differs from the baseline. Record the result in the trade-off log
    - _Requirements: 1.5_

- [ ] 15. Repository-wide constitution compliance

  - [ ] 15.1 Write the inventory test (test first)
    - In `TripleStore.Benchmarks.Tests`, write a test that lists every `*.csproj` under the Repository and every project in `QuadStore.sln`. It fails when a project is missing from the solution, or lacks `Nullable`, `TreatWarningsAsErrors`, or `EnableNETAnalyzers`
    - _Requirements: 7.3_

  - [ ] 15.2 Measure the current warnings and format state (manual)
    - Build every project with `TreatWarningsAsErrors` off, and count the warnings per project. Run `dotnet format QuadStore.sln --verify-no-changes`, and record each file it reports. Record the counts in this file. This measurement sizes 15.3 and 15.4
    - _Requirements: 7.3, 7.4_

  - [ ] 15.3 Enable the settings in every existing project
    - Set `TreatWarningsAsErrors` and `EnableNETAnalyzers` in `src/QuadStore.Core`, `src/QuadStore.SparqlServer`, `test/QuadStore.Tests`, `samples/PersistingToDisk`, `samples/LoadTrigFileIntoStore`, and `samples/SparqlServerOverMinimalApi`. Define analyzer severities once, in the root `.editorconfig`. Fix each warning in code, or suppress it by documented warning ID in the project file with a reason. Generated ANTLR sources (CEL-08) use documented IDs only
    - Make the inventory test from 15.1 pass
    - _Requirements: 7.3_

  - [ ] 15.4 Make the solution format-clean
    - Apply formatting-only changes to every file that 15.2 reports, then confirm that `dotnet format QuadStore.sln --verify-no-changes` passes
    - _Requirements: 7.4_

  - [ ] 15.5 Add the format check to the publish workflow
    - In `.github/workflows/publish.yml`, add `dotnet format QuadStore.sln --verify-no-changes` before the build step, so that a version tag cannot publish unformatted code
    - _Requirements: 7.5_

  - [ ] 15.6 Checkpoint: repository-wide compliance passes
    - Run the inventory test, a Release build with warnings as errors, and the whole-solution format check. All three must pass
    - _Requirements: 7.3, 7.4, 7.5_

- [ ] 16. Acceptance and final verification
  - [ ] 16.1 Run the deliberate 15% slowdown acceptance check (manual)
    - In a fork of the repository, or a scratch clone that the source repository does not track, apply an injected delay that slows one Gated Operation by 15%. Keep the patch in a directory outside the source tree (AI-002). Open a pull request from the fork into the source repository, confirm that `gate-1m` fails, then close the pull request without merging. A repository setting may require approval before fork workflows run. Approve them for this check only
    - _Requirements: 1.4_

  - [ ] 16.2 Confirm that the dataset command works from a clean checkout (manual)
    - At 1M and 10M, from a clean checkout, run each family's Dataset Command. Confirm that each produces the manifest digest with one command. Confirm that the 100M manifest entry from task 14.6 regenerates on the dedicated machine
    - _Requirements: 5.4_

  - [ ] 16.3 Confirm the solution builds and its existing tests pass
    - Run `dotnet build QuadStore.sln -c Release` and `dotnet test QuadStore.sln -c Release --nologo`. Confirm they pass, including the W3C compliance tests (CONST-004). Confirm that the change adds no SPARQL feature to `QuadStore.Core` (6.6)
    - _Requirements: 6.6_

  - [ ] 16.4 Confirm that each budget and baseline is current
    - Check that every budget has a baseline value, that every baseline file has its metadata block, and that `docs/performance/index.md` links every performance file
    - _Requirements: 8.5, 2.3, 4.1_

  - [ ] 16.5 Checkpoint: M0 complete (manual)
    - Confirm that each acceptance criterion in `requirements.md` has evidence: the 15% check (1.4), the three baselines with metadata (2.1, 2.3), the dataset commands (5.4), the budget checks (4.2), the query-set Medians (6.7), the warnings-as-errors and analyzer settings in every project (7.3), the whole-solution format check (7.4), the publish format step (7.5), and the trade-off log entries (7.2)
    - _Requirements: 1.4, 2.3, 4.2, 5.4, 6.7, 7.2, 7.3, 7.4, 7.5_

## Notes

- Tasks marked with `*` are optional and can be skipped.
- Each task references specific requirements for traceability.
- Property tests use FsCheck.Xunit 3.3.2, with at least 100 iterations each. Each design property has exactly one property test task.
- Spike and reference-count work runs outside the repository (AI-002). Files that stay in the repository are production code, tests, configuration, or documentation.
- Run `dotnet format QuadStore.sln --verify-no-changes` before each checkpoint.
- Tasks that change a configuration, dataset command, budget, baseline, or catalogue entry update the affected Performance Documentation in the same change (8.5).
- Manual steps are operations, not coding tasks. A maintainer performs them and records the result in this file: 1.1 to 1.4, 7.5, 9.8, 9.10, 12.5, 14.1 to 14.6, 14.10, 15.2, 16.1, 16.2, and 16.5.
- Group 15 is independent of the benchmark work after task 10.3. Task 12.3 runs the whole-solution format check, so it depends on task 15.4.
- Keep this file current as work progresses (CONST-007). Mark each task done when its checks pass, not at the end.

## Task Dependency Graph

```json
{
"waves": [
  { "id": 0, "tasks": ["1.1", "1.2", "1.3", "2.1", "2.2", "2.3", "2.4"] },
  { "id": 1, "tasks": ["1.4", "3.1", "3.5", "4.1", "4.3", "4.5", "5.1", "6.1", "6.3", "7.1", "7.2", "7.3", "8.1", "8.5", "8.7", "9.1", "10.1", "11.3", "11.5", "13.1", "15.1", "15.2"] },
  { "id": 2, "tasks": ["3.2", "3.6", "4.2", "4.4", "4.6", "5.2", "6.2", "6.4", "8.2", "8.6", "8.8", "10.2", "13.2", "13.3", "13.4"] },
  { "id": 3, "tasks": ["3.3", "5.3", "6.5", "8.3", "10.3", "13.5"] },
  { "id": 4, "tasks": ["3.4", "6.6", "8.4", "9.2", "10.4", "10.6", "10.8", "11.6", "15.3"] },
  { "id": 5, "tasks": ["5.4", "7.4", "9.3", "10.5", "11.11", "15.4"] },
  { "id": 6, "tasks": ["5.5", "7.6", "9.4", "10.7", "15.5"] },
  { "id": 7, "tasks": ["9.5", "15.6"] },
  { "id": 8, "tasks": ["9.6"] },
  { "id": 9, "tasks": ["9.7"] },
  { "id": 10, "tasks": ["9.8"] },
  { "id": 11, "tasks": ["9.9", "13.6"] },
  { "id": 12, "tasks": ["9.10", "10.9", "11.1"] },
  { "id": 13, "tasks": ["7.5", "16.2"] },
  { "id": 14, "tasks": ["7.7"] },
  { "id": 15, "tasks": ["11.2", "11.4", "11.8"] },
  { "id": 16, "tasks": ["11.7", "11.9"] },
  { "id": 17, "tasks": ["11.10"] },
  { "id": 18, "tasks": ["12.1"] },
  { "id": 19, "tasks": ["12.2", "12.3"] },
  { "id": 20, "tasks": ["12.4"] },
  { "id": 21, "tasks": ["12.5"] },
  { "id": 22, "tasks": ["14.1"] },
  { "id": 23, "tasks": ["14.2"] },
  { "id": 24, "tasks": ["14.9"] },
  { "id": 25, "tasks": ["14.3"] },
  { "id": 26, "tasks": ["14.4", "14.5", "14.10", "16.1"] },
  { "id": 27, "tasks": ["14.6"] },
  { "id": 28, "tasks": ["14.7"] },
  { "id": 29, "tasks": ["14.8"] },
  { "id": 30, "tasks": ["16.3"] },
  { "id": 31, "tasks": ["16.4"] },
  { "id": 32, "tasks": ["16.5"] }
]
}
```
