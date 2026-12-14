# Language idioms

Read only the section for the language family you are working in. If the project already has its own conventions for modules, follow them first; this file fills the gaps. Tool names are examples of the kind of tool to look for, not requirements. Check what the project already uses before adding anything.

Contents: [JVM](#jvm-java-kotlin-scala) | [.NET](#net-c-f) | [TypeScript and JavaScript](#typescript-and-javascript) | [Python](#python) | [Go](#go) | [Rust](#rust) | [PHP and Ruby](#php-and-ruby) | [Elixir and other functional languages](#elixir-and-other-functional-languages) | [C and C++](#c-and-c) | [Unlisted languages](#unlisted-languages-fallback)

Each section answers the same four questions: how to **express a module**, how to **hide internals**, how to **declare contracts**, how to **enforce** the rules.

## JVM (Java, Kotlin, Scala)

- **Module:** a build module per capability (Gradle or Maven subproject), or one package tree per capability in a single build module. The Java platform module system (`module-info`) can declare exports and requires.
- **Hide internals:** package-private classes by default. Only the facade and contract types are public. In Kotlin, `internal` hides within a build module, so one build module per capability gives real privacy. In Scala, use `private[pkg]` qualifiers.
- **Contracts:** records, data classes, sealed interfaces and enums for results and events. Immutable by default. Typed id wrappers instead of bare strings or numbers.
- **Enforce:** build-module dependencies declared explicitly (the build rejects undeclared ones); an architecture-test library for package rules and cycles; a module framework that verifies structure at test time if the project already uses one.
- **Traps:** public-by-default classes; dependency injection that wires internals across modules, so register only public surfaces; entities with lazy-loading proxies crossing a boundary.

## .NET (C#, F#)

- **Module:** one project (assembly) per capability, plus one for the shared kernel and one host project as the composition root.
- **Hide internals:** types are `internal` by default; make only the contract and facade `public`. Do not grant internal visibility to other modules; limit it to the module's own test project.
- **Contracts:** records or immutable classes, discriminated unions in F#, strongly typed ids.
- **Enforce:** project references define allowed dependencies, and circular project references are rejected by the build. Add architecture tests or analyzers for namespace rules inside a project.
- **Traps:** referencing another module's data-access project directly; sharing the ORM context type across modules; a "Common" project that accumulates business code.

## TypeScript and JavaScript

- **Module:** a folder per capability, ideally a workspace package each in a monorepo. The folder's index file or the package's declared exports is the public surface and nothing else.
- **Hide internals:** only the index or exports map exposes anything. Prefer package `exports` so deep imports fail to resolve. Keep a re-export file ("barrel") only for the public surface, never for internals.
- **Contracts:** exported types and interfaces for the shapes, runtime schemas at the boundary for untrusted input and events (types vanish at runtime). Branded types for ids. Discriminated unions for results.
- **Enforce:** strict compiler settings with no implicit `any`; lint rules that restrict imports by path zone or module boundary, or a dependency-graph checker that fails on cycles and forbidden edges; project references or package boundaries to speed and isolate builds.
- **Traps:** deep relative imports like `../../other/internal/x`; path aliases that make everything importable from everywhere; plain JavaScript without a type-checker, where a schema or JSDoc type check at the surface is the minimum.

## Python

- **Module:** a top-level package per capability, with the public surface exported explicitly from the package's `__init__` file (or a `public` submodule).
- **Hide internals:** underscore-prefixed modules and names signal private, but the language does not enforce it, so enforcement must come from a tool.
- **Contracts:** frozen dataclasses, typed dictionaries or validated models for data; protocols (structural interfaces) for behaviour; enums for closed sets; `NewType` or small wrapper classes for ids.
- **Enforce:** a strict static type checker in CI; an import-contracts tool that declares layers, forbidden imports and independence between packages; runtime validation of events and external input.
- **Traps:** relying on convention alone; ORM model classes passed between packages; star-imports; circular imports "fixed" by importing inside functions, which hides the cycle instead of removing it.

## Go

- **Module:** a package per capability (or a nested directory tree per capability). The compiler's special `internal` directory rule makes anything under it importable only from the parent tree, which gives real privacy for module internals.
- **Hide internals:** unexported identifiers (lowercase) and `internal/` directories. Export only the facade and the contract types.
- **Contracts:** small interfaces **defined by the consumer**, plain structs for data, typed ids, explicit error values or sentinel types. Return concrete types from constructors, accept interfaces where the caller varies.
- **Enforce:** the compiler forbids import cycles and `internal` violations; add a lint rule restricting import paths per module, and separate Go modules with a workspace when a hard build boundary is wanted.
- **Traps:** a `common` or `utils` package; exporting types only to share them across modules; giant interfaces defined next to the implementation.

## Rust

- **Module:** a crate per capability in one workspace. The dependency graph is declared in the manifests, and cycles between crates are impossible.
- **Hide internals:** items are private by default. Use crate-level visibility for module internals and `pub` only for the surface. Re-export contracts from the crate root.
- **Contracts:** structs and enums (algebraic data types) for requests, results and events; traits for behaviour; newtype wrappers for ids; `non_exhaustive` on enums and structs that may grow.
- **Enforce:** manifests plus a dependency checker for banned or unwanted crate edges; the type system does the rest.
- **Traps:** exposing a database or framework type in a public signature; a `common` crate with business code; leaking trait objects that pin internal lifetimes or generics.

## PHP and Ruby

- **PHP module:** a namespace per capability, ideally a package each. **Ruby module:** a package folder per capability.
- **Hide internals:** PHP has no module-level visibility, so use `final` and internal-marked classes with a rule, and expose a facade. Ruby uses a public folder convention, private constants and a tool that checks it.
- **Contracts:** immutable value objects or readonly classes, enums, typed ids; in Ruby, value objects with a type-checking layer where available.
- **Enforce:** a static analyzer plus a dependency-rules tool in PHP; a package-boundary checker in Ruby that fails on references to non-public constants and on cycles.
- **Traps:** framework models (active-record style) crossing boundaries; autoloading that makes every class reachable from everywhere; service containers used as a global registry.

## Elixir and other functional languages

- **Module:** Elixir "contexts" (one public module per capability, with private submodules); Haskell and OCaml modules; Clojure namespaces; F# modules.
- **Hide internals:** Elixir marks internal modules with hidden docs and a boundary tool; Haskell uses export lists; OCaml uses interface files; Clojure uses private definitions.
- **Contracts:** algebraic types where available (Haskell, OCaml, F#); in dynamic ones, specs, typespecs or schemas validated at the public function. Plain immutable data, with pure functions at the core and effects at the edge.
- **Enforce:** the language's export mechanism, then a dependency checker for namespaces or contexts (a boundary library in Elixir, namespace-rule checks elsewhere).
- **Traps:** passing raw maps with undocumented keys as messages; database schema structs used as contract types; process names shared as a hidden global interface.

## C and C++

- **Module:** a library target per capability in the build system, with its public headers in a separate folder from private sources and headers.
- **Hide internals:** only the public headers are installed or visible to consumers. Use opaque handles or the pointer-to-implementation idiom so private layout stays out of public headers. In C, `static` for file-private. C++ modules may help where supported.
- **Contracts:** small plain structs and function signatures, enums, explicit error return types, no ownership ambiguity (state who frees what).
- **Enforce:** build targets declare public versus private dependencies, so consumers cannot include private headers; add a check for forbidden includes and for target cycles.
- **Traps:** public headers that include private ones; global state shared between modules; macro-based coupling.

## Unlisted languages (fallback)

Find the language's equivalent for each row. If a row has no native mechanism, put a check in its place.

| Need | Look for | If nothing native |
|---|---|---|
| Module unit | Package, crate, assembly, namespace, library target, workspace member | A top-level folder per capability with a short README stating its purpose |
| Hide internals | Visibility modifiers, export lists, interface files, internal directories | A `public` folder that is the only importable path, enforced by a check |
| Contracts | Records, structs, algebraic types, interfaces, protocols, schemas | Documented, versioned shapes validated at the public surface |
| Forbid cross-module internals | Build-graph dependency declarations, linter rules | A short script scanning import statements, run in CI |
| Forbid cycles | Compiler or build tool cycle detection | Dependency-graph check in the same script |
| Strict typing | Strict compiler or type-checker mode | Runtime validation at every public entry point, plus contract tests |

When the language is unfamiliar, read its module system documentation before creating structure, and prefer the lightest native mechanism over a custom one.
