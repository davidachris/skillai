# Boundaries and contracts

Contents: [What may cross a boundary](#what-may-cross-a-boundary) | [Designing a contract](#designing-a-contract) | [Strictness by typing discipline](#strictness-by-typing-discipline) | [Evolving contracts](#evolving-contracts) | [The enforcement ladder](#the-enforcement-ladder) | [Testing a boundary](#testing-a-boundary)

## What may cross a boundary

Allowed:
- **Identifiers** of the other module's things, as opaque typed values (an `OrderId`, not a bare string or a raw integer when the language lets you make the type distinct).
- **Immutable data transfer types** defined in the public surface: plain fields, no behaviour that depends on internals.
- **Events**: named, past tense, versioned, immutable.
- **Result and error types** that describe expected outcomes (not found, rejected, conflict) as values.
- **Small value types** from the shared kernel (money, time, id wrappers).

Not allowed:
- Entities, ORM or persistence models, database rows, query builders, cursors or sessions.
- Internal classes, internal enums, framework request or response objects, exceptions specific to internals.
- Mutable shared objects, or references that let a caller change the owner's state.
- Callbacks into internals, or "any" or untyped maps and dictionaries used as ad hoc messages.
- Anything whose meaning is only defined by reading the other module's source.

Test: could the public surface be implemented by a remote service without changing a single caller? If not, something internal is leaking.

## Designing a contract

A contract is complete when it states:
1. **Inputs**: names, types, which are required, valid ranges.
2. **Outputs**: success shape, and every expected failure as a value or a documented error type.
3. **Guarantees**: idempotency, ordering, consistency (immediate or eventual), and who may call it.
4. **Ownership**: which module defines it and which may change it.

Guidelines:
- **The consumer's need shapes the contract.** Expose what callers use. A narrow, role-based surface (several small contracts) beats one wide interface that exposes everything.
- **Keep it small.** Each extra member is a promise. Add on demand, not in advance.
- **Prefer commands and queries with explicit names** over generic "get/save" CRUD that mirrors the tables. A boundary expresses capability ("reserve stock") not storage.
- **Make illegal states unrepresentable** where the type system allows: enums or tagged unions instead of strings and flags, non-empty types, validated value types.
- **Validate at the edge.** The public surface checks and normalizes input once. Internals then trust their types.
- **Return what was asked.** Do not return a whole aggregate when the caller needs a status.
- **Errors are part of the contract.** List them. Do not leak exceptions or error codes defined inside the module.
- **Never share a type to share code.** If two modules only need to agree on a shape, each declares its own and a mapping at the boundary makes the dependency explicit.

## Strictness by typing discipline

Aim for the strongest checking the language offers, and add runtime checks where the compiler cannot help.

| Discipline | What to do |
|---|---|
| **Statically typed with visibility control** (Java, Kotlin, C#, Rust, Swift, Go, Scala, and similar) | Make internals non-visible outside the module. Put contracts in the public surface types. Let the compiler reject cross-module references to internals |
| **Gradually typed** (TypeScript, Python with annotations, PHP, and similar) | Turn on strict type checking for the whole project. Forbid untyped escape hatches in public surfaces. Treat annotations on public functions as mandatory |
| **Dynamic or weakly typed** (plain JavaScript, Ruby, Lua, Elixir, Clojure, and similar) | Declare contracts as schemas, specs, typespecs or documented shapes. Validate input and output at the public surface at runtime. Add contract tests |
| **Serialized boundaries** (events, queues, HTTP between processes) | Define a schema in a neutral format with a version, validate on both sides, and generate or share types from the single schema |

Cross-cutting rules:
- Public surface types are the only types allowed in cross-module signatures. A linter or compiler rule that rejects other types in those positions is worth adding.
- Avoid inheritance across a boundary. Compose with plain data.
- Time, randomness, identifiers and configuration enter through parameters or the composition root, so the surface stays deterministic and testable.

## Evolving contracts

- **Additive changes** (a new optional field, a new event type, a new operation) are safe. Prefer them.
- **Breaking changes** (removing or renaming a field, tightening validation, changing meaning) need a plan: add the new shape beside the old, migrate callers one at a time, then remove the old. In a monolith the compiler finds callers, so the migration is a short sequence of commits, not a rollout.
- **Events** are harder: consumers may be slow or replay history. Version them, never change meaning in place, and keep old versions until all consumers moved.
- Record deprecations in the contract itself, with a date or a condition for removal.
- Treat a contract change like an API change: it needs the owner's review, not just the author's.

## The enforcement ladder

Use the highest rung available and add lower rungs for the gaps. Rules that nothing enforces will decay.

1. **Language visibility.** Mark internals private to the module with whatever the language offers: non-exported, package-private, internal, crate-private, unexported, underscore-prefixed with a rule. The compiler refuses cross-module use.
2. **Package or module system.** Make each module its own unit with declared dependencies (a package, project, crate, assembly, workspace member, or namespace with explicit exports). Undeclared imports fail to resolve.
3. **Build-graph rules.** Have the build tool check that the dependency graph matches the allowed one and has no cycles.
4. **Import or architecture rules.** Add a check that fails on forbidden imports (for example "nothing outside module X may import X's internal folder", "slices of module X may not import module Y except via Y's public folder", "no cycles", "shared kernel imports nothing"). Many ecosystems have a linter or an architecture-test library for this. If none fits, a short script that scans import statements works.
5. **Continuous integration.** Run the checks on every change and block merging when they fail. The check output should say which rule was broken and how to fix it.
6. **Review checklist.** Last resort for what cannot be automated, such as "is this contract too wide".

Make failures **actionable**: the message should name the offending import, the rule, and the allowed alternative. A person or an automated contributor can then fix it without guessing.

Record the rules in one short document in the repository, next to the check, so the check and the intent stay together.

## Testing a boundary

- **Contract tests** for each public surface: call it as an outside caller would, with valid and invalid input, and assert the documented results and errors. These tests double as the executable documentation of the contract.
- **Slice tests** exercise a slice through its entry point against real or fast fake data access owned by that module.
- **Consumer tests** use a fake of the other module's public surface, never its internals. If building the fake is hard, the surface is too wide.
- **Architecture tests** assert the dependency rules (see rung 4), so a violation fails like any other test.
- Avoid end-to-end tests as the only safety net. They are slow to diagnose and do not tell you which boundary broke.
