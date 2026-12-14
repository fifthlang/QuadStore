# Requirements Document

## Introduction

This spec changes how QuadStore represents RDF terms. The Loader (`SinglePassTrigLoader`) and the Storage Provider (`QuadStoreStorageProvider`) convert each RDF term to a plain string before the Store (`QuadStore`) receives it. The Store keeps only those strings, so the term kind is lost. Distinct RDF terms can then compare equal inside the Store, and a query can match the wrong terms. Blank node labels are also used as written, so two loads that use the same label share one node.

The spec keeps the term kind with every component, from load through storage, query matching, persistence, and the Storage Provider. It also scopes blank node labels to each load or write, so labels from different sources never alias. The mechanism for blank node scoping is left to the design phase.

This spec follows the Constitution at `.specify/memory/constitution.md`. CONST-001 requires a precise contract for every public API and treats silently incorrect results as bugs. CONST-004 requires end-to-end tests. CONST-005 names triple lookup as a hot path and requires benchmark evidence when a hot path changes.

**Dependency.** The Benchmark Harness Spec depends on this fix. Its task 7.5 records expected row counts from a reference run over the datasets, and those counts are correct only if the Store keeps distinct RDF terms distinct. Its baseline tasks in group 14 (including 14.3 and 14.6) measure the Store, so they should be measured after this change lands. This spec does not change the Benchmark Harness Spec.

**Origin.** Task 1.2 of the Benchmark Harness Spec found the problem. Its observed values are: the IRI `<http://example.org/bob>` is stored as `http://example.org/bob`; the plain literal `"Alice"` is stored as `Alice`, the same string as the IRI `<Alice>`; the language-tagged literal `"Bob"@en` is stored as `Bob@en`, the same string as the plain literal `"Bob@en"`; the typed literal `"42"^^<xsd:integer>` is stored as `42^^<http://www.w3.org/2001/XMLSchema#integer>`; and the blank node `_:b1` is stored as `_:b1`.

**Findings from reading the source.** These came from reading code and have not been run. The design phase should confirm each one with a test.
- The Loader names generated blank nodes `_:b{n}` and `_:list{n}` from a per-load counter, so a generated node can share a name with a user label in the same file.
- The Loader replaces triple terms and reified triples with a fresh blank node and drops their content.
- The Loader's string decoder does not handle the `\b` and `\f` escapes that the TriG grammar defines (`ECHAR`).
- The Query Engine's `Variants` method queries both `v` and `<v>` for each IRI. `ToSPO` turns literal constants into unconstrained positions.
- The Storage Provider writes literals as `"v"@lang` and `"v"^^<dt>`, and the Loader writes them as `v@lang` and `v^^<dt>`. One RDF term therefore has two string forms.
- The Loader's default graph is the IRI `urn:x-default:default-graph`, and the Storage Provider's default graph is the empty string.

## Glossary

- **RDF term**: An IRI, a blank node, or a literal, as RDF 1.2 Concepts defines them. This spec excludes triple terms (Scope Decision 1).
- **IRI**: An absolute IRI. In a Term, the value is the IRI string without angle brackets.
- **Blank node**: An RDF term that denotes an unnamed node. Two blank nodes are the same node only if they have the same blank node identity.
- **Plain literal**: A literal with a lexical form and no language tag. Its datatype is xsd:string, which RDF 1.2 treats as the same term as a plain literal.
- **Language-tagged literal**: A literal with a lexical form and a language tag. The Store keeps the language tag in lower case (Requirement 3).
- **Typed literal**: A literal with a lexical form and a datatype IRI other than xsd:string. It has no language tag. Numeric and boolean literals are typed literals.
- **Lexical form**: The string of a literal after escape sequences are decoded. It is not canonicalized.
- **Term kind**: One of five kinds: IRI, blank node, plain literal, language-tagged literal, or typed literal.
- **Term**: A value that holds one RDF term and its term kind. Its components are: the IRI string, for an IRI; the blank node identity, for a blank node; the lexical form, for a plain literal; the lexical form and lower-case language tag, for a language-tagged literal; and the lexical form and datatype IRI, for a typed literal. The design phase names the type.
- **Term equality**: Two Terms are equal if and only if they have the same term kind and equal components. Strings compare ordinally, with no Unicode normalization.
- **Blank node identity**: The property that decides whether two blank node Terms denote the same node. Two blank node Terms have the same identity only if one load or write scope produced them under the same label, or if they are the same generated node.
- **Load scope**: The labels and generated blank nodes that one call to a Loader load method resolves. The load methods are `LoadFromFile`, `LoadFromStream`, `LoadFromTextReader`, and `LoadFromString`.
- **Write scope**: The blank nodes that one call to a Storage Provider write method resolves. The write methods are `SaveGraph`, `UpdateGraph`, and `Update`.
- **Graph name**: The graph component of a Quad. It is an IRI Term, a blank node Term, or the default graph.
- **Default graph**: The graph that holds quads with no graph name. It is neither an IRI nor a blank node. Requirement 1.7 makes it distinct from every IRI and blank node graph name.
- **Quad**: A tuple of subject, predicate, object, and graph name. The subject is an IRI or blank node Term, the predicate is an IRI Term, the object is any Term, and the graph name is as defined above.
- **Store**: The `QuadStore` class (`TripleStore.Core.QuadStore`) in `src/QuadStore.Core/QuadStore.cs`.
- **Loader**: The `SinglePassTrigLoader` class in `src/QuadStore.Core/SinglePassTrigLoader.cs`.
- **Query Engine**: The `MinimalSparqlEngine` class in `src/QuadStore.Core/MinimalSparqlEngine.cs`.
- **Storage Provider**: The `QuadStoreStorageProvider` class in `src/QuadStore.Core/QuadStoreStorageProvider.cs`, the dotNetRDF adapter.
- **Triple term**: An RDF 1.2 triple in object position, written `<<( s p o )>>` in TriG.
- **Reified triple**: An RDF 1.2 reification, written `<< s p o ~ reifier >>` in TriG.
- **Base direction**: The RDF 1.2 suffix `--ltr` or `--rtl` on a language tag.
- **Benchmark Harness Spec**: The constitution-benchmark-harness spec at `.kiro/specs/constitution-benchmark-harness/`.
- **Constitution**: The engineering constitution at `.specify/memory/constitution.md`.

## Scope Decisions

1. **Triple terms and reified triples are out of scope.** RDF 1.2 treats a triple term as a further kind of RDF term. The requested model has five kinds, so this spec adds no sixth kind. Requirement 10 makes the Loader reject both constructs instead of replacing them with blank nodes.
2. **Base direction is out of scope.** RDF 1.2 adds a base direction to language-tagged strings. The lexer's `LANG_DIR` rule accepts a `--` suffix such as `--ltr` or `--rtl`, and Requirement 10 makes the Loader reject it.
3. **Language tags are normalized to lower case.** The change log of [RDF 1.2 Concepts](https://www.w3.org/TR/rdf12-concepts/) says that language tags differing only in case denote the same literal, and it allows lower-case normalization when applied consistently. Lower case is the simplest consistent form. A tag such as `en-US` reads back as `en-us`. Open Question 4 covers the alternative.
4. **Numeric and boolean literals stay typed literals.** The Loader keeps the datatype IRI and writes the lexical form exactly as it appears in the source (Requirement 2.5).
5. **A typed literal with datatype xsd:string becomes a plain literal.** RDF defines them as one term (Requirement 1.5). The Storage Provider already maps them this way.
6. **The public API changes from strings to Terms.** Requirement 11 names each affected member and consumer. The test project is at `test/QuadStore.Tests/`. The `tests/` folder named in the request does not exist.
7. **The default graph becomes a marker, not an IRI or an empty string.** Requirement 1.7 covers this. Open Question 7 asks for confirmation, because existing tests depend on the current IRI.
8. **Identical quads keep their current behavior.** Requirement 6.2 covers this. Open Question 1 asks whether the behavior should change.
9. **No migration.** Requirement 9.2 makes a store in the previous dictionary format fail to open with a clear error. The spec does not convert existing data.

**Out of scope:**
- Triple terms, reified triples, and base direction as stored values. Requirement 10 rejects them.
- Datatype validation and lexical canonicalization. `01` and `1` remain different terms.
- Migration of existing stored data.
- Changes to how identical quads are counted (Open Question 1).
- Query Engine features beyond term matching, including join semantics and default-graph scoping (Open Question 8).
- Relative IRI resolution. The Loader joins relative IRIs to the base IRI by string concatenation, and this spec does not change that.
- Changes to the dotNetRDF Leviathan engine.
- Performance targets beyond Requirement 12.4.

## Requirements

### Requirement 1: Term Model

**User Story:** As a developer, I want each stored component to carry its RDF term kind, so that distinct RDF terms never compare equal inside the Store.

#### Acceptance Criteria

1.1 THE Store SHALL accept each subject, predicate, object, and graph name as a Term, and each Term SHALL have exactly one term kind: IRI, blank node, plain literal, language-tagged literal, or typed literal.

1.2 THE Store SHALL accept as a graph name an IRI Term, a blank node Term, or the default graph.

1.3 WHEN two Terms have the same term kind and equal components under Term equality, THE Store SHALL treat the two Terms as equal.

1.4 WHEN two Terms differ in term kind or in any component, THE Store SHALL treat the two Terms as distinct.

1.5 WHEN a typed literal has the datatype IRI `http://www.w3.org/2001/XMLSchema#string`, THE Store SHALL treat that literal as the plain literal with the same lexical form.

1.6 THE Store SHALL compare IRIs and lexical forms ordinally, with no Unicode normalization.

1.7 THE Store SHALL represent the default graph by a Term that no IRI graph name and no blank node graph name equals.

### Requirement 2: Loader Term Output

**User Story:** As a data engineer, I want TriG files to load with each term's kind and value intact, so that queries return the data the file contains.

#### Acceptance Criteria

2.1 WHEN the Loader reads an IRI, written in angle brackets or as a prefixed name, THE Loader SHALL store an IRI Term whose value is the absolute IRI without angle brackets.

2.2 WHEN the Loader reads a string literal with no language tag and no datatype, THE Loader SHALL store a plain literal whose lexical form is the decoded string.

2.3 WHEN the Loader reads a language-tagged literal, THE Loader SHALL store a language-tagged literal whose lexical form is the decoded string and whose language tag is in lower case.

2.4 WHEN the Loader reads a string literal with an explicit datatype IRI, THE Loader SHALL store a typed literal whose lexical form is the decoded string and whose datatype IRI is the given IRI.

2.5 WHEN the Loader reads an integer, decimal, double, or boolean literal, THE Loader SHALL store a typed literal whose datatype IRI is `http://www.w3.org/2001/XMLSchema#integer`, `#decimal`, `#double`, or `#boolean` respectively, and whose lexical form is the source text exactly as written.

2.6 WHEN the Loader reads a blank node label, an anonymous blank node, a blank node property list, or a collection, THE Loader SHALL store blank node Terms that satisfy Requirement 4.

2.7 WHEN the Loader decodes a string literal, THE Loader SHALL decode the escape sequences `\t`, `\b`, `\n`, `\r`, `\f`, `\"`, `\'`, and `\\`, and the Unicode escapes `\uXXXX` and `\UXXXXXXXX`, to the characters they denote.

2.8 WHEN a quad loaded from TriG is read back from the Store, THE Store SHALL return each component Term equal under Term equality to the Term the Loader read. For a blank node, equality means equal blank node identity, and the label text is not required to match.

### Requirement 3: Language Tags

**User Story:** As a developer, I want language tags to compare consistently, so that `"x"@EN` and `"x"@en` denote the same literal.

#### Acceptance Criteria

3.1 THE Store SHALL convert the language tag of each language-tagged literal Term to lower case before it compares or stores that Term.

3.2 WHEN two language-tagged literals have equal lexical forms and language tags that differ only in letter case, THE Store SHALL treat the two literals as equal.

3.3 WHEN the Store returns a language-tagged literal, THE Store SHALL return its language tag in lower case.

### Requirement 4: Blank Node Scope

**User Story:** As a data engineer, I want blank node labels from separate files to refer to separate nodes, so that combining files does not join unrelated data.

#### Acceptance Criteria

4.1 WHEN the Loader reads the same blank node label more than once within one load scope, THE Loader SHALL store every occurrence as the same blank node, including a blank node used as the label of a GRAPH block.

4.2 WHEN the Loader reads the same blank node label in two different load scopes, THE Store SHALL store the two occurrences as two distinct blank nodes.

4.3 WHEN the Loader creates a blank node for `[]`, a blank node property list, or a collection, THE Loader SHALL create a blank node that no other blank node in the Store equals, including blank nodes created by user labels in the same load scope and blank nodes from earlier load scopes.

4.4 WHEN the same TriG document is loaded twice into one Store, THE Store SHALL hold two independent sets of blank nodes and SHALL NOT merge them.

4.5 WHEN the Storage Provider writes a dotNetRDF blank node within one write scope, THE Storage Provider SHALL store every occurrence of that node in that write scope as the same blank node.

4.6 WHEN the Storage Provider writes triples in two different write scopes, THE Storage Provider SHALL store blank nodes with equal labels as distinct blank nodes.

4.7 WHEN the Store is saved and then reopened, THE Store SHALL keep the blank node identity of every stored blank node, and SHALL NOT assign a blank node identity that was already assigned before the save.

### Requirement 5: Term Matching in the Store

**User Story:** As a developer, I want Query and Delete to match only the terms I name, so that a query for one RDF term never returns quads for a different term.

#### Acceptance Criteria

5.1 WHEN Query receives a Term for a component, THE Store SHALL return only the quads whose component is equal to that Term under Term equality.

5.2 WHEN Query receives null for a component, THE Store SHALL leave that component unconstrained.

5.3 WHEN Query receives a Term that no stored quad contains, THE Store SHALL return an empty result without error.

5.4 WHEN a stored component is an IRI Term and Query receives a plain literal Term with the same text in that position, or the reverse, THE Store SHALL NOT return that quad.

5.5 WHEN a plain literal and a language-tagged literal have the same text in the same position, for example the plain literal `Bob@en` and the language-tagged literal `"Bob"@en`, THE Store SHALL treat them as distinct and SHALL NOT return a quad for a query bound to the other.

5.6 WHEN a stored component is the typed literal `"42"^^<http://www.w3.org/2001/XMLSchema#integer>` and Query receives the plain literal whose text is `42^^<http://www.w3.org/2001/XMLSchema#integer>`, THE Store SHALL NOT return that quad.

5.7 WHEN Query receives a blank node Term, THE Store SHALL return only quads whose blank node has equal blank node identity, and SHALL NOT match by label text alone.

5.8 WHEN Query or Delete receives the default graph as the graph argument, THE Store SHALL match only quads in the default graph. WHEN Query or Delete receives an IRI graph name, THE Store SHALL NOT match quads in the default graph.

5.9 THE Store SHALL NOT try alternative spellings of a Term value when it matches a Term, including the spelling with angle brackets and the spelling without them.

5.10 WHEN Delete receives Terms for a pattern, THE Store SHALL delete exactly the quads that Query returns for the same pattern.

### Requirement 6: Quad Integrity

**User Story:** As a developer, I want every quad with distinct terms to stay in the Store, so that no data disappears because two terms share the same text.

#### Acceptance Criteria

6.1 WHEN two quads differ in the term kind or value of at least one component, THE Store SHALL store both quads and SHALL NOT replace or merge either one.

6.2 WHEN the same four Terms are appended more than once, THE Store SHALL keep the duplicate-quad behavior that it had before this change, as recorded in Open Question 1.

### Requirement 7: Query Engine Term Matching

**User Story:** As a SPARQL user, I want the Query Engine to match and report terms by kind, so that a value reported as an IRI is an IRI.

#### Acceptance Criteria

7.1 WHEN a triple pattern has an IRI constant in a position, THE Query Engine SHALL match only stored IRI Terms with that value in that position, and SHALL NOT match other term kinds or angle-bracketed spellings.

7.2 WHEN a triple pattern has a plain, language-tagged, or typed literal constant in a position, THE Query Engine SHALL match only stored Terms equal to that literal, and SHALL NOT treat that position as unconstrained.

7.3 WHEN a triple pattern has a blank node label in a position, THE Query Engine SHALL treat that position as a variable that binds any Term, and SHALL NOT match only the stored blank node with that label. This follows section 2.4 of [SPARQL 1.1 Query Language](https://www.w3.org/TR/sparql11-query/), which says that a blank node label in a query does not refer to a particular node in the data.

7.4 WHEN the Query Engine returns a bound value, THE Query Engine SHALL return the value as a Term that carries its term kind.

7.5 THE Query Engine SHALL NOT infer a value's term kind from its text, including by adding angle brackets to any value that begins with `http://` or `https://`.

7.6 WHEN a graph pattern uses a GRAPH clause with an IRI, THE Query Engine SHALL match only quads whose graph name is that IRI Term.

### Requirement 8: Storage Provider Conversion

**User Story:** As a dotNetRDF user, I want the Storage Provider to keep each node's kind, so that Leviathan queries and SPARQL Update see the same terms as the Store.

#### Acceptance Criteria

8.1 WHEN the Storage Provider converts a dotNetRDF URI node, THE Storage Provider SHALL produce an IRI Term whose value is the absolute URI.

8.2 WHEN the Storage Provider converts a dotNetRDF literal node, THE Storage Provider SHALL produce a language-tagged literal Term if the node has a language tag, a plain literal Term if the node has no datatype or has datatype xsd:string, and otherwise a typed literal Term with the node's datatype IRI.

8.3 WHEN the Storage Provider converts a Term to a dotNetRDF node, THE Storage Provider SHALL produce a node with the same term kind and equal components.

8.4 IF the Storage Provider receives a dotNetRDF node that is not a URI node, blank node, or literal node, THEN THE Storage Provider SHALL throw RdfStorageException before it writes any quad from that operation.

8.5 WHEN the Storage Provider writes a triple that has no graph name, THE Storage Provider SHALL store the triple in the default graph.

8.6 WHEN the Storage Provider reads or removes quads in a named graph, THE Storage Provider SHALL match the graph name as an IRI Term only, and SHALL NOT retry the lookup with an angle-bracketed form of that IRI.

8.7 WHEN the Storage Provider runs a SPARQL Update command, THE Storage Provider SHALL convert template terms and bound values by the rules in Requirements 8.1 to 8.3, and SHALL match deleted quads by the rules in Requirement 5.

### Requirement 9: Persistence

**User Story:** As a developer, I want saved stores to reload with the same term kinds, so that a reopened store answers queries as the original did.

#### Acceptance Criteria

9.1 WHEN the Store is saved with SaveAll and then reopened, THE Store SHALL return every stored quad with each component's term kind and components unchanged.

9.2 IF the Store opens a dictionary whose format version differs from the version written by this change, THEN THE Store SHALL throw an exception that names both versions and SHALL NOT read any Term from that dictionary.

### Requirement 10: Rejected RDF 1.2 Constructs

**User Story:** As a data engineer, I want unsupported RDF 1.2 syntax to fail the load, so that the Store never holds a silently altered version of a file.

#### Acceptance Criteria

10.1 IF the Loader reads a triple term or a reified triple, THEN THE Loader SHALL throw a TrigParseException that names the construct and its line number, and SHALL append no quad from that load.

10.2 IF the Loader reads a language tag with a base direction suffix, THEN THE Loader SHALL throw a TrigParseException that names the base direction and its line number, and SHALL append no quad from that load.

### Requirement 11: Store API Contract and Consumers

**User Story:** As a maintainer, I want every public member to have a written contract and every caller to change in the same commit, so that no caller keeps a string-based call.

#### Acceptance Criteria

11.1 THE Store SHALL define Append, Query, and Delete so that each of subject, predicate, object, and graph name is a Term, Query and Delete accept null for any component, and no overload accepts a term as an untyped string.

11.2 IF Append receives a null Term, THEN THE Store SHALL throw ArgumentNullException. IF Append receives a subject that is neither an IRI Term nor a blank node Term, a predicate that is not an IRI Term, or a graph name that is a literal Term, THEN THE Store SHALL throw ArgumentException. In each failure case the Store SHALL store no quad.

11.3 THE Store SHALL document, in the XML comments of Append, Query, and Delete, the term equality rule, the meaning of null, the default graph rule, and each exception.

11.4 WHEN the change is complete, THE repository SHALL build every project in `QuadStore.sln` with no warnings, and SHALL pass every test that passed before the change, after updating the tests that the change requires.

11.5 THE repository SHALL update, in the same change, every consumer of the members listed here and every other caller found by searching for them:
- `Store.Append`, `Store.Query`, and `Store.Delete`: `src/QuadStore.Core`, `test/QuadStore.Tests`, `benchmark/TripleStore.Benchmarks`, and `samples/LoadTrigFileIntoStore`.
- `Query Engine.ExecuteQuery` and `Query Engine.ExecuteBasicGraphPattern`, which return dictionaries of strings: `test/QuadStore.Tests` (including `TriGLoaderTests`) and `benchmark/TripleStore.Benchmarks` (including `SparqlEngineBenchmarks` and `ScalabilityBenchmarks`).
- `QuadStoreStorageProvider.NodeToString` and `QuadStoreStorageProvider.StringToNode`, which are public static string converters. They are removed, and Requirement 8 replaces them. `test/QuadStore.Tests/QuadStoreStorageProviderTests.cs` asserts their string output.
- The default graph IRI `urn:x-default:default-graph`, used in `test/QuadStore.Tests/SinglePassTrigLoaderTests.cs` and `TriGLoaderTests.cs`, including the `GRAPH <urn:x-default:default-graph>` queries in `TriGLoaderTests.cs`.

11.6 THE test suite SHALL NOT delete or weaken an existing assertion about stored data. WHEN an assertion checks a string form that this change removes, THE test suite SHALL check the same fact by term kind and value.

### Requirement 12: Verification and Performance Evidence

**User Story:** As a maintainer, I want tests that exercise the full path from loading to querying and evidence that the Store's hot paths did not regress, so that this change is verified as a whole.

#### Acceptance Criteria

12.1 THE test suite SHALL include FsCheck property tests, using the `FsCheck.Xunit` package that `test/QuadStore.Tests/QuadStore.Tests.csproj` already references, for term round trip (Requirement 2.8), term distinctness across kinds (Requirements 5.4 to 5.6), and blank node scope (Requirements 4.2 and 4.6). Each generator SHALL produce lexical forms that include quotes, backslashes, escape sequences, empty strings, whitespace-only strings, and non-ASCII characters.

12.2 THE test suite SHALL include an end-to-end test that loads one TriG document containing all five term kinds, loads a second document that reuses a blank node label, queries the Store and the Query Engine, and checks the term kind and row count of each result.

12.3 WHEN the W3C TriG compliance tests run after the change, THE test suite SHALL report no test that passed before the change and fails after it.

12.4 WHEN the change is ready to merge, THE repository SHALL record in `docs/performance/` the Median time of Store Append and Store Query at 1,000,000 Quads, measured before the change starts and after it completes, and SHALL record any regression as a trade-off decision in that folder.

## Open Questions

1. **Identical quads.** `Store.Append` adds a new row on every call, and `Query` returns every row. An RDF graph is a set of triples, so one copy might be expected. Should identical quads be stored once? The answer changes the row counts that the Benchmark Harness Spec depends on, including its exact Quad count check (benchmark Requirement 2.5). This spec keeps the current behavior (Requirement 6.2).

2. **Blank node labels across one SPARQL Update request.** Should `_:x` in two commands of one `Update` call refer to the same node? The SPARQL 1.1 Update text decides this. The design phase must check that text before it fixes the write scope.

3. **Removals that name blank nodes.** A removal in `UpdateGraph`, or a `Delete` pattern, that names a blank node can match only a stored node with the same identity (Requirement 5.7). A dotNetRDF graph cannot know that identity. Choose one: (a) such removals match nothing, (b) the Storage Provider returns identities together with the graphs it loads, or (c) such removals throw RdfStorageException.

4. **Language tag case.** Requirement 3 uses lower case. The other option that RDF 1.2 allows is the BCP 47 recommended casing, such as `en-US`. Do you want lower case?

5. **Triple terms and base direction.** This spec rejects both (Requirement 10). Should RDF 1.2 support be a separate spec?

6. **Atomic failed loads.** Requirement 10 prevents partial loads only for the two new rejections. From reading the Loader, an error raised while it visits the parse tree, such as an undeclared prefix, can leave quads from earlier statements in the Store. The Constitution rule CEL-10 prefers commit-or-rollback behavior. Should every failed load leave the Store unchanged? That changes existing behavior outside term kinds.

7. **Default graph marker.** Requirement 1.7 replaces `urn:x-default:default-graph` (Loader) and the empty string (Storage Provider) with a marker that no IRI equals. Existing tests query `GRAPH <urn:x-default:default-graph>` and expect the default-graph triples. Do you approve this change?

8. **Query Engine behavior outside term matching.** Reading `MinimalSparqlEngine` suggests two differences from SPARQL, neither run. First, `ExecuteBasicGraphPattern` intersects whole quads across patterns instead of joining on shared variables. Second, patterns outside a GRAPH clause match quads in every graph, not only the default graph. The Benchmark Harness Spec's join operation depends on correct joins. Should a separate spec fix these?

9. **Blank node label text.** Requirement 2.8 keeps blank node identity, not label text. The design may rename labels to keep scopes apart. Do you need a source label such as `_:b1` to read back unchanged within one load?

## Sources

- [RDF 1.2 Concepts](https://www.w3.org/TR/rdf12-concepts/), change log on language tags (Scope Decision 3).
- [SPARQL 1.1 Query Language](https://www.w3.org/TR/sparql11-query/), section 2.4 (Requirement 7.3).

Content was rephrased for compliance with licensing restrictions.
