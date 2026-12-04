<div align="center">

# Glasswater Cove · 琉璃海湾

**Steer a little fishing boat, read the water layers and the fish, and wait for one good net.**

Casual offline Canvas H5 fishing game · Regular browser + Xiaohongshu mini tool, two builds

[![Version](https://img.shields.io/badge/version-v0.4.1--pre-185FA5)](https://github.com/zhuxian518/glasswater-cove/releases/tag/v0.4.1)
[![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-lightgrey)](LICENSE)
[![Badges](https://img.shields.io/badge/collectible_badges-52-2E8B8B)]

English · [中文](README.md)

[Quick Start](#quick-start) · [Current Version](#current-version) · [Verify & Package](#verification--packaging) · [Project & Docs](#project--documentation)

</div>

**90 seconds at sea, one net at a time, 20 catchable species, 52 collectible badges** — no backend, no runtime network dependency.

## Table of Contents

- [Current Version](#current-version)
- [Quick Start](#quick-start)
- [Verification & Packaging](#verification--packaging)
- [Project & Documentation](#project--documentation)
- [Maintenance & Licensing](#maintenance--licensing)
- [License](#license)

## Current Version

**v0.4.1 · Playable preview.** Gameplay, visuals, audio, saves and container adaptation are implemented; the platform simulator, Android / iOS scan-to-play and the real SDK are still pending acceptance, and the GitHub Release is marked as a pre-release. No claim is made of passing Xiaohongshu review or full-device verification.

<p align="center">
  <img src="docs/previews/creatures-v0.4.png" width="340" alt="Actual in-game creature codex screen">
  <img src="docs/previews/ray-badge-v0.4.png" width="540" alt="Actual detail screen for the spotted-eagle-ray badge">
</p>
<p align="center"><em>Actual browser screenshots; codex and badge previews do not imply everything is unlocked.</em></p>

| Experience | Current content |
| --- | --- |
| Casting | Fisherman winds up, swings, the net spreads in the air, lands, sinks, traps fish, and is hauled back before scoring |
| Judgment & trade-offs | Hold to sink the net, release to close; six-slot capacity, small creatures take one slot, large ones two; the next cast waits until the net returns |
| Sea-floor ecology | 20 catchable species across fish, shrimp/crab, cephalopods and shellfish; 6 ornamental species |
| Variation per trip | Three sea-zone encounter sets, water-layer differences and a rare end-of-run opportunity; not every species appears every run |
| Scoring & collection | Base score, same-net quantity bonus, single-net and single-run records, codex, 52 wearable badges |
| Long-term goals | Three kinds of cross-run letters, last-60-runs logbook, result card |
| Visuals & audio | Hand-drawn cove backdrop, procedural creature animation, enamel-style badges, original synthesized music and SFX, independently switchable |
| Records & sharing | Manual/auto save, backup and restore, user-initiated sharing and feedback drafts, degrading with platform capability |

Implemented counts are governed by the config and the [current product spec](docs/CURRENT_PRODUCT.md). Early PRDs, art drafts and the 120-badge content library are kept as design background and are not a completion checklist.

## Quick Start

### Download and play

Download `glasswater-cove-v0.4.1-browser.zip` from [Releases v0.4.1](https://github.com/zhuxian518/glasswater-cove/releases/tag/v0.4.1), extract, and open `index.html`.

### Run from source

Development requires **Node.js 22+, npm, Git**.

```sh
git clone https://github.com/zhuxian518/glasswater-cove.git
cd glasswater-cove
npm ci
npm run build
npm run dev
```

Open <http://127.0.0.1:4188/>. The preview server reads `dist/`; after changing source you must rebuild — no automatic hot reload.

| Action | Mobile / tablet | Desktop |
| --- | --- | --- |
| Move boat | Hold left / right buttons | Arrow keys or A / D |
| Cast | Hold the cast button | Hold Space |
| Trap & reel | Release the cast button | Release Space |
| Pause | Tap pause | Tap pause |

Watch the school's direction first, cast ahead of the fish, then decide when to release based on the water layer. Empty nets and small catches are both possible outcomes; badges do not improve catch probability.

### Same-Wi-Fi playtest on a phone

After `npm run build`, run in PowerShell:

```powershell
$env:HOST = '0.0.0.0'
$env:PORT = '4189'
npm run dev
```

Connect the phone to the same Wi-Fi as the computer and open `http://<computer-Wi-Fi-IPv4>:4189/`. The computer and server must stay running, and the port must be allowed through the local firewall. `0.0.0.0` is the listen address, not a reachable URL; `127.0.0.1` only refers to the device itself.

## Verification & Packaging

```sh
npm test
npm run package
npm run package:minitool
```

| Output | Purpose |
| --- | --- |
| `dist/`, `琉璃海湾-v0.4.1.zip` | Offline play in a regular browser; extract and open `index.html` |
| `dist-minitool/`, `琉璃海湾-v0.4.1-小红书上传包.zip` | Xiaohongshu-container build with restricted browser capabilities removed |
| `docs/release/minitool-v0.4.1-audit.json` | Container-package files, sizes, hashes and check scope |

The source branch does not store dependencies or build directories. Direct-download ZIPs, the documents package and SHA-256 checksums are on [Releases](https://github.com/zhuxian518/glasswater-cove/releases). Release attachments use English filenames: `glasswater-cove-v0.4.1-browser.zip`, `glasswater-cove-v0.4.1-minitool.zip`, `glasswater-cove-v0.4.1-documents.zip` — browser, Xiaohongshu and documents respectively. The two game ZIPs serve different purposes; do not swap them. ZIP timestamps may make the whole-package hash differ on repack; the Release checksums are authoritative.

49 local automated tests cover simulation, scoring, single-net, capacity, codex, progression, old-save compatibility and the mocked SDK storage. The container package was checked on 2026-10-12 with the user-specified official `minitool-zip-builder` 1.7.0; both directory and ZIP passed. The 2026-10-20 repository archival verification is in the [release record](docs/release/v0.4.1.md). Before upload, still check the current upload-page rules and complete the platform simulator and Android/iOS real-device scan verification.

## Project & Documentation

```text
src/core/       fixed-step simulation, RNG, clock
src/systems/    collision, scoring, badges and letters
src/config/     creatures, badges and casting parameters
src/render/     cove, creatures, fisherman, net and badge drawing
src/input/      keyboard, multi-touch and cancel handling
src/audio/      synthesized music, SFX and ambience
src/platform/   local/native storage and compatibility
src/ui/         harbor, settings, logbook and other screens
public/assets/  runtime assets and retained scene drafts
tests/          Node automated tests
scripts/        build, static checks, packaging, preview and diagnostics
docs/           product, architecture, art, research, implementation and release records
.github/        Issue and PR templates
```

| Document | Content |
| --- | --- |
| [Current product spec](docs/CURRENT_PRODUCT.md) | Current rules, scoring, creatures, badges, features and boundaries |
| [Architecture](ARCHITECTURE.md) | Modules, state, data flow, builds and storage |
| [Full PRD](docs/02_产品需求文档_PRD.md) / [Development design](docs/03_开发设计文档_TDD.md) | Early complete design and technical plan; read alongside the current spec |
| [Full docs index](docs/README.md) | Research, design, implementation records and version priority |
| [Development guide](CONTRIBUTING.md) / [Project rules](AGENTS.md) | Environment, entry points, tests, commit conventions |
| [Release process](docs/release/RELEASING.md) / [v0.4.1 record](docs/release/v0.4.1.md) | Two builds, verification, archival and pending items |
| [Asset register](docs/assets-register.md) / [Third-party notices](THIRD_PARTY_NOTICES.md) | Generated assets, procedural drawing, dependencies and official tools |
| [Security & data](SECURITY.md) | Local storage, user-initiated sharing, issue reporting |
| [Changelog](CHANGELOG.md) | Version changes |
| [Product case](docs/product/README.md) | AI-assisted requirement trade-offs, metric plan and editable flowchart |

## Maintenance & Licensing

The repository is public for display and review. **Public visibility does not grant an open-source license**; the project currently reserves all rights, see [LICENSE](LICENSE). Third-party dependencies follow their own licenses. For redistribution, commercial use or asset reuse, contact the repository owner `zhuxian518`.

Questions and suggestions can be filed via [Issues](https://github.com/zhuxian518/glasswater-cove/issues). GitHub Actions is not enabled; workflows are stored as examples in the release docs directory, and no unexecuted CI badge is shown.

[Case index](docs/product/README.md): AI-assisted requirement trade-offs, metric plan and editable flowchart; the exercises are pending the owner's own completion — targets and empty tables do not represent results.

## License

All Rights Reserved. See [LICENSE](LICENSE).
