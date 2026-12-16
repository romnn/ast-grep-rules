<h1 align="center">ast-grep-rules</h1>

<p align="center">Shared ast-grep rule packs, with prebuilt grammars.</p>

<p align="center">
    <a href="#packs">Packs</a> · <a href="#use-them-in-a-repository">Use them</a> ·
    <a href="#upgrade">Upgrade</a> · <a href="#add-a-rule">Add a rule</a>
</p>

<p align="center">
    <a href="https://github.com/romnn/ast-grep-rules/actions/workflows/ci.yaml"><img alt="CI status" src="https://img.shields.io/github/actions/workflow/status/romnn/ast-grep-rules/ci.yaml?branch=main&label=ci" /></a>
</p>

[ast-grep](https://ast-grep.github.io) lint rules that many repositories share instead of copying.
A repository installs them with [mise](https://mise.jdx.dev) and commits the packs it uses, so every
checkout lints with exactly the version its `mise.lock` pins.

Good for:

- **Repositories that already use mise** for their tools.
- **House rules** that should read the same in every repository: error messages, test layout,
  `indoc!` and raw strings, eyre and googletest assertions, Solid 2 reactivity, proto layout.
- **Protobuf and Dockerfile rules** without compiling a tree-sitter grammar in every repository.

Not for:

- **Grammars on other platforms:** they are built for Linux with glibc and macOS (11 on arm64,
  10.12 on Intel), each on x64 and arm64, and Windows on x64, not for musl or Windows on arm64.

## Packs

- **`rust`**: attributes and comments, error messages, test modules, eyre and googletest
  assertions, multi-line strings with `indoc!`, raw strings, `thiserror`, `parking_lot`,
  `cfg_select!` (Rust 1.95), `strum`, Diesel queries and credential headers.
- **`typescript`**: decorative comment separators in `.ts` and `.tsx` files.
- **`solid`**: Solid 2 owners, cleanups and `<Show>` children, and props spreads.
- **`proto`**: one gRPC service per file, declared before its messages, with the protobuf grammar.
- **`dockerfile`**: the Dockerfile grammar alone, for a repository's own Dockerfile rules.

Every rule lives in [`packs/<pack>/<id>.yml`](packs) and explains its fix in its `note`.

## Use them in a repository

1. Declare the tool in `mise.toml`, naming the packs the repository needs:

    ```toml
    [tools."github:romnn/ast-grep-rules"]
    version = "latest"
    minimum_release_age = "0"
    # Copies the named packs into .ast-grep/shared on every `mise install` and `mise upgrade`.
    postinstall.when = "always"
    postinstall.run = 'sh "$MISE_TOOL_INSTALL_PATH/install" rust'
    ```

2. Point `sgconfig.yaml` at the copy, and add `.ast-grep/rules` when the repository keeps rules of
   its own:

    ```yaml
    ruleDirs:
      - .ast-grep/shared
    ```

3. Install, then commit `mise.lock` and `.ast-grep/shared/` together:

    ```bash
    mise install github:romnn/ast-grep-rules
    ast-grep scan
    ```

4. In CI, install the locked release by name, which rewrites the copy, and fail when it differs
   from the committed one:

    ```bash
    set -e
    mise install --locked github:romnn/ast-grep-rules
    status=$(git status --porcelain --untracked-files=all --ignored=matching \
        -- .ast-grep/shared)
    test -z "$status"
    ```

The `proto` and `dockerfile` packs bring a compiled grammar for each platform. Register it in
`sgconfig.yaml`, and pass `--custom-languages allow` to every `ast-grep scan` and `ast-grep test`,
since ast-grep skips native grammars unless told to load them:

```yaml
customLanguages:
  proto:
    libraryPath:
      x86_64-unknown-linux-gnu: .ast-grep/shared/proto/grammar/x86_64-unknown-linux-gnu.so
      aarch64-unknown-linux-gnu: .ast-grep/shared/proto/grammar/aarch64-unknown-linux-gnu.so
      x86_64-apple-darwin: .ast-grep/shared/proto/grammar/x86_64-apple-darwin.dylib
      aarch64-apple-darwin: .ast-grep/shared/proto/grammar/aarch64-apple-darwin.dylib
      x86_64-pc-windows-msvc: .ast-grep/shared/proto/grammar/x86_64-pc-windows-msvc.dll
    extensions: [proto]
    expandoChar: _
```

The `dockerfile` entry has the same shape, with `extensions: [dockerfile]` and, because a
Dockerfile usually has no extension, `languageGlobs: {dockerfile: [Dockerfile, "*.Dockerfile",
"Dockerfile.*"]}` at the top level.

For plain `ast-grep scan` and the editor, trust the grammars once per checkout, in a terminal:

```bash
ast-grep scan --custom-languages trust
```

Until then a plain scan in a checkout that uses either pack fails, because its rules or globs name a
language ast-grep has not loaded.

A rule that does not fit one repository is switched off in its lint task with
`ast-grep scan --off=<id>`; a single finding is suppressed with an `// ast-grep-ignore: <id>`
comment.

The copy is committed on purpose: a symlink into mise's install directory would keep pointing at the
old version after a pull that changes `mise.lock`. [ADR 1](adr/0001-consumers-commit-the-packs-they-copy.md)
has the full reasoning.

## Upgrade

`mise upgrade` installs the newest release, and the hook rewrites `.ast-grep/shared` in the same
step. Commit the changed `mise.lock` and `.ast-grep/shared/` together; the diff shows exactly which
rules changed.

## Add a rule

1. Write the rule as `packs/<pack>/<id>.yml`, with a `note` that says how to fix a finding.
2. Write its cases as `tests/<id>.yml`, with `valid` and `invalid` examples.
3. Record the snapshots and run every test:

    ```bash
    task test:update
    task test
    ```

## Grammars

[`grammars/`](grammars) holds the vendored tree-sitter sources, each with its upstream license:

- **proto:** [sdoerner/tree-sitter-proto](https://github.com/sdoerner/tree-sitter-proto) at
  `35a6a3b`.
- **dockerfile:** [camdencheek/tree-sitter-dockerfile](https://github.com/camdencheek/tree-sitter-dockerfile)
  at `971acdd`.

`task grammars` cross-compiles them with zig into `packs/<lang>/grammar/`, and CI rebuilds them and
fails unless the bytes match the committed libraries.
[ADR 2](adr/0002-grammars-are-cross-compiled-and-committed.md) has the reasoning.

## License

MIT; each grammar keeps its upstream MIT license in `packs/<lang>/grammar/LICENSE`.
