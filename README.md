<h1 align="center">ast-grep-rules</h1>

<p align="center">ast-grep rule packs and prebuilt grammars.</p>

<p align="center">
    <a href="#packs">Packs</a> · <a href="#usage">Usage</a> ·
    <a href="#grammars">Grammars</a> · <a href="#contributing">Contributing</a>
</p>

<p align="center">
    <a href="https://github.com/romnn/ast-grep-rules/actions/workflows/ci.yaml"><img alt="CI status" src="https://img.shields.io/github/actions/workflow/status/romnn/ast-grep-rules/ci.yaml?branch=main&label=ci" /></a>
</p>

Common [ast-grep](https://ast-grep.github.io) rules you can share across repositories. Add only the
packs you need with [mise](https://mise.jdx.dev) or as a git submodule.

## Packs

Each rule lives in `packs/<pack>/<id>.yml` and explains the fix in its `note`.

- [`rust`](packs/rust): attributes and comments, error messages, test modules, eyre and googletest
  assertions, multi-line strings with `indoc!`, raw strings, `thiserror`, `parking_lot`,
  `cfg_select!` (Rust 1.95), `strum`, Diesel queries and credential headers.
- [`typescript`](packs/typescript): decorative comment separators in `.ts` and `.tsx` files.
- [`solid`](packs/solid): Solid 2 owners, cleanups and `<Show>` children, and props spreads.
- [`proto`](packs/proto): one gRPC service per file, declared before its messages. Ships a prebuilt
  protobuf tree-sitter grammar.
- [`dockerfile`](packs/dockerfile): a prebuilt Dockerfile tree-sitter grammar only (no rules yet),
  for your own Dockerfile rules.

## Usage

Pick either [mise](#with-mise) or a [git submodule](#as-a-git-submodule).

### With mise

The `postinstall` hook replaces `.ast-grep/shared` with the packs you list. Commit it with
`mise.lock` so checkouts and editors read the locked rules without running anything; see
[ADR 1](adr/0001-consumers-commit-the-packs-they-copy.md) for why it copies instead of symlinking.

1. Add the tool to `mise.toml`, naming one or more packs (for example, `install rust solid`):

    ```toml
    [settings]
    # Makes mise write mise.lock, which pins the release.
    lockfile = true

    [tools."github:romnn/ast-grep-rules"]
    version = "latest"
    minimum_release_age = "0"
    # Copies the named packs into .ast-grep/shared on every `mise install` and `mise upgrade`.
    postinstall.when = "always"
    postinstall.run = 'sh "$MISE_TOOL_INSTALL_PATH/install" rust'
    ```

    The hook needs a POSIX shell, and mise runs hooks with `cmd` on Windows. If people work on your
    repository there, use the [git submodule](#as-a-git-submodule) instead.

2. Point `sgconfig.yaml` at `.ast-grep/shared` (plus your own rules directory, if you have one):

    ```yaml
    ruleDirs:
      - .ast-grep/shared
    ```

    The `proto` and `dockerfile` packs also need their grammar registered; see [Grammars](#grammars).

3. Install the rules, scan, and commit `mise.lock` and `.ast-grep/shared/` together:

    ```bash
    mise install github:romnn/ast-grep-rules
    ast-grep scan
    ```

4. In CI, reinstall the locked release and fail if the committed copy differs:

    ```bash
    set -e
    mise install --locked github:romnn/ast-grep-rules
    status=$(git status --porcelain --untracked-files=all --ignored=matching \
        -- .ast-grep/shared)
    test -z "$status"
    ```

**Upgrading:** run `mise upgrade`. It installs the newest release and rewrites `.ast-grep/shared`,
so commit `mise.lock` and `.ast-grep/shared/` together; the diff shows which rules changed.

### As a git submodule

1. Add the submodule and check out a release tag (avoid `main`, which can hold unreleased rules):

    ```bash
    git submodule add https://github.com/romnn/ast-grep-rules .ast-grep/ast-grep-rules
    git -C .ast-grep/ast-grep-rules checkout v0.1.0
    ```

2. List each pack you use in `sgconfig.yaml` (ast-grep ignores non-YAML files in a pack):

    ```yaml
    ruleDirs:
      - .ast-grep/ast-grep-rules/packs/rust
    ```

    The `proto` and `dockerfile` packs also need their grammar registered; see [Grammars](#grammars).

3. Commit the submodule and `sgconfig.yaml`, then run `ast-grep scan`.

Submodules are not fetched automatically:

- **Fresh clones:** use `git clone --recurse-submodules` or run `git submodule update --init`.
  Without it, ast-grep stops with an error on the missing rule directory instead of silently
  linting with no rules.
- **GitHub Actions:** set `submodules: true` on `actions/checkout`.

**Upgrading:** fetch tags, check out the new release tag, and commit the updated submodule:

```bash
git -C .ast-grep/ast-grep-rules fetch --tags
git -C .ast-grep/ast-grep-rules checkout vX.Y.Z
```

## Grammars

The `proto` and `dockerfile` packs ship a prebuilt tree-sitter grammar for every platform ast-grep
publishes binaries for. Each pack stores its libraries in `<pack>/grammar/`, named after the Rust
target ast-grep was built for:

- **Linux:** x64 and arm64, glibc and musl (`<target>.so`).
- **macOS:** x64 and arm64 (`<target>.dylib`).
- **Windows:** x64, arm64 and x86 (`<target>.dll`).

Register a grammar in `sgconfig.yaml`, keyed by Rust target. The paths below are for mise; with a
git submodule, replace `.ast-grep/shared/` with `.ast-grep/ast-grep-rules/packs/`:

```yaml
customLanguages:
  proto:
    libraryPath:
      x86_64-unknown-linux-gnu: .ast-grep/shared/proto/grammar/x86_64-unknown-linux-gnu.so
      aarch64-unknown-linux-gnu: .ast-grep/shared/proto/grammar/aarch64-unknown-linux-gnu.so
      x86_64-unknown-linux-musl: .ast-grep/shared/proto/grammar/x86_64-unknown-linux-musl.so
      aarch64-unknown-linux-musl: .ast-grep/shared/proto/grammar/aarch64-unknown-linux-musl.so
      x86_64-apple-darwin: .ast-grep/shared/proto/grammar/x86_64-apple-darwin.dylib
      aarch64-apple-darwin: .ast-grep/shared/proto/grammar/aarch64-apple-darwin.dylib
      x86_64-pc-windows-msvc: .ast-grep/shared/proto/grammar/x86_64-pc-windows-msvc.dll
      aarch64-pc-windows-msvc: .ast-grep/shared/proto/grammar/aarch64-pc-windows-msvc.dll
      i686-pc-windows-msvc: .ast-grep/shared/proto/grammar/i686-pc-windows-msvc.dll
    extensions: [proto]
    expandoChar: _
```

For `dockerfile`, add the same block under `dockerfile:` with `dockerfile` paths and
`extensions: [dockerfile]`, plus top-level `languageGlobs` because Dockerfiles usually have no
extension:

```yaml
languageGlobs:
  dockerfile: [Dockerfile, "*.Dockerfile", "Dockerfile.*"]
```

ast-grep ignores native grammars unless told otherwise:

- **Lint tasks and CI:** pass `--custom-languages allow` to `ast-grep scan` and `ast-grep test`.
- **Plain scans and editors:** trust the checkout once in an interactive terminal (until then, a
  plain `ast-grep scan` fails because a rule or glob names a language ast-grep has not loaded):

  ```bash
  ast-grep scan --custom-languages trust
  ```

## Disabling rules

- **One rule in a repository:** run `ast-grep scan --off=<id>` in your lint task.
- **A single finding:** suppress it with an `// ast-grep-ignore: <id>` comment.

## Contributing

### Adding a rule

1. Add the rule at `packs/<pack>/<id>.yml`, with a `note` explaining how to fix a finding.
2. Add its test cases at `tests/<id>.yml`, with `valid` and `invalid` examples.
3. Update snapshots and run the tests:

    ```bash
    task test:update
    task test
    ```

### Building grammars

[`grammars/Cargo.toml`](grammars/Cargo.toml) declares the two crates.io grammar crates pinned in
[`grammars/Cargo.lock`](grammars/Cargo.lock). Nothing is compiled with cargo; the crate only pins the sources, and
`grammars/<lang>/LICENSE` holds each grammar's license:

- [`proto`](grammars/proto/LICENSE): `tree-sitter-proto`
  ([coder3101/tree-sitter-proto](https://github.com/coder3101/tree-sitter-proto)).
- [`dockerfile`](grammars/dockerfile/LICENSE): `tree-sitter-dockerfile`
  ([camdencheek/tree-sitter-dockerfile](https://github.com/camdencheek/tree-sitter-dockerfile)).

Building and upgrading grammars needs cargo; mise provides tree-sitter and zig:

- `task grammars`: vendors the locked crates, regenerates each `parser.c` from `grammar.js` with
  the `mise.lock` tree-sitter CLI (bringing newer code generation to every grammar), and
  cross-compiles it with the pinned zig into `packs/<lang>/grammar/` for all nine targets.
- `task upgrade`: updates the grammar crates to the newest versions older than the 14-day cooldown
  in [`cooldown.toml`](cooldown.toml) and rebuilds the grammars.
- `task mise:upgrade`: upgrades mise tools and rebuilds the grammars, since a new tree-sitter
  generates different parsers.

CI rebuilds the grammars and fails unless the bytes match the committed libraries. It also runs the
tests with ast-grep's own release build for each of the nine targets
([ADR 3](adr/0003-grammars-are-built-from-pinned-crates.md)).

## License

[MIT](LICENSE). Each grammar keeps its upstream MIT license in `packs/<lang>/grammar/LICENSE`.
