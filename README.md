<div align="center">

<img src="https://github.com/opa334/Dopamine/assets/52459150/ed04dd3e-d879-456d-9aa3-d4ed44819c7e" width="88" alt="Dopamine icon" />

# Dopamine 17X

### The next chapter of iOS 17 experimentation.

[![Platform](https://img.shields.io/badge/platform-iOS%2017-blue)](#compatibility)
[![Architecture](https://img.shields.io/badge/architecture-arm64e-informational)](#compatibility)
[![Status](https://img.shields.io/badge/status-experimental-orange)](#project-status)
[![Base](https://img.shields.io/badge/based%20on-Dopamine-purple)](https://github.com/opa334/Dopamine)

</div>

Dopamine 17X is an experimental research fork of [Dopamine](https://github.com/opa334/Dopamine), focused on studying compatibility and system behavior across iOS 17 on arm64e devices.

The project aims to document version-specific changes, evaluate which parts of the upstream codebase can be reused, and explore a maintainable rootless-oriented architecture.

> [!WARNING]
> **Dopamine 17X is a work in progress.** The iOS 17.0–17.7 range is the project's research target, not a statement of working jailbreak compatibility. No support should be assumed until a version and device combination has been independently tested and documented.

## Project status

| Area | Status |
| --- | --- |
| Upstream codebase review | Planned |
| iOS 17 version compatibility audit | Planned |
| arm64e device testing | Planned |
| Rootless environment evaluation | Planned |
| RootHide compatibility evaluation | Planned |
| Experimental builds | Not available |

## Compatibility

**Research target:** iOS 17.0–17.7 on arm64e devices.

There is currently no confirmed compatibility matrix. Results will be added here only after reproducible testing on the corresponding iOS version and device.

## Research areas

- **iOS version analysis** — document relevant differences across iOS 17 releases.
- **Platform security architecture** — study public documentation and high-level design of SPTM, TXM, PPL, and Pointer Authentication.
- **Upstream components** — identify reusable parts of Dopamine and keep changes isolated where possible.
- **Rootless environment** — evaluate rootless layout and package ecosystem compatibility.
- **Device compatibility** — maintain a test matrix with exact device models, builds, and observed results.

This repository is for research, documentation, and compatibility work. It does not provide instructions for exploiting devices or bypassing platform security protections.

## Documentation

Technical notes and research documents are indexed here so they are easy to find without browsing the repository manually.

| Document | Description | Status |
| --- | --- | --- |
| [SPTM](Documentation/SPTM.md) | Secure Page Table Monitor: architecture, relationship with TXM and PPL, and relevance to the project's A15 reference device. | Available |
| [TXM](Documentation/TXM.md) | Trusted Execution Monitor and its documented relationship with SPTM. | Available |
| [PPL](Documentation/PPL.md) | Page Protection Layer: code integrity, page-table permissions, and its relationship with SPTM/TXM. | Available |
| [PAC / ARM64e](Documentation/PAC-ARM64E.md) | Pointer Authentication and the arm64e architecture at a high level. | Available |
| [iOS 17 compatibility](Documentation/IOS-17-COMPATIBILITY.md) | Compatibility scope, evidence standards, and a reproducible device/build test-record format. | Available |
| [Kernel architecture](Documentation/KERNEL-ARCHITECTURE.md) | High-level overview of XNU, Mach, BSD, I/O Kit, and related platform-security layers. | Available |

New documents will be added to this index as they are written and reviewed. Planned entries are not links until their documents exist.

## Development principles

1. Preserve upstream attribution, notices, and license terms.
2. Do not label a version as supported without reproducible test evidence.
3. Keep experimental changes separate from upstream-derived components.
4. Document limitations and known issues clearly.
5. Prefer small, reviewable changes over broad rewrites.

## Credits

Dopamine 17X is based on the open-source [Dopamine project by opa334](https://github.com/opa334/Dopamine) and its contributors.

All original authors retain credit for their work. See [LICENSE.md](LICENSE.md) for the applicable license and redistribution terms.

## Disclaimer

This is an unofficial, experimental fork and is not affiliated with, endorsed by, or supported by Apple or the upstream Dopamine maintainers. Use of this repository does not imply that a jailbreak is available for any particular device or iOS version.

---

<div align="center">

**Dopamine 17X** · Experimental iOS 17 research

</div>
