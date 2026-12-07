# README sections

Replace `<owner>`, `<repo>`, `<crate>`, `<package>`, `<tool>`, and `<rust-min>`
(the `rust-version` in Cargo.toml, or the first release of the edition: 1.85
for edition 2024). Place `## Install` near the top (before the quick start)
and `### Releasing` under `## Development`. State only the platforms actually
tested. Drop the crates.io line if the crate is not published there, and the
"From a checkout" block if the Makefile has no `install` target.

````markdown
## Install

`<tool>` runs on Linux, on x86_64 and aarch64. Every method below installs the
same thing; `<tool> --version` shows which version you have.

### Debian and Ubuntu: install or upgrade in one step

```sh
arch=$(dpkg --print-architecture)   # amd64 or arm64
ver=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/<owner>/<repo>/releases/latest | sed 's|.*/v||')
curl -fLO https://github.com/<owner>/<repo>/releases/download/v${ver}/<package>_${ver}_linux_${arch}.deb
sudo apt install ./<package>_${ver}_linux_${arch}.deb
```

This installs the newest release's `.deb` of the static binary into
`/usr/bin`, and this README into `/usr/share/doc/<package>/`. There is no apt
repository yet, so run the same lines again to upgrade. `sudo apt remove
<package>` removes it. `make deb` builds the same packages from a checkout into
`dist/`.

### Homebrew

```sh
brew tap gherlein/tap
brew trust gherlein/tap
brew install <package>
```

Homebrew refuses to load formulae from a tap it does not trust, so the `brew
trust` step is required. The formula is Linux only (Homebrew on Linux); on
macOS use cargo, below. `brew upgrade <package>` picks up new releases. The
formula installs a prebuilt static binary that needs nothing else: no Rust
toolchain, no libraries.

Prebuilt `.tar.gz` archives are also on the
[Releases](https://github.com/<owner>/<repo>/releases) page.

### Cargo, if you already work in Rust

To build `<tool>` yourself (to follow `main` between releases, or on macOS,
which has no prebuilt binary), use cargo. It needs Rust <rust-min> or later;
distribution `cargo` packages are often older and can fail with "this version
of Cargo is older than the `<edition>` edition" (use the crate's edition), so
use [rustup](https://rustup.rs) and `rustup update stable`.

```sh
cargo install --locked <crate>                                              # newest release on crates.io
cargo install --locked --git https://github.com/<owner>/<repo> <crate>     # latest code on main
```

Either puts `<tool>` in `~/.cargo/bin`; add `--root ~/.local` to install into
`~/.local/bin` instead. Running the same command again upgrades. If you also
have a packaged copy, check which one runs with `type -a <tool>`.

### From a checkout

```sh
make install
```
````

````markdown
### Releasing

Releases are built by [GoReleaser](https://goreleaser.com) from
`.goreleaser.yaml`: static musl binaries for Linux x86_64 and aarch64,
`.tar.gz` archives, `.deb` packages, checksums, and the Homebrew formula pushed
to [gherlein/homebrew-tap](https://github.com/gherlein/homebrew-tap). There are
no macOS binaries, because linking for macOS needs Apple's SDK.

```sh
make prereqs      # installs missing tools: musl targets, cargo-zigbuild, zig, goreleaser
make snapshot     # builds everything into dist/ and publishes nothing
```

To release, set the new version in `Cargo.toml`, commit it on `main`, and run:

```sh
make release
```

`make release` is the whole release: it tags HEAD `vX.Y.Z` from `Cargo.toml`
(the version `<tool> --version` reports), pushes `main` and the tag, and
publishes. It refuses, changing nothing, unless the tree is clean, the branch
is `main`, and `main` is not behind `origin/main`; it also refuses when
`vX.Y.Z` already exists on another commit, which means the version was not
bumped. A tag already at HEAD is reused, so it can be run again after a failure
that happened before publishing. It uses `GITHUB_TOKEN` if set, otherwise `gh
auth token`, so a logged-in `gh` is enough (`HOMEBREW_TAP_TOKEN`, if set, is
used for the tap push only). `gh auth token` itself returns `GH_TOKEN` or
`GITHUB_TOKEN` when either is set in the shell, so a stale one there gives
`401 Bad credentials`: unset it and run again. If the GitHub release is created
but the formula push fails, do not run the release again; open a pull request
to the tap with `dist/homebrew/Formula/<package>.rb` instead.
````
