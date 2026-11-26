# Support and analysis limits

Zincite targets MiniZinc 2.10.1 `.mzn` models and assignment-only `.dzn` data.
The [syntax reference](reference.md#syntax-support) lists accepted constructs
and differences between the specification and the compiler. JSON data and
solver solution streams are not supported inputs for the formatter, linter, or
query engine; the candidate checker separately accepts official FlatZinc-JSON.
Code and literals must be UTF-8, while non-UTF-8 bytes inside comments are
preserved.

## Versions and Rust support

Zincite 0.5.0 targets the current stable Rust toolchain, with no separate
minimum Rust version promised. All command-line tools and library crates share
the same release version. Formatting and interfaces may change during the 0.x
series; review the [release notes](../CHANGELOG.md) when upgrading.

## What each command checks

Parsing checks written syntax only. It does not resolve includes, check types,
or require a solve item. That lets the formatter work on a model fragment, but
a formatted fragment can still fail MiniZinc's type checks.

Linting and semantic queries read includes and establish facts such as which
declaration a name refers to or which indices an array accepts. They do not
evaluate arbitrary MiniZinc functions or establish that a model has a solution.
Use MiniZinc for compilation and solving.

Data edits modify the instance. Zincite reparses the candidate and, for
model-backed construction, checks supported types and array shapes. Those
checks do not establish satisfiability.

The candidate checker accepts MiniZinc 2.10.1 text FlatZinc and official
FlatZinc-JSON. It evaluates the mathematical operations emitted by both the
standard decomposition profile and the pinned Gecode library, including exact
aliases and conditional set, float, and MPFR registrations. The
[checker integration guide](checker.md) gives both offline compilation recipes,
and the [coverage audit](checker-coverage.md) maps signatures to execution
tests and include closures. Compiler elimination, domain tightening, and source
abort bodies still limit what a source model exposes to an application.

Supported values are Booleans, checked signed 64-bit integers, compact finite
integer sets, and finite binary64 floats. Integers use exact decimal strings in
prepared artifacts, WebAssembly assignments, and reports, and compiler JSON
integers are parsed directly from raw tokens. Float absolute and relative
tolerances default to `1e-9` each, with zero for both giving exact comparison.
Prepared models save both tolerances, and native, CLI, and WebAssembly callers
can configure them. Arithmetic overflow and undefined or nonfinite results
produce execution errors.

The checker reports every available violation and tracks unresolved values and
blocked checks independently. Supported deterministic definitions derive
auxiliary values from known inputs without searching for missing decisions. A
complete valid report establishes feasibility of the compiled candidate, not
optimality or equivalence to arbitrary MiniZinc source. External executable or
DLL hooks and restart-history hooks produce located exclusion diagnostics.
Search and propagation annotations supply metadata only, never candidate
values. Some global relations wait for all required operands even when a
partial conflict could be inferred mathematically, so an incomplete report with
no violations is not evidence that a satisfying completion exists.

Checking starts no compiler, solver, or network request. Both `zincite check`
and `zincite-check` can export prepared models as versioned JSON and load them
without parsing FlatZinc. The parser-free Rust API and
[WebAssembly bindings](../examples/checker-wasm/README.md) use the same loader
and runtime, and the [graphical example](../examples/checker-browser/README.md)
demonstrates interactive edits. The
[2026-10-28 performance report](../scripts/checker-performance.md) records
measurements for its named build and workload.

## Unknown facts and incomplete analysis

An unknown fact is sometimes the expected outcome. For example, a parameter
`int: divisor;` may get its value from a data file, so a source-only check
cannot assume it is nonzero. Zincite does not use an unknown fact to justify an
automatic fix, and negating a query filter does not turn an unknown fact into a
known one.

A limitation means required information was unavailable or an operation lies
outside the supported analysis—a missing standard library is a common example.
Zincite reports a location and reason so you can distinguish an incomplete
check from one that completed cleanly.

| Result | How to read it |
| --- | --- |
| Lint warning | A selected rule found a likely mistake to review. The rule ID and message explain the concern. |
| Lint info | A selected rule proposes an alternative formulation. It does not change the exit status. |
| Lint limitation | Part of the analysis could not be completed. Use `--show-limitations` for details. |
| Query with `complete: false` | Available results are included, and the `limitations` list explains what is missing. |
| Checker invalid/incomplete | A known violation and unresolved work can coexist; read the completeness fields independently of `status`. |
| Input or query error | Fix the reported syntax, configuration, dependency, or query problem before using the result. |

Lint exits 1 for warnings and 2 for errors; informational findings alone exit 0.
Limitations do not change that status, so exit 0 does not guarantee that every
semantic check completed. Semantic queries exit 1 for incomplete results and 2
for errors. Keep the completeness fields alongside a query result when another
program consumes it. See the [exit-code table](cli.md#exit-codes) for all
commands.

A missing row in a semantic query is not necessarily a negative answer. Filters
keep only proven matches: if a declaration's type is unknown, its absence from
a query for integer declarations does not establish that it has some other type.

## Performance

Format on save starts a fresh formatter process. The project targets under
100 ms at the 95th percentile for ordinary editing cases; large generated
inputs can take longer. [Performance measurements](../scripts/save-performance-current.md)
live in the repository reports and name the builds, machines, and inputs
tested. See [format on save](format-on-save.md) for editor setup.

## Coverage reports and planned work

The repository keeps [corpus checks](../scripts/corpus-acceptance.md),
[lint coverage](../scripts/lint-expansion-checkpoint.md), and
[query acceptance results](../scripts/query-acceptance.md), along with the
revisions and limitations tested. The [developer scripts](../scripts/README.md)
explain how to reproduce those checks.

The [project brief](../.zdev/base/brief.md) and design plans describe unfinished
work alongside current contracts. Use the command guides and references for
implemented behavior; a planned capability is not available just because it
appears in a design document.
