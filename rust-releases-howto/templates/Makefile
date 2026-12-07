# Makefile for a Rust command-line tool released with GoReleaser.
#
# Replace <crate> with the binary crate's Cargo package name and <tool> with
# its binary name (often the same). For a new project use this file whole.
# For a project that already has a Makefile, keep its own build/test targets
# and merge in everything marked RELEASE below, plus the variables they use;
# add `rm -rf dist` to its clean target and the new targets to .PHONY and help.

.DEFAULT_GOAL := help

TEST_ARGS ?=
PREFIX ?= /usr/local
BINDIR ?= $(PREFIX)/bin
USER_PREFIX ?= $(HOME)/.local

# RELEASE: static Linux targets built by cargo-zigbuild.
MUSL_TARGETS := x86_64-unknown-linux-musl aarch64-unknown-linux-musl
# Optional macOS cross-builds (target `macos`); not part of a release.
MACOS_TARGETS := x86_64-apple-darwin aarch64-apple-darwin
# RELEASE: goreleaser is pinned so every release is built the same way; its
# Rust builder needs v2.5 or later.
GORELEASER_VERSION := v2.18.3
# RELEASE: releases are tagged and pushed from this branch only.
RELEASE_BRANCH := main
# RELEASE: Cargo.toml is the single source of truth for the version: the
# binary reports it (CARGO_PKG_VERSION) and the release tag is made from it.
# The sed accepts both pkgid forms (path#X.Y.Z and path#name@X.Y.Z).
# Recursive (=), so cargo runs only for the targets that use it.
TOOL_VERSION = $(shell cargo pkgid -p <crate> | sed 's/.*[#@]//')

.PHONY: help prereqs build install install-user uninstall test run-tests check fmt static snapshot deb release macos clean publish-dry-run publish

help:
	@echo "Targets:"
	@echo "  prereqs          Install missing release tools (musl targets, cargo-zigbuild, zig, goreleaser)"
	@echo "  build            Release build of <tool>, copied to bin/<tool>"
	@echo "  install          Build and copy <tool> to BINDIR (PREFIX/bin, default /usr/local/bin); sudo if not writable"
	@echo "  install-user     Build and copy <tool> to ~/.local/bin"
	@echo "  uninstall        Remove <tool> from BINDIR (pass the same PREFIX used to install)"
	@echo "  test             Run all workspace tests (TEST_ARGS to filter)"
	@echo "  run-tests        Run all tests"
	@echo "  check            fmt check + clippy -D warnings + run-tests"
	@echo "  fmt              Format all code"
	@echo "  static           Static musl builds for x86_64 and aarch64"
	@echo "  snapshot         Local GoReleaser run into dist/: tarballs, .debs, formula; publishes nothing"
	@echo "  deb              .deb packages (amd64, arm64) in dist/, via snapshot"
	@echo "  release          Tag HEAD vX.Y.Z (Cargo.toml), push $(RELEASE_BRANCH) + tag, publish release, .debs, Homebrew formula"
	@echo "  macos            macOS builds (x86_64, arm64); needs SDKROOT set to a macOS SDK"
	@echo "  clean            Remove build artifacts"
	@echo "  publish-dry-run  Validate packaging of all crates for crates.io"
	@echo "  publish          Publish all crates to crates.io in dependency order"

# RELEASE: installs only what is missing. rustup, python3 and go are base
# toolchains that need a system-level choice (rustup.rs, the distribution's
# python3, go.dev), so they are checked, not installed. zig is the cross C
# toolchain, installed as a Python module; --break-system-packages keeps it a
# user-space install on externally-managed interpreters (no sudo, no system
# packages touched); pip older than 23.0.1 does not know that flag, so the
# install is retried without it. go is needed only to install goreleaser.
prereqs:
	@for tool in rustup cargo python3 go; do \
		command -v $$tool >/dev/null || { echo "$$tool is required and not installed"; exit 1; }; \
	done
	rustup target add $(MUSL_TARGETS)
	@command -v cargo-zigbuild >/dev/null || { \
		echo cargo install --locked cargo-zigbuild; \
		cargo install --locked cargo-zigbuild; \
	}
	@python3 -c 'import ziglang' 2>/dev/null || { \
		echo python3 -m pip install --user --break-system-packages ziglang; \
		python3 -m pip install --user --break-system-packages ziglang || { \
			echo "retrying without --break-system-packages (pip older than 23.0.1)"; \
			python3 -m pip install --user ziglang; \
		}; \
	}
	@command -v goreleaser >/dev/null || { \
		echo go install github.com/goreleaser/goreleaser/v2@$(GORELEASER_VERSION); \
		go install github.com/goreleaser/goreleaser/v2@$(GORELEASER_VERSION) || exit 1; \
		gobin=$$(go env GOBIN); gobin=$${gobin:-$$(go env GOPATH)/bin}; \
		command -v goreleaser >/dev/null || { echo "goreleaser installed to $$gobin, which is not on PATH"; exit 1; }; \
	}

# Warnings fail the release build too, as clippy -D warnings fails check.
build:
	RUSTFLAGS="$${RUSTFLAGS:+$$RUSTFLAGS }-Dwarnings" cargo build --release -p <crate>
	mkdir -p bin
	cp target/release/<tool> bin/<tool>

# Only the copy runs under sudo, so target/ and bin/ stay owned by the user
# (`sudo make install` would run cargo as root). sudo is used only when
# BINDIR is not writable, so a per-user PREFIX never prompts.
install: build
	@if install -d "$(BINDIR)" 2>/dev/null && [ -w "$(BINDIR)" ]; then \
		echo install -m 0755 bin/<tool> "$(BINDIR)/<tool>"; \
		install -m 0755 bin/<tool> "$(BINDIR)/<tool>"; \
	else \
		echo sudo install -D -m 0755 bin/<tool> "$(BINDIR)/<tool>"; \
		sudo install -D -m 0755 bin/<tool> "$(BINDIR)/<tool>"; \
	fi

install-user:
	$(MAKE) install PREFIX=$(USER_PREFIX)

uninstall:
	@if [ -w "$(BINDIR)" ]; then \
		echo rm -f "$(BINDIR)/<tool>"; \
		rm -f "$(BINDIR)/<tool>"; \
	else \
		echo sudo rm -f "$(BINDIR)/<tool>"; \
		sudo rm -f "$(BINDIR)/<tool>"; \
	fi

test:
	cargo test $(if $(TEST_ARGS),$(TEST_ARGS),--workspace)

run-tests: test

check:
	cargo fmt --all -- --check
	cargo clippy --workspace --all-targets -- -D warnings
	$(MAKE) run-tests

fmt:
	cargo fmt --all

# RELEASE: the two static musl binaries without GoReleaser, to find musl
# link problems fast or to copy a binary to a host by hand.
static: prereqs
	for target in $(MUSL_TARGETS); do \
		echo cargo zigbuild --release -p <crate> --target $$target; \
		cargo zigbuild --release -p <crate> --target $$target || exit 1; \
		ls -l target/$$target/release/<tool>; \
	done

# RELEASE: everything a release would publish, built into dist/ from the
# working tree (.goreleaser.yaml). A snapshot takes no version from git, so
# the Cargo.toml version is passed in.
snapshot: prereqs
	TOOL_VERSION=$(TOOL_VERSION) goreleaser release --snapshot --clean

deb: snapshot
	ls -l dist/*.deb

# RELEASE: the whole release from a clean, up-to-date $(RELEASE_BRANCH)
# checkout: tags HEAD v<Cargo.toml version> (reusing that tag only if it
# already points at HEAD), pushes the branch and the tag, then publishes with
# goreleaser. Only that tag is checked, locally and on origin; other tags are
# not fetched, so an old tag that differs locally cannot block a release. The
# version is not bumped here: set it in Cargo.toml, commit, then run this.
# The token publishes the release and pushes the formula to
# gherlein/homebrew-tap. It comes from GITHUB_TOKEN if set, else from gh auth
# token, so a logged-in gh is all a release needs; HOMEBREW_TAP_TOKEN
# overrides it for the tap push only. The token lines are silent (@) so it
# never reaches make's output.
release: prereqs
	@test -z "$$(git status --porcelain)" || { echo "working tree is not clean: commit or stash first"; exit 1; }
	@test "$$(git rev-parse --abbrev-ref HEAD)" = "$(RELEASE_BRANCH)" || { echo "releases are made from $(RELEASE_BRANCH); switch to it first"; exit 1; }
	git fetch origin $(RELEASE_BRANCH)
	@git merge-base --is-ancestor origin/$(RELEASE_BRANCH) HEAD || { echo "HEAD is behind origin/$(RELEASE_BRANCH): pull first"; exit 1; }
	@tag=v$(TOOL_VERSION); head=$$(git rev-parse HEAD); \
	remote=$$(git ls-remote origin "refs/tags/$$tag" "refs/tags/$$tag^{}" | tail -n 1 | cut -f 1); \
	test -z "$$remote" || test "$$remote" = "$$head" || { \
		echo "tag $$tag already exists on origin on another commit: bump the version in Cargo.toml"; exit 1; \
	}; \
	if git rev-parse --quiet --verify "refs/tags/$$tag" >/dev/null; then \
		test "$$(git rev-list -n 1 "$$tag")" = "$$head" || { \
			echo "tag $$tag already exists on another commit: bump the version in Cargo.toml"; exit 1; \
		}; \
		echo "tag $$tag already points at HEAD"; \
	else \
		echo git tag -a "$$tag" -m "<tool> $(TOOL_VERSION)"; \
		git tag -a "$$tag" -m "<tool> $(TOOL_VERSION)"; \
	fi
	git push origin $(RELEASE_BRANCH) v$(TOOL_VERSION)
	@token="$${GITHUB_TOKEN:-$$(gh auth token)}"; \
	test -n "$$token" || { echo 'no GitHub token: run gh auth login, or set GITHUB_TOKEN'; exit 1; }; \
	echo goreleaser release --clean; \
	GITHUB_TOKEN="$$token" HOMEBREW_TAP_TOKEN="$${HOMEBREW_TAP_TOKEN:-$$token}" goreleaser release --clean

# Cross-builds for macOS with zig. Linking needs Apple's frameworks, so
# SDKROOT must point at a macOS SDK (on a Mac, `xcrun --show-sdk-path`).
macos: prereqs
	@test -n "$(SDKROOT)" || { echo "SDKROOT must name a macOS SDK"; exit 1; }
	rustup target add $(MACOS_TARGETS)
	for target in $(MACOS_TARGETS); do \
		echo cargo zigbuild --release -p <crate> --target $$target; \
		cargo zigbuild --release -p <crate> --target $$target || exit 1; \
	done

clean:
	cargo clean
	rm -rf bin dist

# crates.io, separate from `make release`: only when the crate is published
# there. The token lives in ~/.cargo/credentials.toml (cargo login), never in
# the repo. --workspace publishes a workspace's crates in dependency order.
publish-dry-run:
	cargo publish --workspace --dry-run --allow-dirty

publish:
	cargo publish --workspace
