---
name: modular-monolith
description: Structure a codebase as a modular monolith organized as vertical slices, with strict typed boundaries between modules, when designing, writing, refactoring or reviewing code in any language. Use whenever the task involves project or feature structure, where code should live, layered or horizontal folders (controllers/services/repositories), god modules, circular dependencies, cross-module imports, a shared utils or common folder, database models or entities leaking across modules, monolith versus microservices, splitting or merging services, or adding a feature to a codebase that has several modules, even if "modular monolith" is never named. Skip single-file scripts, trivial utilities, libraries with one cohesive purpose, and pure config or data code.
---

# Modular monolith, vertical slices, strict typed boundaries

One deployable unit, divided into modules that each own a business capability. Inside a module, code is grouped by feature (a vertical slice), not by technical layer. Modules talk to each other only through small, typed, explicit public surfaces, and tooling enforces that. Use it to answer one question: **when a feature changes, how few files and modules must be read and edited, and can a compiler or an automated check prove nothing else broke?** A design that answers "few" and "yes" needs no further structure. Over-modularizing costs as much as tangling, because every extra boundary has to be named, maintained and crossed.

## Workflow

1. **Identify the mode and the host.** Is the task *design*, *add a feature*, *refactor toward slices*, or *review*? Note the language, the framework, the existing folder layout and any boundary rules already present. Follow them; a consistent codebase beats a textbook one.
2. **Name the capabilities and their change drivers.** In one or two lines each: what business capabilities exist, who asks for changes to each, what data does each own, which parts must be able to change or scale independently. Capabilities become modules. If there is only one, there is one module.
3. **Place the work, narrowest scope first.** Inside an existing slice, then a new slice in the owning module, then the module's public surface, then a new module, and only last the shared kernel.
4. **Define or check the typed contract** at every boundary the work touches: what goes in, what comes out, what errors are possible, using immutable data types and identifiers, never internals or persistence models.
5. **Wire at the composition root, and make the rules enforceable.** Modules never build or look up each other; the one composition root (near program start) connects each module's public surface to its consumers, so say where that wiring lives. Prefer language-level privacy, then the package or module system, then an import-rule or architecture test that fails the build. See `references/boundaries-and-contracts.md`.
6. **Work in small steps and verify.** Run tests, the type-checker and the boundary check if you can. If you cannot run anything, say exactly what should be run. Then apply the restraint rules to your own output and remove what fails them.

## The rules at a glance

| Rule | Signal it is broken | Smallest fix |
|---|---|---|
| **1. Slice by feature, not by layer** | A change touches one file in each of several technical folders; a folder named controllers, services or models spans all features | Move the feature's entry point, logic, data access, types and tests into one folder |
| **2. One small public surface per module** | Other modules import internal files; everything in the module is visible | Declare the public surface (a facade, interface or exported contract) and make the rest private |
| **3. Cross-module calls use typed contracts only** | Another module's entity, ORM model or internal type appears in a signature | Pass identifiers and immutable DTOs or events defined at the boundary |
| **4. Acyclic, one-way dependencies** | A imports B and B imports A; low-level modules import high-level ones | Invert one edge with a contract the consumer owns, or move the shared concept to its true owner |
| **5. Each module owns its data** | Queries join or write another module's tables or collections | Ask the owner through its public surface, or keep a local read copy fed by its events |
| **6. Tiny, stable shared kernel** | A utils or common folder grows business logic or is imported by everything | Keep only primitives and cross-cutting plumbing; move the rest to its owner or duplicate it |
| **7. Coupling is explicit messaging** | Hidden coupling through globals, shared mutable state, or reaching into another module's internals | Make it a call or event on the public surface, so the module could be extracted later |
| **8. Tooling enforces the boundaries** | The rules live only in a wiki or in people's heads | Add visibility modifiers, a build-graph or import rule, and a failing check in CI |

For definitions, folder layouts, sizing, communication and when to extract a service open `references/architecture-model.md`. For contracts, versioning and the enforcement ladder open `references/boundaries-and-contracts.md`.

## Restraint rules (these keep the result simple)

- **Start with one module** if there is one capability. Split when a second capability, a different change driver or distinct data ownership appears. Even then keep the cheap defaults: private by default, descriptive file names, and unit tests next to the code they test.
- **A module is a capability, not an entity.** Do not make a module per table or noun.
- **No interface for every internal class.** Interfaces and contracts belong at boundaries, not inside slices.
- **Duplicate before you share.** A little duplication across slices is cheaper than a wrong shared abstraction. Extract after the third real repetition and only into the owner, not a catch-all.
- **A direct call beats an event** when the caller needs the result or consistency. Use events for notification, decoupled reactions and read models.
- **Respect the host.** Framework conventions and the existing structure outrank this layout. Adapt the rules to the local idiom instead of fighting it.
- **Say what you chose not to do.** If you leave a known violation in place, name it with a one-line reason.
- **Preserve behaviour** in a refactor unless the user asked for a change, and flag any unavoidable public-contract change before making it.

## Output contracts

**Designing or writing code.** Open with a short note, then the layout or code:

```
Modules:         <module> - <capability it owns> - <data it owns>
Public surface:  <module> exposes <contracts: calls / events>
Dependencies:    <direction of each allowed edge and why>
Wiring:          <where the composition root connects the modules>
Left alone:      <violations and structure deliberately not added, with reason>
```

Afterwards state how it was verified (what was run, or what should be run).

**Refactoring.** Give the migration as ordered small steps, each leaving the code working, with the boundary check added early. See `references/refactoring-and-review.md`.

**Reviewing code.** Rank findings by impact. Each finding:

```
[severity] <file/module/location> - <rule number and name>
Pain:  <the concrete change, test or incident this makes costly>
Fix:   <the smallest change that removes the pain>
```

End with a short "Fine as is" list of things that look like violations but are not worth changing. If there are no meaningful problems, say so plainly instead of inventing findings.

**Questions about the architecture itself.** Answer directly from the table above and the references; no design note needed.

## Reference files

- `references/architecture-model.md` - glossary, anatomy of a slice and a module, how to find and size modules, dependency and data-ownership rules, communication styles, neutral folder layouts, when to extract a service.
- `references/boundaries-and-contracts.md` - what may cross a boundary, strict contracts per typing discipline, versioning, and the enforcement ladder from language visibility to CI checks.
- `references/language-idioms.md` - for each language family: how to express a module, hide internals, declare contracts and enforce boundaries, plus a fallback for unlisted languages. Read only the section you need.
- `references/refactoring-and-review.md` - migrating layered code to slices step by step, review checklist and smell catalogue, a situation-to-action guide, and keeping the structure legible to any contributor.
