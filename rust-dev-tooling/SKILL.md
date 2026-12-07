---
name: rust-dev-tooling
description: "Use when doing day-to-day Rust development - checking, formatting, linting with clippy, testing (one test, nextest, doc tests, coverage), reading docs, inspecting and auditing dependencies, pinning the toolchain and MSRV, features and workspaces, debugging, benchmarking and profiling, fuzzing, miri for unsafe code, and wiring rust-analyzer into an editor. Triggers on - cargo check, cargo fmt --check, cargo clippy -D warnings, clippy --fix, cargo test -- --nocapture, cargo nextest, cargo doc --open, cargo tree -i, cargo update -p, cargo audit, cargo deny, unused dependencies, rust-toolchain.toml, rust-version MSRV, edition 2024, cargo fix --edition, --features, --workspace -p, RUST_BACKTRACE, rust-gdb, cargo bench, criterion, flamegraph, cargo fuzz, cargo miri, rust-analyzer, bacon."
---

# Rust Development Tooling

If the project has a Makefile, use its targets for build, test, lint and
release (as for Go, see `go-via-make`), and add a target when a command below
becomes routine. Read-only commands (`cargo tree`, `cargo doc`, `rustup show`)
run directly.

## The inner loop

| Goal | Command |
|---|---|
| Fastest compile check (no codegen) | `cargo check --all-targets` |
| Build / run | `cargo build`, `cargo run -- <args>` (args after `--` go to the program) |
| Release build | `cargo build --release` |
| Watch and re-check on save | `bacon` (`cargo install --locked bacon`); `cargo-watch` is in maintenance mode |
| Where a crate's docs are | `cargo doc --open` (this crate + deps, offline); `cargo doc --no-deps --document-private-items` for internals |
| Toolchain in use | `rustup show`; `rustc -Vv` |

## Formatting and linting

| Goal | Command |
|---|---|
| Format in place | `cargo fmt` |
| **CI check, no changes** | `cargo fmt --all -- --check` |
| Lint everything, warnings fail | `cargo clippy --all-targets --all-features -- -D warnings` |
| Apply machine-fixable lints | `cargo clippy --fix --allow-dirty` (start from a clean tree, review the diff) |
| Stricter lint set for a review | add `-W clippy::pedantic`; for panic audits `-W clippy::unwrap_used -W clippy::expect_used -W clippy::indexing_slicing` |

- Put the project's lint policy in `Cargo.toml` (`[lints.rust]`,
  `[lints.clippy]`, or `[workspace.lints]` with `lints.workspace = true` in each
  member) instead of `#![deny]` attributes scattered through `lib.rs`.
- `#[allow(...)]` on a single item gets a comment saying why.

## Testing

| Goal | Command |
|---|---|
| All tests | `cargo test` |
| Tests whose name contains a string | `cargo test parse_` |
| Exactly one test | `cargo test module::tests::parses_empty -- --exact` |
| One integration test file | `cargo test --test cli` |
| Show `println!` output | `cargo test -- --nocapture` |
| Single-threaded (shared state, env vars) | `cargo test -- --test-threads=1` |
| Only doc tests / skip them | `cargo test --doc` / `cargo test --lib --bins --tests` |
| Include `#[ignore]` tests | `cargo test -- --include-ignored` |
| Faster runner, per-test isolation, retries | `cargo nextest run` (`cargo install --locked cargo-nextest`); does not run doc tests, so CI runs `cargo test --doc` too |
| Coverage | `cargo llvm-cov --html` (`cargo install --locked cargo-llvm-cov`) |
| Snapshot tests | `insta` crate; review with `cargo insta review` |
| Property tests | `proptest` crate |

`cargo test` runs from the crate root; tests needing fixtures use
`env!("CARGO_MANIFEST_DIR")` to find them. Use `tempfile` for scratch dirs.

## Dependencies

| Goal | Command |
|---|---|
| Add / remove | `cargo add serde --features derive`, `cargo remove serde` |
| Why is X in the tree | `cargo tree -i X` (inverted: who depends on it) |
| Duplicate versions | `cargo tree -d` |
| Feature resolution of a crate | `cargo tree -e features -i X` |
| Update one crate within semver | `cargo update -p X`; to a specific version `cargo update -p X --precise 1.2.3` |
| Outdated crates | `cargo outdated` (`cargo install --locked cargo-outdated`) |
| Known vulnerabilities (RustSec) | `cargo audit` (`cargo install --locked cargo-audit`) |
| Advisories + licenses + bans + sources policy | `cargo deny init` once, then `cargo deny check` |
| Unused dependencies | `cargo machete` (fast, heuristic) or `cargo +nightly udeps` (exact) |
| Breaking API changes in a library | `cargo semver-checks` before a release |

- Commit `Cargo.lock`, for libraries as well as binaries: Cargo's guidance
  changed to recommend it, so CI builds are reproducible.
- `cargo install --locked` uses the tool's own lock file; without it, installs
  can pull newer, broken dependency versions.
- New dependencies with `build.rs` or proc macros run code at build time:
  review them (see `security-rules`).

## Toolchain, edition and MSRV

| Goal | How |
|---|---|
| Pin the toolchain for everyone and CI | `rust-toolchain.toml` with `[toolchain] channel = "1.96.0"` and `components = ["rustfmt", "clippy"]` |
| Run one command on another toolchain | `cargo +nightly ...`, `cargo +1.85 check` |
| Declare the minimum supported Rust | `rust-version = "1.85"` in `[package]`; verify with `cargo +1.85 check` |
| Move to a new edition (2024 needs 1.85+) | `cargo fix --edition`, then set `edition = "2024"`, then `cargo fix --edition-idioms` |
| Add a target for cross builds | `rustup target add aarch64-unknown-linux-musl` (release builds: see `rust-releases-howto`) |

## Features and workspaces

| Goal | Command |
|---|---|
| One member of a workspace | `cargo test -p mycrate` |
| Everything | `cargo test --workspace` |
| All / no default features | `--all-features`, `--no-default-features --features x` |
| Check every feature combination | `cargo hack check --feature-powerset` (`cargo install --locked cargo-hack`) |

Features must be additive: enabling one must never remove behaviour another
crate relies on.

## Debugging

- `RUST_BACKTRACE=1` (or `full`) for panic backtraces; `RUST_LOG=debug` for
  `env_logger` / `tracing-subscriber` with an env filter.
- `dbg!(expr)` prints file, line and value to stderr and returns the value.
- Debuggers: `rust-gdb target/debug/app` or `rust-lldb` (pretty-print `Vec`,
  `String`, `Option`); VS Code with CodeLLDB.
- Expand macros: `cargo expand` (`cargo install --locked cargo-expand`).
- Undefined behaviour in `unsafe`: `rustup +nightly component add miri`, then
  `cargo +nightly miri test`.
- Memory errors in FFI: `RUSTFLAGS=-Zsanitizer=address cargo +nightly test
  --target x86_64-unknown-linux-gnu`.

## Performance

| Goal | Command |
|---|---|
| Benchmarks | `criterion` crate in `benches/`, run `cargo bench`; compare with `cargo bench -- --save-baseline before` then `--baseline before` |
| CPU flame graph | `cargo flamegraph --bin app -- <args>` (`cargo install --locked flamegraph`; needs `perf`) |
| Where binary size goes | `cargo bloat --release --crates` |
| Build time per crate | `cargo build --timings` (writes an HTML report) |
| Release profile knobs | `[profile.release] lto = "thin"`, `codegen-units = 1`, `strip = true`, `panic = "abort"` (measure before keeping) |

Profile release builds with debug info: `[profile.release] debug = "line-tables-only"`.

## Fuzzing

`cargo install --locked cargo-fuzz`, then `cargo +nightly fuzz init`,
`cargo +nightly fuzz add parse_config`, and
`cargo +nightly fuzz run parse_config -- -max_total_time=60`. Crashes land in
`fuzz/artifacts/`; turn each into a regular test.

## Editors and AI assistants

- rust-analyzer: `rustup component add rust-analyzer` (keeps it matched to the
  toolchain). VS Code: the `rust-lang.rust-analyzer` extension; Zed and Helix
  detect it.
- Set rust-analyzer's check command to clippy (`"rust-analyzer.check.command":
  "clippy"`) so the editor shows the same lints as CI.
- Long-running watchers (`bacon`, `cargo watch`) are for the user's terminal:
  give the command, do not start it yourself.

## A CI lint and audit target

```make
lint:
	cargo fmt --all -- --check
	cargo clippy --all-targets --all-features -- -D warnings

audit:
	cargo audit
	cargo deny check
```

## Related skills

- `rust-releases-howto` - static musl builds, .deb, Homebrew, crates.io
- `security-rules` - review checklist; `references/rust.md` for Rust specifics
- `test-as-guardrails`, `edge-case-discovery` - what the tests should prove
- `refactoring` - process for safe refactors
