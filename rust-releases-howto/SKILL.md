---
name: rust-releases-howto
description: "Use when setting up, rehearsing or performing a release of a Rust command-line tool as static Linux binaries, Debian .deb packages and a Homebrew formula on GitHub Releases, optionally also crates.io. Triggers on - package a Rust release, ship a .deb of a Rust binary, cargo-zigbuild, musl static build, zig cross-compile, mimalloc musl, goreleaser builder rust, apt install from GitHub releases, brew install from my tap, brew trust, bump Cargo.toml version, cargo pkgid, workspace version, internal crates version, --version wrong, make release should tag and push, tag already exists on another commit, release half failed, 401 Bad credentials, GITHUB_TOKEN or HOMEBREW_TAP_TOKEN not set, formula not updated, cargo publish, crates.io, set up releases like my other Rust tools."
---

# Packaging and Releasing a Rust CLI

**`make release` is the whole release.** After the version bump is committed on the release branch (`main`), that one command:

1. checks it is safe to release
2. tags HEAD `vX.Y.Z` (from `Cargo.toml`)
3. pushes `main` and the tag
4. publishes, via GoReleaser:
   - a GitHub release with one `.tar.gz` per platform
   - `.deb` packages for Linux amd64 and arm64
   - `checksums.txt`
   - a Homebrew formula pushed to `gherlein/homebrew-tap`

Nobody tags or pushes a release by hand. If a project's `make release` does less, replace it with the one in `templates/Makefile`; don't work around it with manual `git tag` / `git push`.

Everything needed is in `templates/`:

| File | Becomes | Contents |
|---|---|---|
| `Makefile` | `Makefile` | Complete Makefile: build/test/check/install plus the `RELEASE`-marked release targets |
| `goreleaser-rust.yaml` | `.goreleaser.yaml` | `builder: rust` + zigbuild musl builds, archives, nfpms (.deb), brews |
| `cargo-snippets.md` | edits to `Cargo.toml`, `src/main.rs`, `tests/` | Single-crate and workspace layouts, version bump, `--version`, version test, mimalloc, musl-hostile deps |
| `rust-toolchain.toml` | `rust-toolchain.toml` | Pinned compiler |
| `gitignore` | `.gitignore` (merge) | `/target`, `/dist/`, `*.deb`, secrets |
| `readme-sections.md` | README sections | Install (apt, brew, cargo, checkout) and Releasing |

Placeholders: `<crate>` Cargo package name, `<tool>` binary name, `<package>` .deb package and brew formula name, `<owner>/<repo>` GitHub repository. Replace all of them; `grep -rn '<crate>\|<tool>\|<package>\|<owner>\|<repo>'` must find nothing afterward.

## How the pieces fit

```mermaid
flowchart LR
    C[Cargo.toml version] -->|cargo pkgid| M[Makefile TOOL_VERSION]
    C -->|CARGO_PKG_VERSION| B["tool --version"]
    M -->|make snapshot: TOOL_VERSION env| G[goreleaser --snapshot -> dist/]
    M -->|make release: tag vX.Y.Z| T[git tag + push]
    T --> R[goreleaser release]
    R -->|cargo zigbuild, musl x86_64 + aarch64| A[tar.gz + .deb + checksums on GitHub release]
    R -->|HOMEBREW_TAP_TOKEN| H[gherlein/homebrew-tap Formula/package.rb]
```

| Tool | Why | Provided by `make prereqs` |
|---|---|---|
| rustup + cargo | Toolchain; adds the musl targets | Checked only (install from rustup.rs) |
| `cargo-zigbuild` | Cross-links static musl binaries for x86_64 and aarch64 from one host, no cross gcc | `cargo install --locked cargo-zigbuild` |
| zig | The C compiler/linker cargo-zigbuild drives | `pip install --user ziglang` |
| python3 | Hosts the zig install | Checked only |
| go | Only to install goreleaser | Checked only (install from go.dev) |
| goreleaser, pinned (>= v2.5 for `builder: rust`) | Builds, packages, publishes | `go install ...@$(GORELEASER_VERSION)` |
| gh, logged in | Supplies the GitHub token | Checked by `make release` |

## What a release must give the user

| Artifact | Name | Installed by |
|---|---|---|
| Tarball per arch (binary, README, licenses) | `<tool>_<ver>_linux_<arch>.tar.gz` | Manual download |
| Debian package, amd64 + arm64 | `<package>_<ver>_linux_<arch>.deb` | README one-step `apt install` block |
| Homebrew formula | `Formula/<package>.rb` in `gherlein/homebrew-tap` | `brew tap` + `brew trust` + `brew install` |
| `checksums.txt` | fixed | Verification |
| crates.io crate (optional) | `<crate>` | `cargo install --locked <crate>` |

**Linux only.** Linking for macOS needs Apple's SDK, which a Linux release host does not have, so releases ship no macOS binaries; the README sends macOS users to `cargo install`. The template's `make macos` target cross-builds when `SDKROOT` points at a macOS SDK, but it is not part of the release. The binaries are static musl, so one `.deb` per architecture installs on every Debian/Ubuntu release, and the brew formula works on Linuxbrew.

## The version: Cargo.toml, reported by the binary, checked against the tag

- `Cargo.toml` `version` is the single source. Never hard-code or stamp the version anywhere else.
- **`--version`** comes from `CARGO_PKG_VERSION`: clap's `#[command(version)]` prints `<tool> X.Y.Z`. See `cargo-snippets.md` for clap, no-clap, and a test asserting it. The formula `test` block and the verification steps run `<tool> --version`.
- **Makefile:** `TOOL_VERSION = $(shell cargo pkgid -p <crate> | sed 's/.*[#@]//')`. The sed handles both pkgid forms (`path#X.Y.Z`, `path#name@X.Y.Z`). It is `=`, not `:=`, so cargo runs only for targets that use it.
- **Workspaces:** the version lives in `[workspace.package] version`; members use `version.workspace = true`. Internal crates in `[workspace.dependencies]` carry `path` *and* `version` (crates.io needs the version), and each must be bumped in step. `cargo-snippets.md` has the bump procedure.
- **Cargo.lock:** commit it (it is a binary). Releases and `cargo install --locked` build from it. A bump changes it, so commit it with the bump.
- **Snapshots:** `make snapshot` passes `TOOL_VERSION` in the environment because a snapshot otherwise takes the nearest git tag, which may not be a version; a Debian version must start with a digit.
- **Tag check:** `make release` tags `v$(TOOL_VERSION)` and refuses when that tag exists, locally or on origin, on a different commit, which means the version was not bumped.
- **Picking the version:** minor (`0.3.0`) for features or packaging changes, patch (`0.3.1`) for fixes only; ask the user when unclear. Check `git ls-remote --tags origin` first. Never move or delete a published tag.

## Setting up a project

Ask first, only what the code can't answer:
- **Repo public?** A private repo returns 404 for release downloads, so neither apt nor brew can install. Say so and stop if it is private and must stay that way.
- **Package and formula name:** `brew search <name>` and `apt-cache policy <name>` must find nothing. For a short or common binary name use a descriptive package name (the binary keeps its short name). Renaming later breaks every install, so settle it now.
- **License:** if there are no LICENSE files, drop them from `archives.files` and `nfpms.contents`, leave `license` out of nfpms, set `license: ""` in brews, and say so in the report.
- **crates.io?** Only if the user wants it. `cargo publish` is permanent (yank only hides a version), and the crate name must be free (`cargo search <crate>`).
- **Release branch:** `main` unless the repo uses another; set `RELEASE_BRANCH`.

Then:

1. **Cargo.toml:** fill in `description`, `license`, `repository`, `readme` (needed for crates.io and good practice anyway). Workspace: version in `[workspace.package]`. See `cargo-snippets.md`.
2. **`--version`:** wire it from `CARGO_PKG_VERSION` and add `tests/version.rs` from `cargo-snippets.md`.
3. **Static build health:**
   - Replace dependencies that link system C libraries (OpenSSL, libgit2, SQLite) with rustls/vendored/bundled features; table in `cargo-snippets.md`.
   - Add mimalloc for musl if the tool is allocation-heavy or the musl build benchmarks slower than glibc; ask when unsure.
4. **`rust-toolchain.toml`:** copy the template and set `channel` to the current stable (`rustc --version`). `rustup target add` then applies to the pinned toolchain.
5. **`.goreleaser.yaml`:** copy `templates/goreleaser-rust.yaml`, fill in every placeholder, the maintainer, descriptions, license and Debian `section` (`utils`, `devel`, `editors`, `net`, `admin`...). If the binary is a workspace member rather than the root package, `--package=<crate>` already selects it. Run `goreleaser check` once the repo has an `origin` remote (without one it fails with `no remote configured`). Exit code 2 with only the `brews` deprecation warning is expected and accepted (see Troubleshooting); any other error is real.
6. **Makefile:**
   - No Makefile: copy `templates/Makefile` whole.
   - Existing Makefile: keep its build/test targets and the user's conventions; merge every `RELEASE`-marked target and variable, add `rm -rf dist` to `clean`, and add the new targets to `.PHONY` and the help output. Required targets are `build`, `test`, `run-tests`, `clean`, with `help` as default.
7. **`.gitignore`:** merge `templates/gitignore`. `/dist/` and `*.deb` are essential: users download the `.deb` into the checkout, and goreleaser refuses a dirty tree.
8. **README:** add the Install and Releasing sections from `templates/readme-sections.md`. Drop the crates.io line if not published; name only platforms actually tested.
9. **Tap:** `gh api repos/gherlein/homebrew-tap --jq .permissions.push` must print `true` for the logged-in gh account. GoReleaser creates `Formula/<package>.rb` on the first release. A snapshot cannot test the tap or token path; only a real release does.
10. **Rehearse** (nothing is published):
    ```sh
    make check
    make static                       # musl link problems show up here
    make snapshot
    ls dist/*.deb dist/*.tar.gz dist/homebrew/Formula/<package>.rb
    dpkg-deb -c dist/<package>_*_linux_amd64.deb      # /usr/bin/<tool>, /usr/share/doc/<package>/README.md
    d=$(mktemp -d) && dpkg-deb -x dist/<package>_*_linux_amd64.deb "$d"
    file "$d/usr/bin/<tool>"          # "statically linked" (or "static-pie linked")
    "$d/usr/bin/<tool>" --version     # <tool> X.Y.Z
    ```
    Read `dist/homebrew/Formula/<package>.rb`: `depends_on :linux`, one url + sha256 block per arch, and a `test` block running `--version`. In a snapshot the version is `X.Y.Z-SNAPSHOT-<commit>` and the URLs use the nearest git tag (`v0.0.0` when there is none), and are empty (`github.com///`) with no `origin` remote. Correct `vX.Y.Z` URLs appear only in a real release, so check them under Verifying a release.
11. **Commit** the setup (Makefile, `.goreleaser.yaml`, Cargo files, `Cargo.lock`, `.gitignore`, README, toolchain file), after reading `git status`.

## Doing a release

```sh
# 1. bump the version in Cargo.toml (workspace: also internal crate versions)
make check && make snapshot           # 2. rehearse on the bumped tree
git add -A && git status              # 3. Cargo.toml(s) + Cargo.lock only
git commit -m "chore: release X.Y.Z"
make release                          # 4. tags vX.Y.Z, pushes main + tag, publishes
make publish-dry-run && make publish  # 5. only if the crate is on crates.io
```

`make release` refuses, changing nothing, when the tree is not clean, the branch is not `main`, `main` is behind `origin/main`, or `vX.Y.Z` exists on another commit. A tag already at HEAD is reused, so it can be rerun after a failure that happened before publishing. Only that one tag is checked (via `git ls-remote`), so an unrelated stale local tag can't block it.

- **Agents don't push or publish.** `make release` pushes and `make publish` uploads permanently; pushes are blocked for agents by a hook. Prepare and commit the bump, then give the user the command, for example `! make -C <repo-path> release`. Running it through make to get past the hook is a bypass; never do it.
- **Tokens:** `make release` uses `GITHUB_TOKEN` if set, otherwise `gh auth token`; `HOMEBREW_TAP_TOKEN` defaults to the same. A logged-in `gh` with `repo` scope (write to the project repo and to `gherlein/homebrew-tap`) is all it needs. The crates.io token lives in `~/.cargo/credentials.toml` via `cargo login`. The `gh` token has `repo` scope on the whole account, so it can write to every repository the user can; a fine-grained `HOMEBREW_TAP_TOKEN` limited to the tap is the tighter option when the user wants one. Never tell the user to paste a token into the chat or into an `export` line; if one appears in the conversation, tell them at once to revoke it.

## When a release fails midway

`make release` pushes the tag before GoReleaser builds, so a failure leaves `vX.Y.Z` on origin. Find where it stopped: `gh release view vX.Y.Z -R <owner>/<repo>` (not found, draft, or published).

| State | Action |
|---|---|
| Failed before anything was published (transient error: network, token, runner) and no code change is needed | Fix the cause and rerun `make release`; a tag already at HEAD is reused. |
| Failed before anything was published and a **code or config fix is needed** | The fix commit moves HEAD, so `make release` refuses (`tag ... already exists on origin on another commit`). With no GitHub release (not even a draft) the tag is unpublished work: tell the user, and on their go-ahead they run `git push origin :refs/tags/vX.Y.Z && git tag -d vX.Y.Z`, then `make release`. If unsure, bump the version instead; skipping a version number costs nothing. |
| GitHub release exists (draft or published) | Never move or delete the tag. Bump the version and release again; delete a leftover draft in the GitHub UI or with `gh release delete vX.Y.Z`, asked first. |
| Release published, tap push failed | Do not rerun. Open a pull request to the tap with `dist/homebrew/Formula/<package>.rb` after checking its sha256s against `checksums.txt`. |
| Published to crates.io | Permanent. Yank (`cargo yank --version X.Y.Z <crate>`) hides it from new resolution; fix forward with a new version. |

Deleting a tag, a release or a crates.io version is the user's call and the user's command, as with any push.

## Verifying a release

Report a step as working only once you've seen it work.

```sh
gh release view vX.Y.Z -R <owner>/<repo> --json isDraft,isPrerelease,assets -q '.isDraft, .isPrerelease, .assets[].name'
# false, false, 2 tarballs, 2 .debs, checksums.txt
gh api repos/gherlein/homebrew-tap/contents/Formula/<package>.rb -q .content | base64 -d | grep -E 'version|url'
d=$(mktemp -d) && cd "$d" && <the README .deb download lines without the sudo line> && dpkg-deb -x *.deb x && x/usr/bin/<tool> --version
```

If published to crates.io: `cargo search <crate>` shows `X.Y.Z`. Give the user the `sudo apt install` and `brew install` steps to run themselves.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `could not find zig` / `ziglang` import fails | `make prereqs` not run, or pip installed for a different `python3`. Rerun `make prereqs`. |
| `can't find crate for core` / `std` for a musl target | Target added to a different toolchain than `rust-toolchain.toml` pins. Run `make prereqs` from the repo root. |
| musl link fails on `-lssl`, `openssl-sys`, `libgit2`, `sqlite3` | A dependency links a system C library. Switch it to rustls/vendored/bundled (`cargo-snippets.md`). `cargo tree -i openssl-sys` finds who pulls it in. |
| `unknown builder: rust` | goreleaser older than v2.5. Remove it, rerun `make prereqs` (pinned version). |
| goreleaser installed but `make` can't find it | `$(go env GOPATH)/bin` not on `PATH`. Add it. |
| `TOOL_VERSION` empty, tag `v` | Wrong `-p <crate>` name, or not run from the workspace root. `cargo pkgid -p <crate>` must print a version. |
| Snapshot `.deb` version not `X.Y.Z-SNAPSHOT-...` | `snapshot.version_template` isn't `{{ .Env.TOOL_VERSION }}...`, or `make snapshot` didn't pass it. |
| Snapshot version ends `-SNAPSHOT-none`, `previous=<unknown>` | The repo has no commits or no `origin` remote. Harmless in a snapshot; a real release needs both. |
| `tag vX.Y.Z already exists ... bump the version` | Version not bumped since the last release. Bump, commit, rerun. |
| `working tree is not clean` / `git is in a dirty state` | Uncommitted `Cargo.lock`, or `dist/` / a `.deb` not gitignored. |
| `HEAD is behind origin/main` / `releases are made from main` | Pull or switch, then rerun. Nothing was tagged or pushed. |
| `401 Bad credentials` on `POST .../releases` | A stale `GITHUB_TOKEN`/`GH_TOKEN` is exported; `gh auth token` returns it before the keyring. Check `.envrc` files; `unset GITHUB_TOKEN GH_TOKEN`; `gh auth status` should say `(keyring)`. |
| Release created, then tap push fails `401`/`403`/`404` | Bad `HOMEBREW_TAP_TOKEN`, or no push access to the tap. Don't rerun the release. Check every sha256 in `dist/homebrew/Formula/<package>.rb` against `checksums.txt`, then open a pull request to the tap with that file. |
| Release URL shows `untagged-...` mid-run | Normal: GoReleaser creates a draft, uploads, then publishes. |
| `cargo publish`: `no matching package named <internal-crate>` | Internal crates need a `version` next to `path` and must be published first; `cargo publish --workspace` orders them. |
| `cargo publish`: `crate <crate>@X.Y.Z already exists` | Already published; versions can't be replaced. Bump. |
| `brew install` loads an old formula | The formula must be in `directory: Formula`; a root-level copy is shadowed by a stale `Formula/` one. |
| `brew install` refuses the tap | `brew trust gherlein/tap` is required after `brew tap`; the README must include it. |
| `goreleaser check` exits 2 with a `brews` deprecation | Expected: `brews` is deprecated for `homebrew_casks`, which are macOS-only. Keep `brews`, with the YAML comment saying why. Exit 1 with `no remote configured` means add `origin` first. |
| `no such option: --break-system-packages` during `make prereqs` | pip older than 23.0.1 (Ubuntu 22.04 ships 22.0.2). The template falls back to a plain `--user` install; if pip still refuses, install `ziglang` in a venv or with `pipx` and put it on `PATH`. |
| Packaged docs mode 0664 / lintian complains | Set `file_info: {mode: 0644}` on every `contents` entry. |
| `apt install <file>.deb` says the package isn't found | Use `./<file>.deb` (a path). |
| apt prints `Download is performed unsandboxed as root` | Harmless: apt's `_apt` user can't read a file in your home. Download to `/tmp` to avoid it. |
| README one-step install fetches an old version | `releases/latest` skips drafts and prereleases; publish the release as a normal one. |
| `--version` shows an old version after installing | Several copies on `PATH` (brew, `~/.cargo/bin`, `~/.local/bin`, `/usr/bin`). `type -a <tool>`, remove extras, `hash -r`. |

## Out of scope

The `.deb` files and tarballs are unsigned (no GPG or cosign) beyond `checksums.txt`, there is no apt repository, and nothing here runs in CI. Say so if the user asks for those; they are additions to this setup, not part of it.

## Common mistakes

- Tagging or pushing by hand instead of `make release`; an agent running `make release` or `make publish` itself.
- Bumping `[workspace.package] version` but not the internal crate versions; or sed-replacing a third-party dependency that shared the old version.
- Not committing `Cargo.lock` with the bump.
- Unpinned goreleaser (`@latest`) or an unpinned Rust toolchain.
- Hard-coding the version string in `main.rs` instead of `CARGO_PKG_VERSION`.
- Skipping `make static` and finding an OpenSSL link failure mid-release.
- Claiming macOS support, or any platform never tested.
- Exporting tokens in docs or Makefiles; making `HOMEBREW_TAP_TOKEN` mandatory.
- Leaving `brew trust`, or the `./` in `apt install ./<file>.deb`, out of the README.
- Forgetting `/dist/` and `*.deb` in `.gitignore`; `git add -A` without reading `git status`.
- Running `cargo build` / `cargo test` directly instead of the Makefile targets.
