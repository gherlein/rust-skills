> **Archived.** These skills now live in [`rust/`](https://github.com/gherlein/skills/tree/main/rust) in [gherlein/skills](https://github.com/gherlein/skills).

# rust-skills

Rust toolchain skills: day-to-day development and releases.

Part of a set split out of [gherlein-bare-skills](https://github.com/gherlein/gherlein-bare-skills). Sibling repos: go-skills, rust-skills, quality-skills, workflow-skills, repo-skills, design-skills, automation-skills.

Disclaimer: This works for me -- that's the entire guarantee. Built with AI in the loop. Use at your own risk, fork freely.

## Skills

| Skill | Description |
|---|---|
| `rust-dev-tooling` | Use when doing day-to-day Rust development - checking, formatting, linting with clippy, testing (one test, nextest, doc tests, coverage), reading docs, inspecting and auditing dependencies, pinning the toolchain and MSRV, features and workspaces, debugging, benchmarking and profiling, fuzzing, miri for unsafe code, and wiring rust-analyzer into an editor. |
| `rust-releases-howto` | Use when setting up, rehearsing or performing a release of a Rust command-line tool as static Linux binaries, Debian .deb packages and a Homebrew formula on GitHub Releases, optionally also crates.io. |

## Install

Each skill is a folder with a `SKILL.md`. Copy a folder into your agent's skills directory (e.g. `~/.claude/skills`), or add this repo as a store for [sm](https://github.com/gherlein/sm) and run `sm sync`.

Some skills refer to skills in the sibling repos by name; they work best installed together. Read a skill before installing it -- several assume a Makefile in every project and Debian/Ubuntu.

## Credits

Original works by Greg Herlein. `rust-dev-tooling` mirrors the structure of the Go tooling skills, which follow Alex Edwards' [An Overview of Go's Tooling: Version 2](https://www.alexedwards.net/blog/an-overview-of-go-tooling-v2).

## License

MIT unless a skill's folder states otherwise. See [LICENSE](LICENSE).
