# iOS 17 Compatibility Research

## Purpose

This document defines how Dopamine 17X records compatibility observations across iOS 17 releases. The project's stated research range is **iOS 17.0–17.7 on arm64e devices**. This range is a research scope, not a claim that a jailbreak or experimental build works on every version.

## Compatibility is not a single property

A result must be scoped to the exact combination tested. At minimum, distinguish:

- **Operating system version:** the user-visible iOS version.
- **Build number:** the precise OS build being tested.
- **Device model:** the commercial device identifier.
- **SoC family:** the underlying Apple silicon generation.
- **Architecture:** the architecture used by the relevant binary.
- **Component:** the specific app, library, service, or system feature being evaluated.
- **Result:** observed behavior, including failures and untested areas.

A result from one device or build must not be generalized to every device running the same major iOS version.

## Public platform-security context

Apple documents several security mechanisms relevant to modern iOS devices:

- Kernel Integrity Protection (KIP) helps protect kernel and driver code after initialization.
- Pointer Authentication Codes (PAC) help detect unexpected changes to selected pointers.
- Page Protection Layer (PPL) is used on supported platforms to enforce system-wide code integrity.
- Secure Page Table Monitor (SPTM) and Trusted Execution Monitor (TXM) work together on supported hardware to protect page tables and enforce execution policies.

Apple's current platform documentation states that SPTM, together with TXM, replaces PPL on supported A15-or-later and M2-or-later platforms. This is a hardware/platform-family statement; it should not be used as a substitute for checking the exact device and OS build.

## Test-record format

For every compatibility observation, record:

| Field | Required information |
| --- | --- |
| Device | Exact model identifier, if safe to publish |
| SoC | Chip family |
| iOS version | Full version string |
| Build | Exact build number |
| Component | Name and version of the component tested |
| Environment | Stock, development, or other clearly described test environment |
| Result | Pass, fail, partial, or not tested |
| Evidence | Reproducible logs with personal and device identifiers removed |
| Date | Date of the test |

Do not publish serial numbers, UDIDs, account identifiers, pairing records, private certificates, personal files, or unredacted diagnostic logs.

## Status definitions

- **Planned:** no test has been completed.
- **Not tested:** the combination is in scope, but no result is available.
- **Experimental:** a test was performed, but results are incomplete or not independently reproducible.
- **Verified:** the exact device/build/component combination passed a documented, repeatable test.
- **Unsupported:** a specific combination has been evaluated and found incompatible for a stated reason.

A status must always identify what was tested. For example, a successful app launch does not establish jailbreak compatibility.

## Current project status

No iOS 17.0–17.7 device/build combination is declared supported by this document. The compatibility matrix remains pending reproducible testing and review.

| iOS range | Device/build evidence | Project status |
| --- | --- | --- |
| 17.0–17.7 | No complete verified matrix published | Research target only |

## Research limitations

Public platform documentation describes security architecture, not a complete per-build compatibility map. The project must not infer support from:

- A device's SoC generation alone.
- A version number without its build number.
- Another project's support statement.
- A successful test on a different device.
- A feature appearing in a UI or diagnostic output.

## References

- [Apple Platform Security — Operating system integrity](https://support.apple.com/guide/security/operating-system-integrity-sec8b776536b/web)
- [Apple Platform Security Guide (PDF)](https://help.apple.com/pdf/security/en_US/apple-platform-security-guide.pdf)
- [Dopamine — upstream project](https://github.com/opa334/Dopamine)

## Disclaimer

This document is a compatibility-recording framework. It does not claim that an exploit, jailbreak, or security bypass exists for any iOS 17 release.
