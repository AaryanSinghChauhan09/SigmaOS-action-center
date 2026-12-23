# SigmaOS-action-center Component Wiki

Scaffold stub Consolidated into SigmaOS-notifications (stub removal 2026-12-08)

## Component contract

- **Provides:** `sigmaos-action-center`
- **Maturity:** Implemented
- **Language:** rust

## Engineering principles

SigmaOS components follow fleet-wide rules: single responsibility,
fail-fast errors, secure defaults, SOLID/GRASP, DRY/KISS/YAGNI,
AAA + FIRST testing, SigmaOS identity only, GPL-3.0-or-later, and
`#![forbid(unsafe_code)]` outside kernel/driver modules.

## Development & verification

- Run the build/test/lint gates documented in `AGENTS.md` and `README.md`
  before committing (e.g. `cargo build`, `cargo test`,
  `cargo clippy -- -D warnings`, `cargo fmt --check` for Rust crates).
- Agents must read `.agents/skills/sigmaos-action-center-maintenance/SKILL.md` before changing code, tests, manifests, or docs.

## Debian-Track Readiness (Debian/Mint-style stability)

`sigmaos-action-center` provides desktop action-center tooling used by Debian-track desktop flows:

- [ ] Signed `.deb` publish into `trixie-sigmaos` via `SigmaOS-pkgs-deb/scripts/publish-deb.sh` (maintainer GPG key `SIGMAOS_DEB_SIGN_KEY` from CI secrets).
- [ ] Repo served over HTTPS at `SIGMAOS_DEB_REPO_URL`; referenced when building the Debian live image.
- [ ] Installed-system verification on clean trixie: `apt install sigmaos-action-center`; `piuparts` install/upgrade and `autopkgtest` smoke green in CI.
- [ ] action-center runs on Debian trixie with XDG Desktop Portal and AT-SPI2 support.

## Maintenance & R&D (Debian-like stability)

- Track Debian desktop-notifications/portal stable releases and backport safe action-center semantics compatible with SigmaOS identity.
- Maintain a compatibility matrix: every action-center feature vs. Debian desktop reference behavior, with exit-code fidelity notes.
- Regression watch: run action-center tests on every Debian point release in CI; record results in `wiki/Regression-matrix.md`.
- Research: reproducible notification-fixture output for deterministic desktop-setup testing.

## See Also

- [Home](Home.md)
- [SigmaOS connector](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet registry and hub

---

*This page summarizes registry metadata; implementation status is established from the component repository's source, CI, and release evidence.*
