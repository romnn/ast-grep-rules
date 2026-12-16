# 3. Grammars are built from pinned crates with pinned tools and committed, and CI proves they match

**Status:** accepted · **Date:** 2026-12-16 · supersedes [ADR 2](0002-grammars-are-cross-compiled-and-committed.md)

## Context

Rules for protobuf and Dockerfile need a tree-sitter grammar, which ast-grep loads as a native
library for the platform it runs on.
Each consuming repository used to vendor the grammar sources and compile them with the host's C
compiler before linting, so every repository carried the sources and a build step, and a machine
without a C compiler could not lint.

[ADR 2](0002-grammars-are-cross-compiled-and-committed.md) vendored each grammar's generated C at a recorded upstream commit, so neither upstream
changes nor newer tree-sitter code generation reached the libraries without vendoring by hand.
Upstream grammars still change, and so does the code tree-sitter generates for them.
A grammar's `parser.c` is generated from its `grammar.js`; only an external scanner, such as the
Dockerfile grammar's `scanner.c`, is written by hand.
crates.io is the only registry that publishes both grammars: `tree-sitter-proto` is coder3101's
grammar and `tree-sitter-dockerfile` camdencheek's.
npm has no protobuf grammar, and its `tree-sitter-dockerfile` is a security placeholder.

## Decision

`grammars/Cargo.toml` depends on the grammar crates and `grammars/Cargo.lock` pins them, so cooldown
gates and upgrades them like any dependency; nothing in it is compiled with cargo.
`grammars/<lang>/LICENSE` keeps each grammar's license, since the Dockerfile crate ships none.

`task grammars` vendors the locked crates, generates each parser again from the crate's `grammar.js`
with the tree-sitter CLI that `mise.lock` pins, and cross-compiles it with zig into
`packs/<lang>/grammar/`.
It builds one library for every target ast-grep publishes a release build for: Linux on glibc and
musl and macOS, each on x64 and arm64, and Windows on x64, arm64 and x86.
The libraries, and a copy of the grammar's license, are committed and ship in the pack like its rules.

zig is pinned to an exact version, glibc libraries link against glibc 2.17, macOS libraries target
the oldest release ast-grep runs on and get a fixed install name, and no build path ends up in a
library.
CI and every release rebuild the grammars and fail unless the result matches the committed
libraries byte for byte, so a published library cannot drift from the sources it claims to come
from.
CI also runs the tests with ast-grep's own release build for each target, so every library is
loaded on its own platform, and a release publishes only after all of CI passes.

## Consequences

- A consumer needs no C compiler, and its lint tasks need no build step.
- Each consumer registers the grammar in its `sgconfig.yaml` and passes `--custom-languages allow`
  in its tasks, because ast-grep skips native grammars unless told to load them.
  Plain scans and the editor fail until `--custom-languages trust` is run once per checkout, which
  ast-grep accepts only in an interactive terminal.
- `task upgrade` and `task mise:upgrade` rebuild the grammars, so a new grammar crate or a new
  tree-sitter lands together with the libraries it builds.
  Bumping zig changes the bytes too, so it is a deliberate change with its own `task grammars`.
- A rule depends on the node kinds of the grammar it is written for, so changing the crate behind a
  grammar can change what the rule matches; the tests show it.
- The repository carries a Cargo project only to pin the grammars, and building them needs cargo.

## References

- [`grammars/Cargo.toml`](../grammars/Cargo.toml): the grammar crates.
- [`taskfile.yaml`](../taskfile.yaml): `grammars`, `grammars:check`, `upgrade`.
- [`sgconfig.yaml`](../sgconfig.yaml): how this repository registers the grammars for its tests.
