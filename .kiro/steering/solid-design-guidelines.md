---
description: solid-design-guidelines
inclusion: always
---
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
