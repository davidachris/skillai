# Refactoring and review

Contents: [Migrating layered code to slices](#migrating-layered-code-to-slices) | [Review checklist](#review-checklist) | [Smell catalogue](#smell-catalogue) | [Quick decision guide](#quick-decision-guide) | [Keeping the structure legible](#keeping-the-structure-legible)

## Migrating layered code to slices

Goal: end with feature-grouped modules and enforced boundaries, with the system working after every step. Never do a big-bang move.

1. **Establish a safety net.** Run the existing tests. Where behaviour is untested, write characterization tests that pin current outputs for the area you will move. Note the single command that runs everything.
2. **Map the capabilities.** List the business capabilities, the data each reads and writes, and who asks for changes to each. Draw the current dependencies between them. Mark the cycles and the shared tables. Propose module boundaries on paper first and share the map if others are affected.
3. **Pick the first module.** Choose one that is well understood, has few inbound dependencies, and is valuable to isolate. Avoid the most tangled core first; avoid something trivial that teaches nothing.
4. **Carve the public surface.** Create the module's `public` surface (facade and contracts) and route every outside caller through it, still leaving the implementation where it is. Callers now depend on a contract, not on internals.
5. **Add the boundary check early.** Add the import rule or architecture test for this module in a mode that records current violations as a known list and fails only on new ones. The list should shrink over time.
6. **Move one slice at a time.** Take one use case: gather its entry point, logic, data access and tests into the module's feature folder. Run tests after each slice. Keep commits small and revertible.
7. **Take ownership of the data.** Identify the tables or collections the module owns. Replace outside direct access with calls to the public surface or with a local read copy fed by events. Remove cross-module joins and foreign keys last, one at a time, with tests.
8. **Break cycles.** Apply the cycle-breaking options in `architecture-model.md` (move the concept to its owner, publish an event, invert with a consumer-owned contract, or merge).
9. **Shrink the old layers.** As slices move out, the old controllers, services and repositories folders empty. Delete them. Do not leave dead shells.
10. **Repeat** for the next module. Tighten the boundary check from "no new violations" to "no violations" as each module completes.

Rules while migrating:
- Behaviour and public contracts of the running system stay the same unless the user asked otherwise. Flag unavoidable changes first.
- Do not rename and restructure in the same commit as a behaviour change.
- Stop at "good enough". A partially migrated codebase with enforced boundaries on the finished modules is a valid, stable state.
- Match the project's naming and style as you move files.

## Review checklist

Check in this order. Report only problems with a real cost behind them.

1. **Boundaries:** does any import reach into another module's internals? Is every cross-module signature made of public contract types only?
2. **Cycles:** any module-level cycle, direct or through the shared kernel?
3. **Data:** does anything outside the owner read or write its tables, collections or files? Are there foreign keys or joins across modules?
4. **Slicing:** does the change touch many technical folders for one feature? Are there new horizontal layers shared by all features?
5. **Surface size:** is the public surface wider than what callers use? Does it mirror storage (CRUD) instead of capability?
6. **Shared kernel:** did it gain business logic, or a dependency on a module?
7. **Contracts:** typed, immutable, validated at the edge, with errors declared? Any untyped maps or "any" in signatures?
8. **Coupling style:** event used where a call is clearer, or hidden coupling through globals?
9. **Enforcement:** will a check fail if this rule is broken? If not, can one be added cheaply?
10. **Restraint:** over-modularization, such as a module per entity, an interface for every class, or splitting a module that always changes together?

For each finding give rule number, concrete pain and the smallest fix. End with "Fine as is".

## Smell catalogue

| Smell | Why it hurts | Typical fix |
|---|---|---|
| Folders named controllers / services / repositories / models spanning all features | One feature edit touches many distant files | Regroup by feature, one folder per slice |
| `utils`, `common`, `helpers` with business code | Everything depends on it, so it cannot change safely | Move code to its owner; keep only primitives |
| A module imported by almost everything | It is a hidden shared kernel or a god module | Split by capability, or narrow its surface |
| Cycles between modules | Cannot build, test or reason about either alone | Move the concept to its owner, publish an event, invert a contract, or merge |
| Entity or ORM model returned across a boundary | Callers now depend on storage shape and lazy loading | Return a purpose-built DTO and map at the edge |
| Cross-module joins or foreign keys | Data ownership is shared, so schema changes ripple | Ask the owner, or keep a read copy fed by events |
| Event spaghetti | Flow hidden across many handlers, hard to debug | Orchestrate in one place, or replace the event with a direct call |
| Anemic facade that forwards everything | Adds a layer without hiding anything | Shrink the surface to capabilities; move logic behind it |
| Giant public surface | Every change is a breaking change | Split by role into small contracts |
| Module per table | Chatty calls, no real boundary | Merge into capability-level modules |
| Premature service split | Network and deployment cost with no isolation benefit | Fold back into the monolith until a real force appears |
| Rules only in documentation | They decay silently | Add a failing check |

## Quick decision guide

| Situation | Action |
|---|---|
| Brand new project, one capability | One module, `features/` folders, no `public` folder yet |
| A second capability appears | Introduce the module boundary now; define its public surface; wire at the composition root |
| New feature in an existing module | New slice in that module; reuse internal helpers; no new surface unless outsiders need it |
| New feature needs another module's data | Call its public surface, or subscribe to its events for a read copy; never query its storage |
| Two modules need the same helper | Duplicate if small; otherwise move it to the owning module, or the shared kernel only if it is a primitive |
| Two modules depend on each other | Break the cycle (see `architecture-model.md`); if impossible, merge |
| Caller needs an immediate result | Direct typed call |
| Many parties react to something | Publish an event |
| Need consistency across two modules | Make one authoritative, notify the other, compensate on failure; avoid cross-module transactions |
| Module is slow, different scale, own team | Check that the surface is clean, then consider extraction |
| Existing layered codebase | Migrate incrementally; boundary check in "no new violations" mode first |
| Tempted to add an interface for one class inside a slice | Do not; contracts belong at module boundaries |

## Keeping the structure legible

The structure only pays off if any contributor can understand and keep it intact quickly, whether a person or an automated tool.

- **One short README per module:** purpose, public surface, owned data, allowed dependencies. A few lines, kept current.
- **One short rules document at the repository root** (or in the instruction file the project already uses): the rules from `SKILL.md`, local conventions, and the exact commands to run tests, the type-checker and the boundary check.
- **One command to verify everything,** fast enough to run after every small change.
- **Small files with a single purpose and descriptive names.** Names should say what and where, so search finds things without opening them.
- **Explicit wiring:** the composition root reads top to bottom; avoid reflection or runtime magic that hides who calls whom.
- **Consistent slice shape:** the same file roles in every slice, so one example teaches all.
- **Actionable check failures:** name the rule, the offending import and the allowed alternative.
