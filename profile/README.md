## Soro-Forge

Static analysis and repository-health tooling for [Soroban](https://developers.stellar.org/docs/build/smart-contracts/overview) smart contract projects.

### The problem we work on

Soroban contracts are Rust, and Rust has excellent tooling — as long as the code compiles. The failures that hurt a contract repository most are the ones that happen *before* the compiler can help you:

- A merge conflict resolved by keeping both sides, leaving the same function defined twice inside one `impl`.
- An `impl` block left unclosed, so every error the compiler reports points at the wrong place and the real cause is thousands of lines earlier.
- Test files sitting on disk that no `mod` declaration references, so they are never compiled and never run, and coverage silently reports on a subset of the suite.
- Error enum variants assigned discriminants that collide, changing what a contract returns on-chain.

Each of these is cheap to detect by reading the file as text. None of them are detectable by a tool that needs the crate to build first. That gap is what this organization exists to fill.

The motivating case was a production Soroban contract in which one bad merge duplicated eighteen functions and left a block unclosed. The corruption went unnoticed for days, because the crate could not be compiled to find out.

### Projects

**[soroban-forge](https://github.com/Soro-Forge/soroban-forge)** — a workspace of small, independent checks. Each check is a library crate that takes source text and returns findings with line numbers. Checks never depend on one another, so they can be written, reviewed and merged in parallel.

Available now:

| Check | Detects |
| --- | --- |
| `brace-depth` | Unclosed and unmatched braces, reported at the line that opened them |
| `duplicate-fn` | Functions defined more than once within a single block |
| `orphan-modules` | Test files on disk that no `mod` declaration references |
| `enum-discriminants` | Enum variants resolving to the same discriminant value |

In progress: a command line runner, a GitHub Action that reports findings on a pull request, and further checks for conflict markers, module root collisions and over-long `symbol_short!` literals.

### Contributing

Contributions are welcome and the work is deliberately structured to make them easy to pick up. Every tool lives in its own folder with its own tests and fixtures, so a change touches one directory and reviews as a self-contained piece of work.

Start with [CONTRIBUTING.md](https://github.com/Soro-Forge/soroban-forge/blob/main/CONTRIBUTING.md) and the [architecture notes](https://github.com/Soro-Forge/soroban-forge/blob/main/docs/ARCHITECTURE.md), then look through the [open issues](https://github.com/Soro-Forge/soroban-forge/issues). Two are marked good first issue.
