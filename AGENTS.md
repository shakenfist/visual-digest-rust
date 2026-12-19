# AGENTS.md — guidance for AI agents working in visual-digest-rust

## Build / test / lint commands

All Rust work runs inside Docker to keep the host toolchain-free.
The wrapper script handles image build-on-demand, cache directories,
and UID mapping.

```bash
# Format check + clippy (used by CI and pre-commit)
./scripts/check-rust.sh check

# Auto-fix formatting and clippy --fix
./scripts/check-rust.sh fix

# Credential scan of the history, as CI runs it (needs gitleaks and
# ssh-keygen; the script plants a positive control first)
tools/gitleaks-scan.sh

# Full test suite
docker run --rm -v "$PWD":/workspace -w /workspace \
    -v "$PWD/.cargo-cache/registry":/build/.cargo/registry \
    -v "$PWD/.cargo-cache/git":/build/.cargo/git \
    -u "$(id -u):$(id -g)" -e HOME=/build \
    visual-digest-rust-dev \
    cargo test --workspace --all-features

# no_std smoke (library must compile without std)
docker run --rm -v "$PWD":/workspace -w /workspace \
    -v "$PWD/.cargo-cache/registry":/build/.cargo/registry \
    -v "$PWD/.cargo-cache/git":/build/.cargo/git \
    -u "$(id -u):$(id -g)" -e HOME=/build \
    visual-digest-rust-dev \
    cargo build --workspace --no-default-features
```

Build the Docker image first if it does not exist:

```bash
docker build -t visual-digest-rust-dev .devcontainer/
```

The `Makefile` wraps these in convenience targets (`make build`,
`make test`, `make lint`, `make lint-fix`) that use the same Docker
image and cache mounts.

## Releasing

Only `shakenfist-visual-digest` is published to crates.io;
`digest-decode` is `publish = false`. The release flow is two-phase and
PR-gated, modelled on ryll:

```bash
make propose-release X.Y.Z   # branch off develop, bump version, lint+test, push
make tag-release X.Y.Z       # after the PR merges: tag develop
CARGO_REGISTRY_TOKEN=... make publish-crates   # upload (IRREVERSIBLE)
```

There is no tag-triggered release workflow — `make publish-crates` is
the deliberate manual upload. See README.md "Releasing" for detail.

## no_std discipline — critical invariant

The encoder (`shakenfist-visual-digest` with default features) MUST
remain `no_std`-compatible. This is enforced by the `#![cfg_attr]`
at the top of `lib.rs` and by the CI `--no-default-features` build step.

Rules:
- Code in `lib.rs` and any module compiled without the `decode` feature
  must not use `std`. Use `core::` equivalents.
- The `decode` feature unlocks `std` (and `alloc`). Code behind
  `#[cfg(feature = "decode")]` may use `Vec`, `String`, `Box`, etc.
- The `crc` dependency is already declared with `default-features =
  false` to satisfy the `no_std` constraint.
- Do not add `std`-requiring crates to default dependencies.

Which feature needs `std` is tabulated in the feature flag matrix in
`ARCHITECTURE.md`; update it there when adding or changing a feature.

## Code conventions

- Formatting is managed by `rustfmt`. Do not fight it; run
  `./scripts/check-rust.sh fix` to apply it.
- Clippy is run with `-D warnings`. All warnings are errors.
- `clippy::unwrap_used` is on for production code (`clippy.toml`
  exempts tests). The decoder reads untrusted screenshots, so return
  an error instead; where a value is provably present, use
  `expect("why")` or a helper such as `decoder.rs`'s `read_array`.
- `clippy::too_many_lines` is on, with the threshold and the counts it
  was chosen against in `clippy.toml`. Exempt a function with
  `#[expect(clippy::too_many_lines, reason = "...")]`, never
  `#[allow]`: an `expect` goes unfulfilled once the function shrinks
  below the threshold, so the exemption is removed rather than left as
  a standing licence to grow back.
- String literals: use the Rust idiom (double-quoted). The project's
  Python convention of preferring single quotes does not apply here.
- Line wrapping: `rustfmt` handles Rust source. For shell scripts and
  documentation, wrap at 80 characters.
- Source files over 1,500 lines are listed in
  `tools/source-size-baseline` and may not grow past their entry. The
  list is currently empty. Making an oversize file longer, or taking a
  new file past the threshold, means raising or adding its entry by hand
  in the same pull request and saying in the description why the file
  should grow rather than split. Shrinking needs no edit:
  `python3 -I tools/source-size-ratchet.py --update` lowers entries and
  never raises one.
- A comment block over 15 lines (full-line `#` or `//` comments, not
  `///` or `//!` doc comments) is ratcheted the same way against
  `tools/comment-block-baseline`: lengthening or adding one fails the
  hook until its entry is raised by hand, with the reason in the pull
  request description.

## Cross-repo relationships

- **shakenfist/uncalibrated-sextant** — UEFI firmware; consumes this
  crate with default features (encoder, `no_std`), pinned to a git
  `rev` rather than a crates.io version. Any change to the encoder's
  public API or wire output must be coordinated with a corresponding
  change in Sextant.
- **shakenfist/ryll** — Host-side test harness; depends on the
  crates.io release with the `qr` and `serde` features, behind
  `shakenfist-spice-renderer`'s optional `digest-decode` feature.

## Further reading

Two pages under `docs/` hold the reasoning this file only points at.
Read the relevant one before proposing a change it covers, rather than
inferring the intent from the code.

- `docs/design-decisions.md` — why the API surface, the feature flags
  and the distribution are shaped as they are.
- `docs/visual-digest-format.md` — the wire format specification. **Do
  not change the wire format** without updating that page and the golden
  test fixtures in `shakenfist-visual-digest/tests/golden/` in the same
  change.
