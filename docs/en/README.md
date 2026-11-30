# LYSOR OS — Componentized Hybrid Kernel Operating System (no_std, x86_64, Rust)

> Language: English · [中文](../README.md)

A self-developed **Componentized Hybrid Kernel** operating system: a single Rust `no_std` crate, booted under QEMU x86_64. Symbol prefix `ly_`. License **MPL-2.0**.

> This repository is the public review edition and contains only the **minimum Trusted Computing Base (TCB)**: interrupts/exceptions, scheduler, virtual memory, IPC, syscall, VFS/LFS (the LFS block-device I/O and mount implementation are stubbed with `// [REDACTED: …]`). The graphics subsystem, window manager, desktop, applications, crypto components, and user-mode services are all private subsystems and are not included here. **Reviewers may perform formal verification on the TCB portion.**

## Architecture Principles (Red Lines)

- **Minimal, formally verifiable TCB**: scheduling, memory, IPC, IDT/interrupts, and system calls keep only the minimum set; graphics/desktop/apps never enter the kernel base.
- **Kernel Component (KC) = optional in-kernel component**: an optional extension running in an independent fault domain, interacting with the kernel base through a stable ABI. This public edition contains no KC implementation, only interface contracts.
- **Dual-track cryptography (optional component)**: national-cipher series (SM2/SM3/SM4, GB/T 32905/32918/32907) preferred, plus SHA-512/Ed25519 (RFC 8032) as backup; the public edition contains no implementation, and signature verification is explicitly denied.

## Quick Start

```bash
# Build (release; produces target/x86_64-unknown-none/release/lysor-os)
cargo build --release

# Boot under QEMU (headless, serial output)
qemu-system-x86_64 -kernel target/x86_64-unknown-none/release/lysor-os \
    -m 256M -nographic -serial stdio -no-reboot
```

Press `Ctrl+A` then `X` to exit QEMU.

## Boot Chain

```
PVH boot (multiboot2-compatible header)
  → 32-bit stub (cli, stack setup, fill boot page tables)
  → CR3 ← boot_p4, EFER.LME, CR0.PG → long mode
  → kernel_main() (Rust)
```

## Repository Layout

```
├── src/
│   ├── main.rs            # boot sequence, root mount, kernel self-test
│   ├── memory/           # physical frame allocator + PML4 paging (adaptive RAM probe)
│   ├── sched/             # scheduler (PIT preemption + TCB + stack canary)
│   ├── ipc/               # dual-channel IPC (message port + shared-memory whitelist)
│   ├── syscall/           # INT 0x80 system calls
│   ├── tcb/               # trusted computing base boundary
│   └── vfs/  fs/          # virtual file system + LFS file system
├── docs/                  # public developer documentation (start here as an app developer)
└── Cargo.toml
```

## Developer Documentation Index

| Doc | Description | English | 中文 |
|-----|-------------|---------|------|
| ARCHITECTURE.md | Layered architecture of the componentized hybrid kernel | [English](ARCHITECTURE.md) | [中文](../ARCHITECTURE.md) |
| WHITEPAPER.md | Official whitepaper (positioning / architecture ideas / comparison / tradeoffs) | [English](WHITEPAPER.md) | [中文](../WHITEPAPER.md) |
| DEVELOPER_GUIDE.md | Developer guide (layering, SDK, packaging, verification system) | [English](DEVELOPER_GUIDE.md) | [中文](../DEVELOPER_GUIDE.md) |
| APP_DEV_GUIDE.md | App development primer (native apps / transient apps) | [English](APP_DEV_GUIDE.md) | [中文](../APP_DEV_GUIDE.md) |
| SYSCALL_API.md | Complete system call ABI reference | [English](SYSCALL_API.md) | [中文](../SYSCALL_API.md) |
| IPC_API.md | IPC message ports and shared memory | [English](IPC_API.md) | [中文](../IPC_API.md) |
| GFX_API.md | Graphics API (the sole drawing exit for apps) | [English](GFX_API.md) | [中文](../GFX_API.md) |
| WM_API.md | Window management API | [English](WM_API.md) | [中文](../WM_API.md) |
| XMLUI_SPEC.md | Declarative XML UI specification | [English](XMLUI_SPEC.md) | [中文](../XMLUI_SPEC.md) |
| LYAP_SPEC.md | Transient app package (.lyap) format specification | [English](LYAP_SPEC.md) | [中文](../LYAP_SPEC.md) |
| LYAP_MANIFEST.md | .lyap manifest specification (v2 script package) | [English](LYAP_MANIFEST.md) | [中文](../LYAP_MANIFEST.md) |
| SIGNING_GUIDE.md | Signing and verification system guide | [English](SIGNING_GUIDE.md) | [中文](../SIGNING_GUIDE.md) |
| TESTING.md | Build and verification guide | [English](TESTING.md) | [中文](../TESTING.md) |
| ROADMAP.md | Development roadmap | [English](ROADMAP.md) | [中文](../ROADMAP.md) |
| BROWSER_PLAN.md | Browser / WebView selection plan (Chinese only) | — | [中文](../BROWSER_PLAN.md) |
| DRIVER_SPEC.md | .lykc open-endpoint driver specification (Chinese only) | — | [中文](../DRIVER_SPEC.md) |
| LFS_SPEC.md | LFS file system on-disk format (Chinese only) | — | [中文](../LFS_SPEC.md) |
| SHAN_LANG.md | Shan language specification (Chinese only) | — | [中文](../SHAN_LANG.md) |
| PUBLIC_SYNC.md | Public repository sync policy (Chinese only) | — | [中文](../PUBLIC_SYNC.md) |
| REDACTION_LOG.md | Public-repository stub and redaction log (Chinese only) | — | [中文](../REDACTION_LOG.md) |

## Public Edition vs. Full Edition

| Module | Public edition | Full edition |
|--------|----------------|--------------|
| Kernel base (TCB) | ✅ Complete (review focus) | ✅ Complete |
| Component framework (KC) | Interface contract only | Full implementation |
| Graphics / windowing / desktop / apps | ❌ | ✅ |
| Crypto components | ❌ (always denied) | ✅ |
| Vector font engine | ❌ | ✅ |

## Implemented Capabilities (full edition, per public verification)

- **Dual app ecosystem**: native apps (`.lyx`, ring 3 independent address space + three-state verified loading) plus transient apps (`.lyap`, Shan-language interpreted / Rust precompiled dual track; graphics API writes the canvas directly). System software (terminal, settings, file manager, browser, tips-and-tricks, etc.) are all independent UC-layer applications and do not enter the kernel base or a KC.
- **Network stack**: e1000 driver + ARP/IPv4/ICMP/UDP/DNS/TCP/HTTP client + **TLS 1.2 client** (ECDHE-RSA-AES128-GCM-SHA256; RSA-SHA256 verification → PRF key derivation → GCM record AEAD). The smoke acceptance `tls: E2E OK bytes=175` passes (pure-python reference implementation authoritative comparison). Browser https wiring (certificate loading from `/etc/tls/`) is the next step; see [BROWSER_PLAN.md](../BROWSER_PLAN.md).
- **IQCL account**: desktop login (local / device-code OAuth); `userinfo.is_dev` plus a valid `dev_grade` identifies a developer. The local OAuth2 proxy contract is kept outside this public repository; server-side endpoint requirements are in the root **[SERVER-CONFIG.md](../../SERVER-CONFIG.md)**.
- **Tips-and-tricks transient app**: an independently preinstalled transient app (Ed25519-signed .lyx embedded into the image), reads `/etc/apps.conf` and writes `/tmp/tips.txt`, exit code 84 — both a user guide and a demonstration of the Shan language capabilities for developers.
