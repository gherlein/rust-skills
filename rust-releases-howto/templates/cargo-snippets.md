# Cargo.toml and main.rs snippets

## Single crate

```toml
[package]
name = "<crate>"
version = "0.1.0"
edition = "2024"
rust-version = "1.85"
description = "One-line summary"
license = "MIT OR Apache-2.0"
repository = "https://github.com/<owner>/<repo>"
readme = "README.md"
keywords = ["cli"]
categories = ["command-line-utilities"]

# The binary name defaults to the package name; set it only when they differ.
[[bin]]
name = "<tool>"
path = "src/main.rs"

[profile.release]
# Smaller, faster release binaries; drop any line the project objects to.
lto = "thin"
codegen-units = 1
strip = "symbols"
```

The version to bump is `[package] version`.

## Workspace (binary at the root, library crates under crates/)

```toml
[package]
name = "<crate>"
version.workspace = true
edition.workspace = true
license.workspace = true
repository.workspace = true

[workspace]
members = ["crates/*"]
resolver = "3"

[workspace.package]
version = "0.1.0"
edition = "2024"
license = "MIT OR Apache-2.0"
repository = "https://github.com/<owner>/<repo>"

# Internal crates carry a version as well as a path so the published binary
# resolves them from crates.io. Keep each version in step with
# workspace.package.version.
[workspace.dependencies]
<crate>-core = { path = "crates/<crate>-core", version = "0.1.0" }

[dependencies]
<crate>-core = { workspace = true }
```

Each member's `Cargo.toml` uses `version.workspace = true` (and the other
`.workspace = true` fields). A bump changes `[workspace.package] version` and
every internal `version` under `[workspace.dependencies]`. Third-party
dependencies must not change, even when one sits at the same version number,
so the edit rewrites `version = "<old>"` only inside `[package]` and
`[workspace.package]`, and on inline `path = ...` lines (the internal crates):

```sh
old=0.1.0 new=0.2.0
for manifest in $(git ls-files 'Cargo.toml' '**/Cargo.toml'); do
    awk -v old="$old" -v new="$new" '
        /^\[/ { section = $0 }
        section ~ /^\[(workspace\.)?package\]/ && $0 == "version = \"" old "\"" {
            print "version = \"" new "\""; next
        }
        /path *=/ && (position = index($0, "version = \"" old "\"")) {
            $0 = substr($0, 1, position - 1) "version = \"" new "\"" \
                substr($0, position + length("version = \"" old "\""))
        }
        { print }' "$manifest" > "$manifest.new" && cat "$manifest.new" > "$manifest" && rm "$manifest.new"
done
cargo update --workspace                 # refresh Cargo.lock for the new version
git diff --stat; git diff -U0 -- '*.toml' | grep '^[-+]' | grep -v '^[-+][-+]'
```

Read the diff anyway: only the package/workspace version and the internal
crates' versions may differ, and `Cargo.lock` must change only for those
crates. A version written with a trailing comment or different spacing is not
matched; edit it by hand.

If the crate is never going on crates.io, add `publish = false` to every
`[package]` and the internal deps need no `version`.

## --version from Cargo.toml

With clap (derive), `version` with no value takes `CARGO_PKG_VERSION`:

```rust
use clap::Parser;

#[derive(Parser)]
#[command(version, about)]
struct Cli {
    // ...
}
```

`<tool> --version` then prints `<tool> X.Y.Z` (binary name, space, version).

Without clap:

```rust
const VERSION: &str = env!("CARGO_PKG_VERSION");

fn main() {
    if std::env::args().nth(1).as_deref() == Some("--version") {
        println!("<tool> {VERSION}");
        return;
    }
    // ...
}
```

Add a test that the binary reports the Cargo version, so a stray hard-coded
string cannot drift. It goes in `tests/version.rs` of the crate that owns the
binary (`CARGO_BIN_EXE_<tool>` exists only there), which in a workspace may be
a member crate rather than the root:

```rust
use std::process::Command;

#[test]
fn version_flag_reports_cargo_version() {
    let output = Command::new(env!("CARGO_BIN_EXE_<tool>"))
        .arg("--version")
        .output()
        .expect("run <tool> --version");
    assert!(output.status.success());
    let stdout = String::from_utf8(output.stdout).expect("utf-8 version output");
    let expected = format!("<tool> {}", env!("CARGO_PKG_VERSION"));
    assert_eq!(stdout.trim(), expected);
}
```

## Fast allocator for the musl builds

musl's malloc is slow under allocation-heavy work (many small allocations,
many threads). Swap in mimalloc for musl only, so glibc dev builds are
unchanged. Add it when the tool is allocation-heavy or a benchmark shows the
musl build is slower than the glibc one; ask the user when unsure.

```toml
[target.'cfg(target_env = "musl")'.dependencies]
mimalloc = { version = "0.1", default-features = false }
```

```rust
// src/main.rs, top level
#[cfg(target_env = "musl")]
#[global_allocator]
static GLOBAL_ALLOCATOR: mimalloc::MiMalloc = mimalloc::MiMalloc;
```

mimalloc compiles C, which cargo-zigbuild's zig toolchain handles for both
musl targets.

## Dependencies that break static musl builds

| Dependency | Problem | Fix |
|---|---|---|
| `reqwest` default / `native-tls` / `openssl` | Links the system OpenSSL | `reqwest = { default-features = false, features = ["rustls-tls"] }`, or `openssl = { features = ["vendored"] }` |
| `git2` | Links libgit2/OpenSSL | `features = ["vendored-libgit2", "vendored-openssl"]`, or `gix` |
| `rusqlite` | Links system SQLite | `features = ["bundled"]` |
| `libz-sys` / `flate2` with zlib | System zlib | `flate2` default (miniz_oxide), or `libz-sys` `static` |

`make static` finds these before a release does.
