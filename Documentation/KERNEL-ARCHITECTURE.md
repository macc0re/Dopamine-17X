# XNU Kernel Architecture

## Overview

XNU is the kernel used by Apple's operating systems, including iOS. Its name is commonly expanded as **X is Not Unix**. XNU combines components from the Mach kernel, BSD, and the I/O Kit driver framework.

This document is a conceptual overview intended to establish terminology for Dopamine 17X research. It does not describe kernel exploitation, memory modification, privilege escalation, or security-protection bypasses.

## Major components

### Mach

Mach provides foundational kernel services and abstractions, including:

- Tasks and threads.
- Virtual memory management interfaces.
- Inter-process communication (IPC) through Mach messages and ports.
- Scheduling and low-level execution primitives.

Mach concepts remain visible throughout Apple's system software, even where higher-level APIs hide the underlying details.

### BSD layer

The BSD portion provides many traditional Unix and POSIX-facing facilities, including:

- Process and credential abstractions.
- File-system and networking interfaces.
- System-call interfaces.
- Permission and access-control behavior.

iOS applications generally interact with these facilities through documented system frameworks and APIs rather than directly managing kernel internals.

### I/O Kit

I/O Kit is Apple's driver framework, historically based on an object-oriented design. It provides abstractions for hardware devices and driver interactions. The exact driver model and implementation details vary across Apple platforms and hardware generations.

## User space and kernel space

iOS separates ordinary applications and services from the kernel using hardware-enforced privilege boundaries and virtual-memory protections.

- **User space** hosts applications and many system services.
- **Kernel space** hosts the XNU kernel and code operating with kernel privileges.
- **System services** provide functionality through controlled IPC and framework interfaces.

A process running in user space does not gain kernel privileges merely because it can communicate with a system service. Access is governed by entitlements, sandbox policy, code-signing requirements, and service-specific authorization.

## Related platform-security mechanisms

XNU operates within a broader platform security design. Relevant mechanisms documented by Apple include:

- **Code signing and AMFI:** enforce trust requirements for executable code.
- **Sandboxing:** restricts what processes can access.
- **KIP:** helps protect kernel and driver code after initialization.
- **PAC:** helps protect selected pointers and control-flow data.
- **PPL:** protects code-signing integrity on supported platforms.
- **SPTM and TXM:** provide a higher-privilege page-table protection and execution-policy architecture on supported platforms.

These mechanisms have different responsibilities. They should not be treated as interchangeable features or as a single security layer.

## Boot and initialization context

The kernel is one stage in Apple's broader secure boot process. Earlier boot components establish trust before handing control to later stages. The exact sequence and implementation details depend on the device generation and OS release.

For this project, boot-chain observations should be documented from public Apple materials and reproducible system information. Avoid treating a component name, file presence, or log message as proof that a security boundary is absent or ineffective.

## Relevance to Dopamine 17X

A high-level understanding of XNU helps organize compatibility research and distinguish user-space behavior from kernel-level responsibilities. It also helps prevent inaccurate claims when documenting an app, daemon, framework, driver, or OS component.

When recording an observation, identify the layer involved and the evidence supporting that classification. Do not publish private device identifiers or sensitive diagnostic data.

## References

- [Apple Open Source — XNU](https://github.com/apple-oss-distributions/xnu)
- [Apple Platform Security](https://support.apple.com/guide/security/welcome/web)
- [Apple Platform Security — Operating system integrity](https://support.apple.com/guide/security/operating-system-integrity-sec8b776536b/web)

## Disclaimer

This is a high-level architectural summary. It intentionally excludes operational details for exploiting kernel vulnerabilities, escalating privileges, modifying protected kernel memory, or bypassing platform security controls.
