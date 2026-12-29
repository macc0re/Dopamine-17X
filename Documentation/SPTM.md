# Secure Page Table Monitor (SPTM)

> Research note for Dopamine 17X  
> Scope: high-level architecture, platform compatibility, and defensive understanding.  
> Status: documentation in progress; not an implementation guide.

## 1. Overview

The **Secure Page Table Monitor (SPTM)** is an Apple platform security mechanism designed to protect page tables used by user and kernel processes. Apple documents SPTM as working together with the **Trusted Execution Monitor (TXM)** to help prevent unauthorized changes to those page tables, including in threat scenarios where the kernel has been compromised.

SPTM operates at a privilege level higher than the kernel. TXM runs at a lower privilege level and enforces policies governing code execution. The separation between these components is intended to prevent a compromise of TXM from automatically becoming a compromise of SPTM.

SPTM is therefore part of the platform's integrity architecture—not a jailbreak feature or a general-purpose memory-management interface.

## 2. SPTM and TXM

Apple describes SPTM and TXM as cooperating components:

- **SPTM** provides a more privileged layer for protecting page-table integrity.
- **TXM** enforces policies that govern code execution.
- **Privilege separation** limits the extent to which a compromise of one component automatically affects the other.

The public documentation describes their security goals and relationship, but does not disclose every implementation detail. This document deliberately avoids inferring undocumented internal interfaces or behavior.

## 3. Relationship to PPL

**Page Protection Layer (PPL)** and SPTM address related integrity goals, but they are not interchangeable names for the same mechanism.

Apple describes PPL as managing page-table permission overrides so that protected pages containing user code and page tables can only be altered through the authorized protection mechanism. This supports system-wide code-integrity enforcement, even if the kernel is compromised.

On supported A15-or-later and M2-or-later systems, Apple states that SPTM, together with TXM, replaces PPL. Apple also describes SPTM as relying on newer silicon primitives that evolve the Fast Permission Restrictions used by PPL.

For the SoC families relevant to this project's research:

| SoC family | Apple-documented mechanism |
| --- | --- |
| A12–A14 | PPL |
| A15–A18 | SPTM (in place of PPL on supported platforms) |
| M1 | PPL |
| M2–M4 | SPTM (in place of PPL on supported platforms) |

This table summarizes Apple's published platform-security documentation. It should not be used to infer support for a particular exploit, jailbreak, firmware build, or undocumented configuration.

## 4. Relevance to the reference device

The project's current reference device is an **iPhone 13 Pro with an Apple A15-series SoC**, running **iOS 17.7**.

Based on Apple's published SoC security matrix, the A15 family supports SPTM and uses it in place of PPL on supported platforms. This establishes the relevant hardware security architecture for our research.

It does **not** establish that:
- a particular SPTM weakness exists on iOS 17.7;
- an exploit or bypass is available;
- a technique documented for another iOS release applies to iOS 17.7; or
- a jailbreak can be built from this information alone.

Those questions require separate, version-specific evidence. We will keep hardware capability, OS-version behavior, and exploit availability as distinct research fields.

## 5. Research questions

The following questions are appropriate for continued documentation and compatibility research:

1. Which SPTM and TXM properties does Apple publicly document?
2. Which security features are associated with the A15 family in Apple's SoC matrix?
3. Which statements are confirmed for the iOS 17.7 reference environment, and which remain unverified?
4. How do Apple's descriptions of SPTM differ from its descriptions of PPL?
5. Which claims in third-party research can be independently corroborated by primary sources?

Every finding should be labeled **Confirmed**, **Reported**, or **Unverified**, with a source and the relevant OS/device scope.

## 6. Device and data-handling precautions

The reference iPhone may also contain personal information. Research should not put that information at risk.

- Keep a current backup before any system-level experimentation.
- Prefer a dedicated test device and test accounts where possible.
- Do not include personal identifiers, account data, pairing records, private logs, or personal files in this repository.
- Redact serial numbers, IMEI, phone numbers, Apple Account details, and other device identifiers from screenshots and logs.
- Keep research notes and public documentation separate from private device data.
- Do not treat an AI-generated explanation as verification; confirm technical claims against primary documentation.

This repository should contain reproducible documentation and safe compatibility observations—not private device data.

## 7. References

1. Apple, **Apple Platform Security — Apple SoC security**.  
   https://support.apple.com/guide/security/apple-soc-security-sec0d0b5f6a8/web
2. Apple, **Apple Platform Security — Operating system integrity**.  
   https://support.apple.com/guide/security/operating-system-integrity-sec8b776536b/web

> Note: Apple may revise its documentation. Record the access date and document revision when adding future findings.
