# LYSOR OS Lingxiao Whitepaper

> Language: English · [中文](../WHITEPAPER.md)

Document version: wp-v1.1.0
Matching system version: LYSOR OS v0.2.0
Status: Stable
Authoritative statement: this document is the top-level architecture baseline; the Blue Book (implementation) docs must not contradict what this document sets out.

> **Document boundary statement**: this whitepaper only describes the positioning, architecture ideas, innovations, tradeoffs, and risks of LYSOR OS. It does not specify interfaces or paste source code — interface details such as APIs, ABIs, package formats, and command conventions are carried by the Blue Book series, and all implementation lives in the source repository. This document is updated in step with system releases; when architecture descriptions diverge, peripheral documents are revised against this baseline.

---

## 1. Project Introduction and Design Goals

### 1.1 What LYSOR OS Is

LYSOR OS (Lingxiao) is a brand-new operating system targeting the x86_64 platform, built from scratch in Rust in `no_std` mode. It is not a rewrite based on Linux, BSD, or any existing kernel, and is open-sourced under the MPL-2.0 license (with a patent retaliation clause).

It answers only one question: **existing kernel architectures are mutually exclusive among the four goals of performance, security, verifiability, and ecosystem; no mainstream architecture can serve all four at once.**

LYSOR's answer is a self-designed **Componentized Hybrid Kernel**: a minimal trusted base sits at the core, and performance-sensitive and extensible subsystems are made "optional in-kernel components" — invoked directly within the same address space for monolithic-class performance, while independent fault domains and policy governance provide isolation better than a monolith.

### 1.2 Currently Implemented (Verified by Boot Testing)

The system can complete the full flow on a plain QEMU virtual machine, from boot and installation to use and shutdown:

- **Kernel base**: long-mode boot, preemptive scheduling with stack canary, physical/virtual memory, kernel heap allocator, dual-channel IPC, system calls, block device abstraction, and LFS real-disk persistence;
- **Per-process independent address space**: independent page-table root, kernel region invisible to user code, ring 3 execution model, per-frame recovery on process exit — the defense against app privilege overreach is hardware paging, not merely software checks;
- **SMP multi-core scheduling**: verified on multiple cores (per-CPU independent run context and local interrupt controller, inter-processor interrupts drive scheduling, spinlocks protect shared kernel structures); single-core runs without regression;
- **Kernel Component (KC) mechanism**: private dynamic stack, independent fault domain, persistence policy, and a complete fault-handling chain;
- **Dual crypto stack**: the Chinese national trio (SM2/SM3/SM4, GB/T 32918/32905/32907) preferred, plus an international backup track (Ed25519/SHA-512, RFC 8032), with mandatory signature verification across the whole chain;
- **Driver-as-KC (open endpoint)**: the generic/Intel graphics, USB, and e1000 NIC drivers all register and run as kernel components; the driver manager plus kernel export table form the sole call surface for third-party `.lykc` drivers, with mandatory verified loading (fail-closed, no bypass);
- **Network stack**: e1000 NIC driver plus protocol stack (ARP/IPv4/ICMP/UDP/DNS/TCP client/HTTP client/**TLS 1.2 client**), brought up and debugged under the QEMU user-net environment, with gateway/DNS auto-configuration; the TLS end-to-end smoke test `tls: E2E OK bytes=175` has passed;
- **IQCL account login**: desktop login screen (direct local account / IQCL device-code flow), session persistence without re-login; `is_dev` plus a valid `dev_grade` identifies a developer;
- **App install signing gate**: `.lyx` loader three-state verification (Valid/Unsigned/Bad), install wizard (signed pass / unsigned developer gate / tampered hard reject), installed registry `/etc/apps.conf`, and the Start Menu "Installed" group;
- **`.lykc` dynamic driver loading**: container format + mandatory verification + entry invocation within the fault domain + driver registration (the sample driver and the mklykc packaging tool ship with the public repository);
- **Graphical desktop**: window management, taskbar, Start Menu, animation, and vector fonts with full UTF-8 Chinese rendering;
- **Ten system applications**: terminal, settings, file manager, task manager, registry editor, calculator, clock/calendar, paint, notepad, and desktop widgets;
- **Dual app formats**: loading, signature verification, and sandboxing for both native apps and transient apps;
- **Transient app ecosystem**: the Shan language interpreter (in-kernel built-in no_std tree-walk, Python-like subset, optional parentheses, self-check `0 1 2 3 4 13 shan-ok gfx-ok` all green) plus a **native graphical draw API** (cls/px/rect/line/text write directly to a 256×192 canvas blitted to the screen, no third-party annotation library; `print` output retained), plus Rust compiled transient apps (`bin:` entry dual-track verified loading, precompilation allowed for speed);
- **Shan IDE (loginable)**: integrated editing, syntax checking, trial run, and packaging; the packaging gate requires a developer session (`userinfo.is_dev` plus a valid `dev_grade`), a signing parameter page (SM2/Ed25519 toggle + dev id), and a native app toolchain page (.lyx build → server signing → install); companion host toolchain: tools/sign_lyx.py / sign_lyap.py / shan_pack.py / lyx_build_app.ps1;
- **Native app ring3 load chain**: a signed `.lyx` is loaded via `ly_exec_lyx`, with syscall exit self-check (full ring3 chain: signature → verification → address setup → iretq → user code → syscall exit → recovery);
- **Animation experience**: boot/shutdown animations are short and non-modal — shown only between real loading phases, covered by the desktop once loading finishes, and non-blocking (boot phase spin 900K→10K; shutdown animation 6×20M→6×3M);
- **Blue-screen forensics**: on a fatal fault, the fault address, address-space root, and stack context are recorded to the serial port; equally effective on multi-core.

Capabilities planned but not implemented are honestly marked in the roadmap in §6.

### 1.3 Dual-Repository Distribution and Open-Source Policy (Minimum Trusted Set)

LYSOR uses "dual-repository distribution"; the public repository holds only the minimum trusted set, not all kernel code:

- **Public repository**: the architecture whitepaper and all public documentation, the kernel minimum trusted base (TCB) skeleton, native SDK and examples, and the toolchain (no private keys). The public-version code matches the private repository (except instrumentation); privacy-sensitive code is all instrumented — the public build not running through is expected, and only source provenance is guaranteed consistent and auditable.
- **Private repository**: the full version — component implementations, graphical desktop and applications, the signing and deployment system, and internal configuration; it is a true superset of the public repository.
- **Red line**: private keys, certificate seeds, and internal addresses are prohibited from entering any repository (listed in .gitignore); instrumentation points are recorded one by one in `docs/REDACTION_LOG.md`.
- The sync flow and grading are covered in `docs/PUBLIC_SYNC.md` (P0 trusted set public / P1 core de-privatized / P2 privacy not public / P3 work artifacts not committed).

The split rationale: what third-party review needs most is the base contracts and security model — publicly auditable, verifiable, and reproducible; component implementations and the deployment system belong to the product and commercial layer and are released as the full version. Reviewers verify the security core; users get the complete product; the two do not interfere.

---

## 2. Pain Points of Existing Operating Systems

### 2.1 Monolithic Kernel (Represented by Linux)

A monolithic kernel puts drivers, file systems, the network protocol stack, and security modules all into kernel mode.

- **Boundless trusted base**: tens of millions of lines of code all run at the highest privilege level; a single driver null pointer can take down the whole machine. Security analysis cannot converge, and formal verification is engineering-impossible.
- **Overlapping fault domains**: there are no component boundaries. Subsystems share the address space, stacks, and global state; one failure takes down all.
- **Crypto stack coupled as patches**: encryption algorithms are scattered across the kernel (disk encryption, networking, and signature checking each go their own way); compliance audit and algorithm replacement are extremely difficult, and local algorithms such as national cryptography long exist only as third-party patches.

### 2.2 Microkernel (Represented by seL4, MINIX)

A microkernel pushes all services to user-mode processes, leaving only IPC and scheduling in the kernel.

- **Structurally high call overhead**: every "draw a rectangle" or "read a block of data" requires a cross-process message round-trip; context-switch and message-copy costs are especially significant on high-frequency paths (graphics, storage). This is why many practices eventually move GPU and storage drivers back into the kernel — the microkernel ideal keeps compromising toward the monolith in practice.
- **Verifiable but no ecosystem**: systems proven safe mathematically (such as seL4) have almost no application ecosystem, and the verification results cannot be turned into usable products.
- **High development barrier**: out-of-process services require developers to understand the inter-process communication model, and ordinary application developers can hardly participate in the low-level ecosystem.

### 2.3 Traditional Hybrid Kernel (Represented by Windows NT, Apple XNU)

The original intent of a hybrid kernel is "microkernel structure plus monolith performance", but in practice:

- **Hybrid in name only**: the NT executive and the XNU BSD layer are huge; core services actually all run in kernel mode, and the trusted base is not much smaller than a monolith's.
- **Components not optional or replaceable**: the graphics stack and crypto stack are bound to the system release; users cannot disable, audit, or replace any security-critical part.
- **Closed-source and unauditable**: external researchers can only rely on black-box reverse engineering; the security community cannot participate in core verification.

### 2.4 Common Gap

All three architectures lack the same capability — *putting performance-sensitive subsystems into the kernel for speed while still preserving their optionality, fault isolation, and auditability*. This is precisely the entry point of the LYSOR componentized hybrid kernel.

---

## 3. Core Architecture: Componentized Hybrid Kernel Model

### 3.1 One-Sentence Definition

**The kernel keeps only the minimal trusted base; every subsystem that can exist independently — graphics, cryptography, future file services, network services — runs inside the kernel as a "Kernel Component (KC)", each with its own private stack and independent fault domain, interacting with the base through a uniform invocation mechanism, with persistence policy deciding whether it is enabled.**

### 3.2 Three-Layer Model

The system is divided into three layers top to bottom, with clear boundaries:

- **User mode / shell layer**: desktop shell, window management, system applications, terminal. Application processes run in ring 3 with hardware-level independent address spaces; all drawing goes indirectly through the graphics component, and no user-mode code touches the framebuffer directly.
- **Kernel Component layer (KC)**: optional kernel components reside in the kernel, each with a private dynamic stack and an independent fault domain. Component enable/disable is decided by persistence policy, **takes effect on the next reboot, and hot-plug is prohibited**; the component fault-handling chain is "capture → disable → restart loader → persist". The base does not stop because of a component defect.
- **Minimal trusted base (TCB)**: interrupt/exception dispatch, preemptive scheduling, physical/virtual memory management, dual-channel IPC, system call entry, block device abstraction. Its size is deliberately kept at a scale that can be read through manually and formally verified — however large the component code grows, it never enters the base.

> Implementation status (honest statement): the ring 3 process loader is already usable; the window/draw/input call surface for user-mode apps is still being completed, and built-in apps plus the shell are currently still linked into the kernel image. They move out in stages into signed packages bundled in the image or pulled from the server; see "Layering migration progress" in `ARCHITECTURE.md`.

### 3.3 Essential Differences from the Three Architectures

| Dimension | Monolithic | Microkernel | NT/XNU | **LYSOR** |
|------|--------|--------|--------|-----------|
| Trusted base | Boundless | Minimal | Near-monolithic | **Minimal** |
| Subsystem location | Kernel mode, no boundary | User process (cross-process call) | Kernel mode, no boundary | **In-kernel component (same-address direct call)** |
| Call performance | High | Low (message round-trip) | High | **High (same-address direct call)** |
| Fault isolation | None | Process-level | None | **Component-level fault domain** |
| Subsystem optionality | Not optional | Optional but ecosystem hard | Not optional | **All optional; disabling means explicit denial** |
| Crypto stack | Patch-coupled | Process service | Version-bound | **Independent component, dual-track auditable** |
| Verifiability | Impossible | Possible (no ecosystem) | Impossible | **Base minimized; verification path feasible** |

### 3.4 Core Innovations

**Innovation one: component-level fault domains, replacing the weight of process-level isolation.**
Each component owns its private dynamic stack (allocated on demand only when the component starts); an exception occurring inside a component is captured by the kernel base and attributed to the specific component, then handled per policy — the component is disabled and locked, and the system continues after the loader restarts. This achieves fault isolation close to a microkernel without the overhead of cross-process messages.

**Innovation two: policy governance, rejecting hot-plug.**
Component enable/disable is decided by a persisted policy file, and changes take effect on the next reboot. This is an intentional tradeoff: runtime plugging of components brings dual risks to state consistency and security; "reboot effect" buys deterministic system state at a tiny cost in flexibility. All post-fault handling of a component is completed by the base in normal context and does not rely on the exception path to write to disk.

**Innovation three: fail-closed, no silent pass-through anywhere on the chain.**
On security-critical paths there is no bypass that "skips verification when the component is unavailable". When the signature verification component is not loaded, verification requests are explicitly denied rather than allowed by default. There are no "protection stubs" anywhere in the system — every security semantic either really verifies or explicitly denies.

**Innovation four: the minimal base is the verification path.**
The base contains only the minimal set listed above, deliberately sized to a scale that can be read through manually and formally verified. All security analysis, third-party review, and formal verification need only focus on the base — this is the fundamental dividing line from the "boundless monolith".

### 3.5 Drivers as Components + Open Endpoint

Drivers are the "untrusted code" closest to the hardware in the system: register operations, DMA, and interrupt handling are classic defect hotspots. Traditional kernels bake drivers into the base, and defects directly enlarge the trusted computing base; LYSOR lets **drivers run in the form of kernel components (KC)**, sharing the same component governance as the crypto stack and graphics stack: private dynamic stack, independent fault domain, persistence policy, fail-closed handling.

On this basis, v0.2 opens the "driver endpoint" (Open Driver Endpoint):

- **Containerized**: third-party drivers are released as `.lykc` containers, fixed-base linked with a flat segment layout, and verified on load — **unsigned or verification failure is a hard error, with no dialog and no bypass**, the same stance as the KC path;
- **Sole call surface**: a `.lykc` driver references no kernel external symbols; all capabilities (frame allocation, page mapping, MMIO, PCI configuration, interrupt registration, logging, DMA) are obtained through the `LyKernelExports` export table passed in via the entry arguments; an ABI version mismatch is rejected;
- **In-fault-domain invocation**: module entry, probe, start, and ioctl all execute on the private stack through the KC mechanism; exceptions are attributed and handled by the base;
- **Auditable boundary**: the driver descriptor (name/bus/class/ABI) is anchored to the kernel copy; after registration into the driver manager, it is queried by class and routed to calls — the open endpoint is the extrapolation of the "base auditable, component replaceable" principle to the driver layer.

---

## 4. Key Subsystem Overview

### 4.1 Dual-Channel IPC

Traditional systems provide only one inter-process communication primitive, forcing all scenarios to share the same trust and performance model. LYSOR splits into two independent channels by scenario:

- **Channel one: message port (copy-based)**. A bounded ring queue passes fixed-size messages; the sender copies in and the receiver copies out, with no shared memory. Suited to the control plane: commands, events, short notifications. No shared state, no data-race surface, simple and derivable semantics.
- **Channel two: shared memory (whitelist authorization)**. A zero-copy bulk data exchange region. Each shared region carries an explicit access whitelist and audit log: visitors not on the list are explicitly denied and recorded, never silently passed. Suited to the data plane: framebuffers, large file buffers, high-frequency sampling.

Design logic: the control plane uses the simplest reliable mechanism to guarantee correctness; the data plane uses the highest-throughput mechanism to guarantee performance; the trust boundaries of the two are guarded independently by the whitelist and audit.

### 4.2 Security Crypto Stack

**Trust model**: the kernel holds the developer public-key certificate table; all executable content is mandatorily verified before loading; verification failure rejects loading, and unsigned does not mean pass-through. Production signing is completed on an offline signing server; private keys never enter the kernel, build machine, or code repository; certificates support registration and revocation, and a leak can be stopped immediately.

**Dual-track algorithms, national cryptography preferred**: the national series (SM2 signature / SM3 digest / SM4 block) is the first track; Ed25519 and SHA-512 are the backup track. The two tracks coexist with runtime self-check; failure of either track's self-check makes that track unavailable and explicitly denied.

**Why the crypto stack must be an optional component**: almost every system's crypto capability is either compiled into the kernel or bound and released as a non-replaceable system library — compliance environments cannot audit the crypto implementation independently, algorithm upgrades are forced to follow the whole system version, and the blast radius of a crypto defect cannot be isolated. LYSOR puts the entire crypto capability into an independent kernel component: disableable, replaceable, auditable, with an independent fault domain; on self-check failure the whole system enters an "explicit deny" state instead of degrading to unprotected operation.

**App-side permission model**: apps default to zero permissions; capabilities such as network and storage write must be declared explicitly in the manifest, checked at load time, and cannot be elevated at runtime. Transient apps shrink further on this basis: no persistence, sandboxed, lifecycle discarded after use.

### 4.3 Dual App Ecosystem

LYSOR supports two app forms at the same time, corresponding to two trust and lifecycle models:

- **Native app**: compiled languages (Rust, etc.) are compiled to the system native format; the app persists after installation and may use all system capabilities. Mandatory dual-track verification before loading (SM2 national preferred / Ed25519 backup). Suited to performance-sensitive, full-featured desktop software. **The Shan language is not supported**; runtime dependencies must be packaged in. It runs in the ring3 high region (from `USER_BASE`, independent page-table root); code is PIC (RIP-relative), and data pointers are relocated by the packer per the ELF `.rela` plus `USER_BASE` — link base 0, eliminating the bare absolute offsets of the static model (contract details see Developer Guide §1.1).
- **Transient app**: loaded on demand as a `.lyap` package; **open-and-use, no installation, at most precompiled**. The UI uses the **native graphical draw API** (direct canvas write blitted to screen, no third-party annotation library); logic and UI share one source (`print` command-line output retained). It runs in a sandbox directory with minimal permissions. **Cross-language**: Shan language (interpreted, in-kernel) / Rust (compiled `bin:` entry) / JS/TS (planned, lightweight MIT engine). Suited to lightweight utility programs.

Design intent: native apps guarantee the ecosystem ceiling (whatever the system can do, the app can do); transient apps guarantee the security floor (the damage radius of untrusted code is minimized). The two share the same graphics and system capability base, and developers choose the form by trust level. Toolchain: host build (lyx_build_app.ps1) + server signing (sign_lyx/sign_lyap) + Shan IDE integrated editing/packaging.

### 4.4 Graphics System and Desktop

- **Sole render exit**: applications — including the system desktop itself — are forbidden to write the framebuffer directly; all drawing goes uniformly through the graphics component. The information leaks and drawing chaos caused in traditional systems by "any kernel/driver code may overwrite the screen" are excluded architecturally.
- **Vector font engine**: embedded open-licensed (SIL OFL 1.1) vector fonts with full UTF-8 coverage; Chinese rendering is a first-class citizen, with no bitmap-font scaling aliasing.
- **Animation experience (short, non-modal)**: boot/shutdown/window animations learn the restraint of Windows/macOS — window open zoom 8 ticks (≈80ms), Start Menu slide-in 8 frames, the startup phase shows only between real loading and is immediately covered by the desktop (no spin blocking); the shutdown animation is reduced to a short fade-out. Principle: **animation must not preempt the main task or block the user** — the loading animation shows only while "actually loading" and is cleared once loading completes.

### 4.5 Storage and Resource Management

- **LFS file system**: a self-developed lightweight file system — contiguous allocation buys sequential read/write performance; each file node carries a checksum, and permission bits are built in; no journaling or other heavyweight mechanism is introduced, and code size and attack surface are minimized together. The on-disk format spec is publicly auditable (see the Blue Book).
- **Real-disk persistence**: the root partition is mounted from a real block device; cross-reboot persistence has been verified over multiple rounds (counter increment, file round-trip, directory integrity).
- **Adaptive resource allocation**: memory is not hardcoded. The system probes available memory level by level by priority: boot parameters, firmware interface, hardware registers; component stacks are allocated on demand and returned on unregistration — the same kernel can run in environments ranging from small-memory virtual machines to large-memory physical machines.

### 4.6 Process Isolation and Multi-Core Scheduling

- **Hardware-level process isolation**: each application process owns an independent page-table root; the kernel switches the page-table base register on context switch; the kernel region is invisible to user code; application code runs at the lowest privilege level.
- **SMP multi-core**: each CPU owns an independent run context (task state segment, local descriptor, local interrupt controller, local storage); inter-processor interrupts drive the per-CPU scheduling ticks; shared kernel structures are protected by spinlocks; threads may bind CPU affinity, and load is assigned by a two-pass affinity scan. The multi-core 4-core test shows all cores online and parallel; single-core runs without regression.

### 4.7 Observability

- **Serial log** is the first debug channel, with full-chain traces left at every system stage (boot, memory, scheduler, components, signing);
- The **system terminal** provides a real command set (file operations, process view, component query), and system state can be checked in-machine at any time;
- The **task manager / registry editor / file manager** all read real kernel data (real thread table, real config tree, real directory), with no demo fake data.

### 4.8 IQCL Account System and Developer Recognition

v0.2 introduces IQCL account login (device-code OAuth track), coexisting with local accounts (root/user, no password, for development):

- The **login screen** appears before the desktop starts: local account direct; the IQCL account enters the device-code flow — it displays `user_code` and `verification_uri`, polls the token per the server `interval`, and fetches `userinfo` to complete login;
- **Session persistence**: the refresh_token is stored in `/var/auth/session` (LFS real disk), so re-login is not required after reboot (valid 30 days, rotated on save);
- **Developer recognition**: `userinfo.is_dev == true` with a `dev_grade` that parses marks the session as a developer — the install signing gate passes "unsigned apps" only for developer sessions (per item E stance); the KC/.lykc path has no such switch and returns a hard error;
- **Transitional nature**: v0.2 integration uses plaintext HTTP (Cloudflare allows the `<oauth2-endpoint>`); the kernel TLS 1.2 client is implemented (smoke E2E passed); browser https wiring and site-wide forced HTTPS are listed as the next step; browser-side authorization still goes over https and is unaffected.

---

## 5. Design Tradeoffs and Known Limitations

### 5.1 Advantages

1. **Same-address performance plus component isolation combined**: high-frequency graphics calls carry no cross-process overhead, while a component crash does not take down the base.
2. **Per-process hardware-level address space isolation**: the defense against app overreach is hardware paging, not merely software checks.
3. **Truly minimal trusted base**: security analysis and formal verification need only focus on the base; however complex components grow, they do not enlarge the base.
4. **Compliance-friendly crypto stack**: dual-track, optional, auditable, replaceable; national cryptography preferred with explicit standard numbers.
5. **Full-chain fail-closed**: no protection stubs, no silent degradation; security semantics are derivable.
6. **Deterministic component governance**: reboot effect is traded for state consistency; system behavior is predictable.
7. **Security layering of the dual ecosystem**: untrusted code has its damage radius compressed by the transient app sandbox; trusted code has full capability.

### 5.2 Weaknesses and Limitations (Stated Honestly)

1. **Component-level isolation is weaker than process-level isolation**: kernel components share the base address space; the defense against overreach is permission authorization, fault domain, and policy governance, not strong hardware page-table isolation (app processes already have hardware-level isolation). Strong-isolation scenarios (multi-tenant, dense malicious code) should use the transient app sandbox, or wait for the planned component-process isolation mode.
2. **Cost of prohibiting hot-plug**: component changes require a reboot, sacrificing runtime flexibility for consistency — this is a tradeoff for long-running scenarios and an actual limitation for scenarios needing hot upgrades.
3. **Ecosystem starts from zero**: app formats and toolchains are self-developed proprietary standards, and third-party migration cost exists; public specs and Blue Books lower the onboarding threshold, but the realistic difficulty of ecosystem cold start is not avoided.
4. **Limited peripheral coverage**: the network stack implements the e1000 driver and the ARP/IPv4/ICMP/UDP/DNS/TCP/HTTP/TLS 1.2 client stack (TLS end-to-end smoke passed; browser https wiring pending); **Intel graphics driver coverage awaits real-machine verification** (QEMU std-vga tested passing); sound card, Bluetooth, and network file sharing are unimplemented; the current release is positioned for graphical desktop work scenarios rather than an all-scenario general-purpose system.
5. **Empirical boundary of the input path**: the keyboard path is fully verified; mouse click/drag code has landed, but the real-machine path awaits verification (the headless virtual machine environment has injection restrictions).
6. **Service framework first**: init service management, login authentication, resource quotas, scheduled tasks, time synchronization, and device management are currently framework placeholders; formal implementation is listed in the roadmap.

---

## 6. Development Roadmap

### 6.1 Milestone Review (Completed)

Kernel base → graphical desktop and system applications → real-disk persistence → per-process independent address space (ring 3) → SMP multi-core scheduling (4-core tested). Every stage closes with boot testing and cross-reboot persistence verification; see the list in §1.2 for details.

### 6.2 Planned (Marked Honestly, Unimplemented)

- **Browser https wiring**: the kernel TLS 1.2 client is implemented (smoke E2E passed); the browser replacing the TLS_HTML placeholder page, certificate loading from `/etc/tls/`, and site-wide forced HTTPS are the next steps;
- **DHCP**: static config evolving toward auto-acquisition (currently a fixed address under QEMU user-net);
- **Server listening socket**: TCP is currently client-first; server listening is on the plan;
- **User-mode service formalization**: init service management, login authentication, resource quota (cgroup), scheduled tasks, time synchronization, and device hot-plug move from framework to formal implementation;
- **Kernel memory allocator evolution**: SLAB allocator optimizing the small-object path;
- **Component process isolation mode**: an optional process-form execution mode for strong-isolation needs;
- **System application enhancements**: window scaling and multi-window concurrency; hot switching of resolution/brightness;
- **Sound card, Bluetooth, network file sharing**.

### 6.3 Version and Document Sync Convention

The whitepaper document version (wp-vX.Y.Z) evolves in step with the system version (vX.Y.Z); Blue Books must not conflict with this document; on a contradiction, this document is the baseline and peripheral documents and implementation are revised.

---

LYSOR OS does not try to do things better on Linux's road, but answers a more fundamental question: **can an operating system's performance-sensitive parts and security-critical parts stop being mutually exclusive?**

The answer given by the componentized hybrid kernel: the base is small enough to verify, components are fast enough with no cross-process overhead, all security semantics are fail-closed, the crypto stack is auditable and replaceable, and the application ecosystem is layered by trust. Every tradeoff is written explicitly — including the weaknesses.

*This document is maintained in step with the code repository. If an architecture description diverges from the implementation, this document is the baseline for revision.*
