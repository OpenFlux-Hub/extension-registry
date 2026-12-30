# OpenFlux Official Extension Registry

Official SDK v1 extension index for **OpenFlux-Hub**.

## Indexed Extensions

| # | Extension ID | Type | Version | Package Size | SHA-256 Prefix |
| --- | --- | --- | --- | --- | --- |
| 1 | `sparklink-keyboard` | `device` | `1.0.0` | 12 KB | `ce5cd787e54e...` |
| 2 | `mchose-keyboard` | `device` | `1.0.1` | 196 KB | `9dd5cda40607...` |
| 3 | `mchose-mouse` | `device` | `1.0.0` | 78 KB | `ed3373e2c4b8...` |
| 4 | `via-keyboard` | `device` | `0.4.0` | 59 KB | `f4b8be450af2...` |
| 5 | `zmk-keyboard` | `device` | `0.3.0` | 35 KB | `3b45141355b6...` |
| 6 | `feat-auto-switch` | `feature` | `1.0.0` | 4 KB | `6267fef658f4...` |
| 7 | `feat-gif-lighting` | `feature` | `1.0.0` | 52 KB | `a34f87bf9135...` |
| 8 | `feat-rgb-sync` | `feature` | `1.0.0` | 2 KB | `ccefd683e2cc...` |

## Policy

- Binary `.afext` packages are distributed via GitHub Releases (`https://github.com/OpenFlux-Hub/extension-registry/releases/latest/download`), not committed to git history.
- Every package indexed in `registry.json` must pass all 6 `verify-ext.mjs` compliance gates prior to release.
- Production releases are signed with Ed25519 via CI secret `AFEXT_PRIVATE_KEY_PEM` (never stored in repository files).
