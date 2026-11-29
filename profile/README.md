## Soro-Forge

Static analysis and repository-health tooling for [Soroban](https://developers.stellar.org/docs/build/smart-contracts/overview) smart contract projects.

### The problem we work on

Soroban contracts are Rust, and Rust has excellent tooling as long as the code compiles. The failures that hurt a contract repository most are the ones that happen *before* the compiler can help:

- A merge conflict resolved by keeping both sides, leaving the same function defined twice inside one `impl`.
- An `impl` block left unclosed, so every error the compiler reports points at the wrong place and the real cause is thousands of lines earlier.
- Test files sitting on disk that no `mod` declaration references, so they are never compiled and never run, and coverage silently reports on a subset of the suite.
- Error enum variants assigned discriminants that collide, changing what a contract returns on-chain.

Each of these is cheap to detect by reading the file as text. None of them are detectable by a tool that needs the crate to build first. That gap is what this organization exists to fill.

The motivating case was a production Soroban contract in which one bad merge duplicated eighteen functions and left a block unclosed. The corruption went unnoticed for days, because the crate could not be compiled to find out.

### Projects

**[soroban-forge](https://github.com/Soro-Forge/soroban-forge)** is a workspace of small, independent checks. Each check is a library crate that takes source text and returns findings with line numbers. Checks never depend on one another, so they can be written, reviewed and merged in parallel.

| Check | Detects |
| --- | --- |
| `brace-depth` | Unclosed and unmatched braces, reported at the line that opened them |
| `duplicate-fn` | Functions defined more than once within a single block |
| `orphan-modules` | Test files on disk that no `mod` declaration references |
| `enum-discriminants` | Enum variants resolving to the same discriminant value |

The `forge` CLI runs every check over a tree and exits `0`, `1` or `2`:

```bash
cargo run --quiet -p forge-cli --bin forge -- .
```

```text
src/lib.rs:42: brace-depth: brace depth ends at 2; the `{` opened here was never closed
src/lib.rs:17: duplicate-fn: function `settle` is defined 2 times at lines 17, 88
2 findings in 37 files
```

Output formats are text, JSON and GitHub workflow commands. A composite action at the repository root installs the CLI and annotates the pull request diff, so a repository can adopt the checks in one workflow step:

```yaml
      - uses: Soro-Forge/soroban-forge@v1
        with:
          path: contracts
```

### Why text analysis

Every existing Rust tool in the ecosystem requires a parseable file. The moment you need these checks is the moment parsing fails. Reading source as text, while respecting comments, strings, raw strings and character literals, is the only approach that works on a crate that no longer compiles.

The trade-off is honest: a text scanner understands less than a parser. Each check documents what it ignores, and each finding points at a line a human can inspect.

### Contributing

Contributions are welcome and the work is deliberately structured to make them easy to pick up. Every tool lives in its own folder with its own tests and fixtures, so a change touches one directory and reviews as a self-contained piece of work.

Start with [CONTRIBUTING.md](https://github.com/Soro-Forge/soroban-forge/blob/main/CONTRIBUTING.md) and the [architecture notes](https://github.com/Soro-Forge/soroban-forge/blob/main/docs/ARCHITECTURE.md), then look through the [open issues](https://github.com/Soro-Forge/soroban-forge/issues). We are exploring what is possible on Stellar, and we are happy to share the journey. The project is open to contributions: fixes, tests, documentation and ideas are all welcome. Every contribution is reviewed with care, and we appreciate the time and thought behind it.
