# Page Protection Layer (PPL)

## Overview

The Page Protection Layer (PPL) is an Apple platform security mechanism designed to prevent user-space code from being modified after code-signature verification has completed.

According to Apple's *Apple Platform Security* documentation, PPL builds on Kernel Integrity Protection (KIP) and Fast Permission Restrictions. It manages page-table permission overrides so that protected pages containing user code and page tables can only be changed through the authorized PPL mechanism.

Its purpose is to strengthen system-wide code integrity, including in scenarios where the operating-system kernel has been compromised.

## What PPL protects

At a high level, PPL contributes to two related protections:

- **Code integrity:** helps prevent verified user-space code from being altered after signature verification.
- **Page-table integrity:** restricts who can change permissions associated with protected memory pages.

These protections reduce the amount of trust that must be placed in the kernel for enforcing code-signing policy.

This document intentionally describes the architecture at a conceptual level. It does not document exploitation methods, bypass procedures, memory modification techniques, or device-specific attack steps.

## Relationship with KIP and Fast Permission Restrictions

Apple describes PPL as building on:

- **Kernel Integrity Protection (KIP):** helps prevent modifications to protected kernel and driver code after initialization.
- **Fast Permission Restrictions:** hardware-supported permission controls that allow supported operating systems to restrict memory permissions efficiently.

PPL uses these foundations to manage protected page permissions and support code-integrity enforcement.

## PPL compared with SPTM and TXM

PPL and the SPTM/TXM architecture address related security goals, but they are not interchangeable names for the same mechanism.

| Mechanism | High-level role |
| --- | --- |
| PPL | Protects verified user-space code and relevant page-table permissions. |
| SPTM | Uses a privilege level higher than the kernel to protect page tables. |
| TXM | Enforces policies governing code execution in coordination with SPTM. |

Apple states that SPTM, together with TXM, replaces PPL on supported A15-or-later and M2-or-later platforms. Apple also describes SPTM/TXM as protecting page tables for both user and kernel processes.

## Hardware-generation context

Apple's current platform-security documentation lists PPL support for A11 and A12–A14 families, while listing SPTM for A15–A18 families. The same documentation notes that SPTM replaces PPL on supported A15-or-later platforms.

This is a hardware capability summary, not a complete per-iOS-version compatibility matrix. The exact implementation and availability of a protection should not be inferred for every operating-system build solely from the chip family.

## Relevance to the iPhone 13 Pro reference device

The project's reference device is an iPhone 13 Pro with an A15-family chip and iOS 17.7.

Apple's published hardware table identifies SPTM, rather than PPL, for the A15 family. Therefore:

- PPL is important background for understanding Apple's earlier code-integrity architecture.
- It should not be described as the active replacement mechanism on this A15 reference device.
- The SPTM and TXM documents are the more directly relevant architectural references for this device.
- This hardware-level information does not establish jailbreak compatibility or demonstrate a vulnerability in iOS 17.7.

## Research questions for Dopamine 17X

The following are documentation and compatibility questions, not instructions to alter or bypass platform protections:

1. Which Apple security mechanisms are listed for each relevant SoC generation?
2. How does Apple's public documentation distinguish PPL from SPTM/TXM?
3. Which statements apply to the A15 hardware family, and which require build-specific confirmation?
4. How should the project's compatibility notes distinguish documented hardware capabilities from verified operating-system behavior?

## Device and data safety

The reference iPhone may contain personal information in addition to being used for testing. Keep personal and research data separate where practical, maintain a current backup, and avoid publishing identifiers, private logs, account information, or personal files in the repository.

Do not treat an experimental observation as proof of a security weakness. Record the device model and software build only when needed, and remove personal data from any diagnostic material before sharing it.

## Evidence and limitations

### Confirmed by Apple documentation

- PPL is designed to prevent modification of user-space code after code-signature verification.
- PPL builds on KIP and Fast Permission Restrictions.
- PPL manages page-table permission overrides for protected code and page-table pages.
- SPTM with TXM replaces PPL on supported A15-or-later and M2-or-later platforms.

### Not established by this document

- That PPL is active on the project's A15 reference device running iOS 17.7.
- That a jailbreak or security vulnerability exists for any iOS 17.7 device.
- That a hardware capability table alone establishes the behavior of every iOS release or build.

## References

- [Apple Platform Security — Operating system integrity](https://support.apple.com/guide/security/operating-system-integrity-sec8b776536b/web)
- [Apple Platform Security Guide (PDF)](https://help.apple.com/pdf/security/en_US/apple-platform-security-guide.pdf)

---

*Dopamine 17X — Experimental iOS 17 research.*
