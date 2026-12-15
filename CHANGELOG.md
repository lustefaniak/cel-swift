# Changelog

All notable changes to this package. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and versions follow [Semantic Versioning](https://semver.org/): before 1.0 a minor release may break the API,
after 1.0 only a major one may. Each release names the cel-go and cel-spec versions it tracks and its
conformance numbers (`python3 tools/dashboard/dashboard.py --run`).

## [Unreleased]

### Changed

- swift-protobuf is required `from: "1.37.0"` instead of `.upToNextMinor(from: "1.37.0")`, so that packages
  that need a later swift-protobuf, such as 1.42, can depend on cel-swift. Swift 6.0 still resolves 1.37.x,
  since later releases need Swift 6.1.

## [0.1.1] - 2026-10-04

Faster in every phase, with the same public API and the same conformance as 0.1.0: cel-go v0.32.0,
cel-spec v0.25.3, 2508 / 2508 tests in checked mode and 2339 / 2339 in parse-only mode. Against cel-go on
`tools/bench` (`docs/performance.md`): parsing 1.1 to 1.3 times as long, checking 0.8 to 1.1, planning 2.6 to
3, evaluation 1.2 to 2.

### Performance

- Parsing takes 0.43 to 0.48 times as long (1.1 to 1.3 times cel-go, from 2.3 to 2.9): parse-tree contexts
  no longer get weak-reference side tables, the parser skips dynamic exclusivity checks, and an input with
  many operators no longer starts a thread when the calling thread has enough stack (Darwin).
- Type checking takes 0.55 to 0.73 times as long (0.8 to 1.1 times cel-go): type substitutions are found
  without formatting types, expression ids are tracked in a bitset, and a failed unification is undone
  instead of copying the type mapping.
- Planning (`Environment.program`) takes 0.90 to 0.97 times as long, and 0.64 to 0.76 times for trivial
  expressions: no parser options or placeholder error are built per call, and expression depth is measured
  by bounded recursion.
- Evaluation takes 0.51 to 0.88 times as long (1.2 to 2 times cel-go, from 1.7 to 3.1): interpreter nodes,
  attributes and qualifiers share a native base class, so calls through them need no runtime type lookup;
  maps and variable bindings with up to 8 entries are searched without hashing; less fixed work per call.

### Fixed

- `CELSwift`: an explanation of a condition or term that starts with a global function call, such as
  `size(pr.labels) > 0`, dropped the function name and pointed at the opening parenthesis.

## [0.1.0] - 2026-10-01

First release, for PRBar. A port of cel-go v0.32.0, tested against cel-spec v0.25.3. The API decisions
behind it are recorded in `docs/decisions.md`.

### Platforms

- Swift 6.0 or newer (language mode 6, strict concurrency). CI builds and tests Swift 6.0, 6.1, 6.2 and
  6.3 on Linux and the latest Xcode on macOS.
- macOS 13+, iOS 16+ (CI builds the libraries for the simulator), Linux with glibc and the static Linux SDK
  (musl). On Linux the IANA time zone names need the system tz database (`tzdata`; `tzdata-legacy` for the
  old `US/...` names).
- `CEL` has no dependencies and uses only what `FoundationEssentials` provides. `CELProtobuf` depends on
  swift-protobuf 1.37 (1.38 needs Swift 6.1), `CELPolicy` on Yams.

### Added

- `CEL`: the language and its runtime.
  - Parser with macros, unparser and debug printer, identical to cel-go's output including the ANTLR syntax
    error messages; parser recursion, error recovery, expression size and node limits.
  - Type checker with cel-go's overload resolution, type unification and error messages; containers,
    abbreviations and aliases; optional types; cross-type numeric comparisons, JSON field names, identifier
    escapes and the other cel-go environment options; strong enums (`Environment.Option.strongEnums`,
    `EnumValue`), which cel-go does not have.
  - Interpreter with cel-go's attribute resolution, error messages and runtime cost; the standard library
    with time zones read from the system tz database; Go-compatible formatting of doubles, durations and
    timestamps.
  - Public API: `Environment` → `compile` (`parse` + `check`) → `Program` → `evaluate`, declarations of
    variables, constants and functions with Swift implementations (`FunctionDecl`, `OverloadDecl`,
    `FunctionBinding`), custom types (`TypeProvider`, `TypeAdapter`, `TypeRegistry`), standard library
    subsets (`Library.standard(subset:)`), expression validators.
  - Static cost estimation (`Environment.estimateCost`) and runtime limits: cost limit, time limit, task
    cancellation, interrupt check frequency.
  - Partial evaluation with unknowns and attribute patterns, residual expressions
    (`Environment.residual(of:state:)`), state tracking and exhaustive evaluation.
  - Constant folding and inlining optimizers (`ExpressionOptimizer`).
  - DocC catalog with a getting-started article whose examples run as tests.
- DocC catalogs for every library product, each with a module page and a task article whose examples
  run as tests: `CELExtensions` (enabling, pinning and bounding libraries), `CELProtobuf` (generating
  and registering message types), `CELPolicy`, `CELTest` (running `tests.yaml` suites).
  `tools/check-docs` fails when a library product has no catalog.
- `CELExtensions`: cel-go's extension libraries with their versions and cost estimators: strings (with
  `format`), lists, math, sets, encoders, network (`ip`, `cidr`), regex, bindings (`cel.bind`, `cel.block`),
  two-variable comprehensions, protos.
- `CELProtobuf` and the `protoc-gen-cel-swift` plugin: protobuf messages, enums, extensions and well-known
  types as CEL values, for types generated by the plugin next to swift-protobuf's.
- `CELPolicy`: cel-go's YAML policy format, environment configs, the policy compiler and composer; YAML read
  through a port of go-yaml's composer, so positions and error messages match.
- `CELTest`: cel-go's `tests.yaml` suites for policies and expressions.
- `CELSwift`: the Swift-idiomatic layer over `CEL` and `CELPolicy` (`docs/ergonomics.md`). `CELEncoder` /
  `CELDecoder` convert `Encodable` values to CEL values and results to `Decodable` types (dates, durations,
  data, optionals, key strategies); `CELSchema` derives CEL types and object types from `Decodable` types, and
  `Environment.Option.variables(from:)` declares a facts struct as variables; typed function overloads
  implemented by Swift closures; `TypedProgram<Facts, Output>` compiles an expression or a policy, checks its
  outputs against `Output` at load, evaluates, evaluates partially with lazily resolved facts, and explains
  results condition by condition; `ValidationError` and `EvaluationError` with source positions. DocC catalog
  with a getting-started article whose examples run as tests.
- `cel-swift` command line tool: `eval`, `check`, `parse`, `repl` and `policy test` (same results as
  cel-go's `celtest`).

### API naming

Swift names spell words out where cel-go abbreviates (`expressionID`, `argumentTypes`, `typeParameters`);
declarations that port a cel-go type name it in their documentation. Renamed before the release, for code
written against `main`: `FieldType` → `StructFieldType` (no clash with SwiftProtobuf's `FieldType`; the
`CELFieldType` alias is gone), `EvalError.exprID` → `expressionID`, `UnknownSet(exprID:)` / `exprIDs` /
`attributeTrails(forExprID:)` → `expressionID`, `OverloadDecl.argTypes` and the `argTypes:` labels of
`.overload` / `.memberOverload` → `argumentTypes`, `OverloadDecl.typeParams` → `typeParameters`,
`Environment.libraries` → `libraryNames`. `CELTimestamp` takes `nanoseconds: Int32` in `0..<1_000_000_000`
(a precondition, matching its storage) and its properties are read-only. `TestResult.Outcome` is a struct
(`.passed`, `.failed(wanted:failure:)`, `isPassed`, `isFailed`) so new outcomes can be added later. The
`enum CEL` namespace was removed.

### API shape

Settled before the release after a design review, for code written against `main`:

- Typed throws on every closed error set: `Container`, `FunctionDecl`, `OverloadDecl` and `TypeRegistry`
  operations throw `DeclarationError`, `ProtobufTypes.message(from:as:)` throws `EvalError`
  (`docs/decisions.md` § 12).
- `OverloadDecl.Option.lateBinding` and `hasLateBinding` are no longer public: nothing could supply the
  implementation at evaluation time (`docs/decisions.md` § 11).
- `MapValue` requires `forEachKey(_:)` instead of `keys: [MapKey]`, so map adapters iterate without
  materializing their keys; `keys` is an extension (`docs/decisions.md` § 13).
- Every `TypeProvider` requirement has a default that reports a miss, so a provider composed under a
  `TypeRegistry` implements only the lookups it answers (`docs/decisions.md` § 14).
- `TypeRegistry.registerEnumValue(_:number:)` takes an `Int32`, the width of protobuf and cel-go enum
  numbers; with strong enums an `Int64` outside that range used to wrap silently.

### Untrusted input

Inputs that crashed or used memory out of proportion to their size are now errors or bounded:

- YAML (policies, environment configs, test suites, `YAMLNode.decodeValue()`): decodes that are mostly alias
  expansion fail with go-yaml's `document contains excessive aliasing`; deep documents no longer overflow the
  stack (the composer is iterative, decoding and the policy parser and compiler run on a large stack when
  needed), and decoding stops at 1000 nested collections; duplicate-key checks are linear, reporting at most
  1000 errors per mapping.
- Environment configs: types nest at most 100 levels; deeper type specifiers, `params` mappings and
  descriptors built in code are errors instead of overflowing the stack (`docs/divergences.md`).
- Lists extension: `flatten` handles host lists nested deeper than the thread's stack.
- `CELRegex`: the NFA allocates capture slots as threads are created, as Go does, instead of for every
  possible thread up front (quadratic in the pattern for capture-heavy patterns).
- `CELProtobuf`: a proto2 enum field decoded with both a declared and an undeclared number reads the
  declared one, as protobuf's closed enums and swift-protobuf's accessors do (`docs/divergences.md`).

### Conformance

cel-spec v0.25.3: all 2508 tests pass in checked mode and all 2339 in parse-only mode, with an empty skip
list. That includes the strong-enum sections (`enums/strong_proto2`, `strong_proto3`) that cel-go and cel-cpp
skip: strong enums are an environment option, `Environment.Option.strongEnums`, off by default. A differential suite compares
values, errors, types and costs with cel-go on generated expressions (`Tests/CELDifferentialTests`).

### Differences from cel-go

Every deliberate difference is listed in `docs/divergences.md`. Where cel-spec and cel-go disagree, this
release follows the spec: `indexOf` / `lastIndexOf` offsets past the end are errors, `ip()` accepts the
hexadecimal IPv4-mapped IPv6 form, duration `getMilliseconds` is the milliseconds portion. Not ported:
dynamic messages from runtime descriptor sets, proto conversion of checked expressions, a public AST (so no
custom macros, optimizers or interpreter decorators yet), textproto test suites.

### Performance

Against cel-go on the benchmark expressions (`docs/performance.md`, `tools/bench/bench.py`): evaluation takes
1.6 to 3.3 times as long, checking 1.3 to 2 times (faster on long expressions), planning about 3 times.
`Value` boxes its list, map, object and error payloads (`indirect` cases), which halved evaluation time
without changing the public cases. Parsing takes 2 to 3 times as long as cel-go with the shared ANTLR prediction
cache (`docs/decisions.md` § 9; about 8 times before it), and concurrent parses on one environment scale.

[Unreleased]: https://github.com/lustefaniak/cel-swift/compare/0.1.1...HEAD
[0.1.1]: https://github.com/lustefaniak/cel-swift/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/lustefaniak/cel-swift/releases/tag/0.1.0
