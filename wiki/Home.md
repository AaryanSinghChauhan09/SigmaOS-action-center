# SigmaOS-action-center

Scaffold stub Consolidated into SigmaOS-notifications (stub removal 2026-12-08).

## Overview

`SigmaOS-action-center` — Scaffold stub Consolidated into SigmaOS-notifications (stub removal 2026-12-08). It follows the fleet-wide
engineering principles: single responsibility, fail-fast errors, secure
defaults, AAA-tested code, and SigmaOS identity only.

## Component Contract

See `COMPONENT.toml` for the machine-readable contract (`provides`,
`depends_on`, maturity). See `AGENTS.md` for agent/contributor rules.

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

- [SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) — fleet connector and registry
