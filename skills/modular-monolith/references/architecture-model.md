# Architecture model

Contents: [Glossary](#glossary) | [Anatomy of a slice](#anatomy-of-a-slice) | [Finding and sizing modules](#finding-and-sizing-modules) | [Dependency rules](#dependency-rules) | [Data ownership](#data-ownership) | [Communication](#communication) | [Folder layouts](#folder-layouts) | [When to extract a service](#when-to-extract-a-service)

## Glossary

- **Slice** - everything needed for one use case or feature, kept together: entry point, logic, data access, types and tests. Example: "place order", "cancel subscription".
- **Module** - a group of slices that together own one business capability and its data. It has a private inside and a small public surface. Example: billing, catalog, identity.
- **Public surface** - the only part of a module other modules may use: a facade, a set of functions, an interface, or published events, plus the types they exchange.
- **Contract** - the typed description of one crossing of a boundary: inputs, outputs, errors, events. Contracts are data, not behaviour of internals.
- **Shared kernel** - a very small set of types and utilities every module may use (ids, money, time, error base types, logging). No business rules.
- **Composition root** - the one place, near the program entry point, that creates modules and connects them. Modules never locate or construct each other themselves.
- **Monolith** here means one deployable unit and one codebase. It does not mean one tangled body of code.

## Anatomy of a slice

A slice holds, side by side:

```
<slice>/
  entry point      receives the request or message (HTTP handler, command, job, event handler)
  logic            the rules for this use case
  data access      reads and writes needed by this use case, against the module's own data
  types            request, response, and local models for this slice
  tests            for this slice, next to the code
```

Guidance:
- A slice may call other slices **inside the same module** directly. Sharing a small internal helper between two slices of one module is fine.
- A slice never reaches into another module's slices. It uses that module's public surface.
- Keep slices small enough to read in one sitting. If the logic file passes a few hundred lines, split by sub-behaviour, not by technical layer.
- Do not pre-create empty layers. A slice that is a single function and a test is a complete slice.
- Reads and writes may use different models inside a slice. A read-only slice can query directly and return a purpose-built view without going through domain objects.

## Finding and sizing modules

Find boundaries with these signals, strongest first:

1. **Data ownership.** Facts that must be consistent together belong in one module. If two things can be eventually consistent, they may be separate modules.
2. **Change drivers.** Parts requested by different people, on different schedules, for different reasons, are separate.
3. **Domain language.** The same word meaning different things (an "account" in billing and in identity) marks a boundary. Each module keeps its own model of the concept.
4. **Rate and scale of change.** Volatile code and stable code should not share a module when it avoids rebuilding or retesting the stable part.
5. **Team shape.** A module one team can own end to end is a good size.

Sizing checks:
- Too small: modules that always change together, or that need each other's internals to do anything, should merge.
- Too big: a module with unrelated slices, two data models that never meet, or constant merge conflicts between teams should split.
- One module per entity is almost always too small. One module for "the app" is fine until a second capability appears.
- When unsure, keep it as a module-internal folder and promote it to a module later. Splitting a clean folder is cheap; merging tangled modules is not.

## Dependency rules

- The module graph is a directed acyclic graph. A cycle means the boundary is wrong.
- Depend on **public surfaces only**, never internals.
- Prefer dependencies that point toward stable, core capabilities. Supporting modules depend on core modules, not the reverse.
- To break a cycle, choose one:
  - Move the shared concept into the module that truly owns it.
  - Have the lower-level module publish an event the higher-level one subscribes to.
  - Define a small contract in the consuming module that the other module implements (inversion), wired at the composition root.
  - Merge the two modules, if they cannot be separated honestly.
- The shared kernel depends on nothing but the language's standard library. It never imports a module.
- The composition root may depend on everything. Nothing depends on it.

## Data ownership

- Each module is the only reader and writer of its tables, collections, queues, caches and files. Other modules never query them, join across them or write to them.
- A shared physical database is fine. Give each module its own schema, namespace or table prefix so ownership is visible and enforceable.
- No foreign keys across module data. Store the other module's identifier as a plain value and resolve it through that module's public surface.
- If a module needs another module's data often and cheaply, keep a **local read copy** updated from that module's events, rather than reaching into its storage.
- Reports and cross-capability queries go through a dedicated read-side module or view that subscribes to events, not through ad hoc joins.

## Communication

Choose the lightest style that fits:

| Need | Use | Notes |
|---|---|---|
| Caller needs an answer or atomic consistency now | Direct call to the other module's public surface | Typed request and response. Keep it synchronous and in process |
| Tell others something happened; the sender does not care who reacts | Event published on an in-process bus or by the module's own API | Events are past-tense facts with a stable shape. Handlers must be idempotent |
| A workflow spanning several modules | Orchestrate from one module that calls the others, or a saga of events | Avoid long chains of events nobody can follow. Make the flow visible in one place |
| Heavy or slow side effects | Queue or outbox, same process or separate worker | Keeps the module boundary identical if the worker is later split off |

Rules:
- Transactions never span module-owned data. If a use case needs to change two modules, make one primary and notify the other, or use compensation. Say which consistency is expected.
- Do not build an event for every call. A synchronous call with a clear contract is simpler to read, test and debug.
- Hide the transport behind the public surface. Callers should not know if the other module is in the same process, so an extraction later changes only the implementation.

## Folder layouts

Prefer the layout the host framework expects when it already has one. Otherwise:

```
src/
  modules/
    billing/
      public/            contracts, facade, published events (the only importable part)
      features/
        create-invoice/  one slice: entry, logic, data, types, tests
        refund-payment/
      internal/          module-private helpers shared by its own slices
      data/              module-owned persistence definitions
      README             purpose, public surface, owned data (short)
    catalog/
      ...
  shared/                shared kernel only
  app/                   composition root, wiring, configuration, startup
```

Variants:
- **Small app:** one module, `features/` at the top, no `public/` yet. Add it when a second module arrives.
- **Monorepo with build units:** each module is its own build unit or package, which lets the build tool refuse undeclared dependencies. Use this where the language supports it.
- **Flat naming:** where folders cannot hide anything, encode the public surface in naming and rely on the check (for example only files under `public` may be imported from outside).

Keep entry points thin. Put routing and transport details at the edge of a slice and the logic in plain functions or classes that tests can call without a server.

## When to extract a service

Extract a module into a separately deployed service only when a force **inside the system** demands it and the module already has a clean boundary:

- It must scale independently of the rest, for measured load reasons.
- It has a different release cadence, availability target or compliance scope that the rest cannot share.
- A separate team needs full ownership and independent deployment.
- It needs a different runtime or technology for a real reason.

Not reasons: it feels cleaner, other companies do it, the codebase is large.

Preparation that makes extraction cheap, which a good modular monolith already has: the public surface is typed and serializable, no shared tables, no cross-module transactions, no shared mutable state. The extraction then replaces the in-process implementation of the surface with a network client and moves the module's data with it.
