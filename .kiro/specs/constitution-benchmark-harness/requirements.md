# Requirements Document

## Introduction

This spec covers milestone M0, "Constitution and benchmark harness", for QuadStore, an in-memory RDF quad store for .NET 10. Later milestones need measured performance baselines and an automated regression gate before they start. M0 delivers both: a CI job that runs the benchmark suite and fails on regressions, versioned baselines at 1M, 10M, and 100M quads, performance budgets, reproducible standard and synthetic datasets, and performance documentation in the locations the Constitution requires.

The work follows the QuadStore Constitution (`.specify/memory/constitution.md`, version 1.0.0), mainly CONST-005 (Performance by Design) and CONST-007 (Living Documentation).

The 10M and 100M baselines depend on a Dedicated Benchmark Machine with enough memory for 100M quads. No such machine is registered for this repository today.

Scope: the regression gate, baselines, environment metadata, performance budgets, datasets, query coverage records, and relocation of performance documentation. Out of scope: LUBM inference or reasoning, WatDiv, and SPARQL features added only to make benchmarks run.

## Glossary

- **Benchmark Suite**: The BenchmarkDotNet project at `benchmark/TripleStore.Benchmarks/` with benchmark classes for load, lookup, pattern scan, join, enumeration, and persistence.
- **Benchmark Configuration**: The single versioned definition of the BenchmarkDotNet job, runtime, parameter, and Scale-specific settings that local runs and the CI Benchmark Job both use.
- **Benchmark Run**: One execution of the Benchmark Suite for one or more Scales. A Benchmark Run produces results and Environment Metadata.
- **Core Operation**: One of four measured operations: load (inserting all Quads of a Scale into a Store), point lookup (a query for one subject by equality), pattern scan (a query matching all Quads with one predicate), and join (a basic graph pattern of two triple patterns that share a variable).
- **Scale**: The exact number of Quads in a Store under test. The three Scales are 1,000,000, 10,000,000, and 100,000,000 Quads.
- **Quad**: A triple with a graph name, as stored by QuadStore.
- **Store**: A QuadStore instance under test.
- **Median**: The median of BenchmarkDotNet's measured iteration times for one operation.
- **Baseline Artifact**: A machine-readable file that holds the Median of each Core Operation at one Scale, together with the Environment Metadata of the Benchmark Run that produced it.
- **Environment Metadata**: The CPU model, logical and physical core counts, total memory, operating system name and version, .NET runtime version, BenchmarkDotNet version, and Hardware Fingerprint of a host.
- **Hardware Fingerprint**: A stable identifier derived from the CPU model, logical core count, and total memory of a host. It determines which Baseline Artifact applies to that host. Total memory is rounded down to whole GiB before it is used.
- **Regression Gate**: The CI step that compares Medians with Baseline Artifacts, reports the comparison, and fails the job on a regression or a Performance Budget violation.
- **Gated Operation**: A benchmark method in the Benchmark Suite that runs in the CI Benchmark Job. Each Gated Operation must have a Median in the Baseline Artifact matching the host's Hardware Fingerprint, or the Regression Gate fails.
- **CI Benchmark Job**: The GitHub Actions job that runs the Benchmark Suite on a Hosted Runner at the 1M Scale.
- **Hosted Runner**: A GitHub-hosted `ubuntu-latest` runner.
- **Dedicated Benchmark Machine**: A host outside hosted CI that runs the 10M and 100M Scales on a schedule or on manual request.
- **Performance Budget**: A numeric limit on one Core Operation at one Scale, recorded in the Budget Register and checked by a benchmark.
- **Pending Budget**: A Performance Budget with no threshold yet. Its `source` in the Budget Register is `pending_baseline`.
- **Budget Register**: The versioned, machine-readable file under the Docs Root that lists every Performance Budget and every recorded deferral.
- **Concurrent Read Budget**: A Performance Budget that limits the Median point-lookup latency of readers while one writer appends Quads at the 1M Scale.
- **Concurrent Write Budget**: A Performance Budget that sets a minimum sustained append throughput for one writer while readers run point lookups at the 1M Scale.
- **Dataset**: A file set of Quads at one Scale from one of three families: LUBM, BSBM, or Skewed.
- **LUBM Dataset**: A Dataset produced by the Lehigh University Benchmark data generator.
- **BSBM Dataset**: A Dataset produced by the Berlin SPARQL Benchmark data generator.
- **Skewed Dataset**: A Dataset produced by a seeded synthetic generator in the Repository, with Zipf-distributed subjects and predicates.
- **Dataset Command**: The documented command that produces or fetches one Dataset family at one Scale.
- **Checksum Manifest**: The committed, machine-readable list of the SHA-256 digest of each Dataset at each Scale.
- **Benchmark Query**: A SPARQL query from the LUBM query set, the BSBM query set, or the Skewed Dataset query set.
- **Query Catalogue**: The committed Markdown document that classifies every Benchmark Query as Executed or Unsupported and records the expected row count of each Executed query.
- **Executed Query**: A Benchmark Query that the Query Catalogue classifies as Executed, so the Benchmark Suite runs it against a Dataset.
- **Unsupported Query**: A Benchmark Query that uses at least one SPARQL feature the Query Engine does not implement.
- **Query Engine**: `MinimalSparqlEngine`, the SPARQL engine that runs Benchmark Queries.
- **Constitution**: The engineering constitution at `.specify/memory/constitution.md`, version 1.0.0.
- **Docs Root**: The `docs/performance/` folder at the repository root.
- **Performance Documentation**: Markdown documents that describe benchmark methodology, results, Performance Budgets, Dataset Commands, or the Query Catalogue. The repository-root `README.md` is not Performance Documentation.
- **Specification**: A feature spec folder under `.kiro/specs/`.
- **Repository**: The QuadStore Git repository.

## Requirements

### Requirement 1: Automated Regression Gate

**User Story:** As a maintainer, I want the benchmark suite to run in CI and fail on regressions, so that performance regressions are caught before they merge.

#### Acceptance Criteria

1.1 THE Benchmark Suite SHALL read its job, runtime, parameter, and Scale-specific settings from one Benchmark Configuration file. For pull requests, the CI Benchmark Job SHALL use the Benchmark Configuration from the base branch, so that a change cannot loosen its own gate. Local runs and CI runs on the base branch SHALL use the same file.

1.2 WHEN the CI Benchmark Job runs, THE Regression Gate SHALL compare the Median of each Gated Operation at the 1M Scale with the Median in the matching Baseline Artifact.

1.3 IF the Median of a Gated Operation exceeds its Baseline Artifact Median by more than 10% in two consecutive measurements, where the second measurement re-runs only that operation with the same job settings, THEN THE Regression Gate SHALL fail the CI Benchmark Job.

1.4 WHEN a deliberate change makes a benchmarked operation 15% slower than its Baseline Artifact Median, THE Regression Gate SHALL fail the CI Benchmark Job.

1.5 IF no Baseline Artifact matches the Hardware Fingerprint of the host, THEN THE Regression Gate SHALL fail the CI Benchmark Job and report the unmatched Hardware Fingerprint.

1.6 WHEN the Regression Gate completes its comparison, THE Regression Gate SHALL report, for each Gated Operation, the Baseline Artifact Median, the measured Median, and the percentage change.

1.7 WHILE the CI Benchmark Job runs on a Hosted Runner, THE CI Benchmark Job SHALL execute only the 1M Scale.

1.8 IF a benchmark method that runs in the CI Benchmark Job has no Median in the Baseline Artifact matching the Hardware Fingerprint of the host, THEN THE Regression Gate SHALL fail the CI Benchmark Job and name the operation.

1.9 IF a Baseline Artifact operation has no measurement in the Benchmark Run, THEN THE Regression Gate SHALL fail the CI Benchmark Job and name the operation.

### Requirement 2: Versioned Baselines at Three Scales

**User Story:** As a maintainer, I want measured baselines at 1M, 10M, and 100M quads, so that later milestones compare against recorded performance rather than estimates.

#### Acceptance Criteria

2.1 THE Docs Root SHALL contain one Baseline Artifact for each Scale, and each Baseline Artifact SHALL contain a Median for every Core Operation.

2.2 THE Repository SHALL store each Baseline Artifact under version control in a machine-readable format.

2.3 THE Benchmark Run SHALL include the complete Environment Metadata of the Benchmark Run in every Baseline Artifact it produces.

2.4 WHEN a scheduled or manually requested Benchmark Run executes on the Dedicated Benchmark Machine, THE Benchmark Run SHALL measure the 10M and 100M Scales.

2.5 WHEN a Benchmark Run prepares a Store for a Scale, THE Benchmark Run SHALL verify that the Store holds exactly the Scale's number of Quads before timing any operation, and SHALL fail if the count differs.

2.6 WHILE a Benchmark Run measures the 10M or 100M Scale, THE Benchmark Run SHALL apply the iteration settings and maximum run duration that the Benchmark Configuration records for that Scale.

2.7 IF a Benchmark Run exceeds the maximum run duration for its Scale, THEN THE Benchmark Run SHALL stop measuring and fail.

### Requirement 3: Hardware and Runtime Metadata

**User Story:** As a maintainer, I want every run to record its hardware and runtime, so that I can tell whether two results are comparable.

#### Acceptance Criteria

3.1 WHEN a Benchmark Run completes, THE Benchmark Run SHALL record the CPU model, logical core count, physical core count, and total memory of its host.

3.2 WHEN a Benchmark Run completes, THE Benchmark Run SHALL record the operating system name and version, the .NET runtime version, and the BenchmarkDotNet version.

3.3 WHEN a Benchmark Run completes, THE Benchmark Run SHALL write the Environment Metadata and the results to the same output file.

3.4 IF any Environment Metadata field cannot be read from the host, THEN THE Benchmark Run SHALL fail instead of writing a blank or default value.

### Requirement 4: Performance Budgets and Concurrency Budgets

**User Story:** As a maintainer, I want explicit performance budgets for each operation and scale, so that every later milestone has a checked limit.

#### Acceptance Criteria

4.1 THE Budget Register SHALL define one Performance Budget for each Core Operation at each Scale.

4.2 THE Benchmark Suite SHALL include, for each Performance Budget, a benchmark that measures the constrained operation and verifies the measured value against that budget.

4.3 WHEN a measured value fails to meet its Performance Budget, THE Regression Gate SHALL fail the Benchmark Run that produced the value.

4.4 WHILE one writer appends Quads to a Store at the 1M Scale and the reader thread count recorded in the Benchmark Configuration run point lookups, THE Benchmark Suite SHALL verify that the Median point-lookup latency of those readers meets the Concurrent Read Budget.

4.5 WHILE the reader threads run point lookups against a Store at the 1M Scale, THE Benchmark Suite SHALL verify that the sustained append throughput of the writer meets the Concurrent Write Budget.

4.6 THE Budget Register SHALL record the Concurrent Read Budget and the Concurrent Write Budget at the 10M and 100M Scales as deferred, together with the reason for each deferral.

4.7 WHEN a Benchmark Run in gate mode executes a Scale that has a Pending Budget, THE Regression Gate SHALL fail the Benchmark Run and SHALL name each Pending Budget.

4.8 WHILE a Benchmark Run is in baseline mode, THE Benchmark Run SHALL record the measured value of each Pending Budget without evaluating it.

### Requirement 5: Repeatable Standard and Synthetic Datasets

**User Story:** As a maintainer, I want LUBM, BSBM, and skewed datasets that anyone can regenerate or fetch with one command, so that benchmark results can be reproduced.

#### Acceptance Criteria

5.1 THE Repository SHALL provide a Dataset Command for a LUBM Dataset at each of the 1M, 10M, and 100M Scales.

5.2 THE Repository SHALL provide a Dataset Command for a BSBM Dataset at each of the 1M, 10M, and 100M Scales.

5.3 THE Repository SHALL provide a Dataset Command for a Skewed Dataset at each of the 1M, 10M, and 100M Scales.

5.4 WHEN a developer runs a Dataset Command, THE Dataset Command SHALL produce or fetch its Dataset without further manual steps.

5.5 WHEN the Dataset Command generates a Dataset from the same generator version, seed, and Scale, THE Dataset Command SHALL produce byte-identical output.

5.6 WHEN the Dataset Command produces or fetches a Dataset, THE Dataset Command SHALL compare the SHA-256 digest of that Dataset with the Checksum Manifest and SHALL fail if the digests differ.

5.7 THE Repository SHALL NOT commit generated Dataset files, and SHALL commit only the Dataset Command definitions, the Checksum Manifest, and the source of the Skewed Dataset generator.

### Requirement 6: Benchmark Query Coverage

**User Story:** As a maintainer, I want every standard benchmark query either executed or recorded as unsupported with the missing feature named, so that results never come from a silently altered query.

#### Acceptance Criteria

6.1 THE Query Catalogue SHALL classify every Benchmark Query as either Executed or Unsupported.

6.2 IF a Benchmark Query uses a SPARQL feature that the Query Engine does not implement, THEN THE Query Catalogue SHALL classify that query as an Unsupported Query.

6.3 WHEN the Query Catalogue classifies a query as an Unsupported Query, THE Query Catalogue SHALL name each SPARQL feature the query uses that the Query Engine does not implement.

6.4 THE Benchmark Suite SHALL NOT execute an Unsupported Query in any altered form, including a form with the unsupported clause removed.

6.5 WHEN the Benchmark Suite times an Executed Query, THE Benchmark Suite SHALL first verify the result row count against the expected row count recorded in the Query Catalogue, and SHALL fail if the counts differ.

6.6 THE Repository SHALL NOT add SPARQL features to the Query Engine solely to execute Benchmark Queries.

6.7 WHEN the Benchmark Suite runs at the 1M or 10M Scale, THE Benchmark Suite SHALL time each Executed Query against the Dataset of its family and SHALL record the Median of each query in the Benchmark Run report.

6.8 THE Query Catalogue SHALL record that Executed Queries are not timed at the 100M Scale, together with the reason.

### Requirement 7: Constitution Alignment

**User Story:** As a maintainer, I want every later specification to refer to the constitution, so that performance rules apply consistently across milestones.

#### Acceptance Criteria

7.1 WHEN a Specification is created after M0, THE Specification SHALL reference the Constitution at `.specify/memory/constitution.md` in its Introduction.

7.2 WHEN a Regression Gate failure is accepted as a trade-off, THE Repository SHALL record the trade-off decision under the Docs Root before the change merges.

7.3 THE Repository SHALL set TreatWarningsAsErrors and enable the .NET analyzers in every C# project in the Repository, and SHALL list each suppressed warning ID, with its reason, in that project's file.

7.4 WHEN a change is pushed or a pull request is opened, THE Repository SHALL verify C# formatting with `dotnet format QuadStore.sln --verify-no-changes` for the whole solution.

7.5 WHEN a version tag is pushed, THE Repository SHALL verify C# formatting with `dotnet format QuadStore.sln --verify-no-changes` before any NuGet package is built.

### Requirement 8: Documentation Locations

**User Story:** As a maintainer, I want performance documents stored where the Constitution says they belong, so that they are easy to find and stay current.

#### Acceptance Criteria

8.1 THE Repository SHALL store all Performance Documentation as Markdown files under the Docs Root.

8.2 THE Repository SHALL store the Budget Register and the Checksum Manifest as machine-readable files under the Docs Root. Baseline Artifacts are covered by 2.2.

8.3 THE Repository SHALL NOT keep Performance Documentation under `benchmark/`.

8.4 THE Repository SHALL give every file under the Docs Root a lowercase snake_case file name.

8.5 WHEN a Benchmark Configuration, Dataset Command, Performance Budget, Baseline Artifact, or Query Catalogue entry changes, THE Repository SHALL update the affected Performance Documentation in the same change.
