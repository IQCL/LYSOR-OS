# LYSOR OS — Build and Verification Testing Document

> Language: English · [中文](../TESTING.md)

> Maintained in sync with the code (v0.2.0). Verification closes at **smoke log assertions**:
> passing means the specified assertion line appears in the kernel serial log; no manual eyeballing is required.

## 1. Build Prerequisites

- Rust stable toolchain (`rustup`) + `x86_64-unknown-none` target + `rust-lld`.
- QEMU (official `qemu-system-x86_64`).
- If cargo is not on PATH, use the full path: `& "$env:USERPROFILE\.cargo\bin\cargo.exe"`.
- python sandbox path (no crypto libraries; the TLS server uses a pure-python implementation).

## 2. Build

```powershell
cd <repo-root>
& "$env:USERPROFILE\.cargo\bin\cargo.exe" build --release
```

Artifact: `target\x86_64-unknown-none\release\lysor-os`. Requirement: **zero warnings** (issue #6 closure).

## 3. Run (smoke)

```powershell
# One-click smoke: QMP probe + auto-start 127.0.0.1:18443 python TLS server
& "tools/run-smoke.ps1"          # default 78s window
& "tools/run-smoke.ps1" -WaitSec 300   # long window (Ed25519 big-number verification is slow under TCG)
```

Logs: `logs\smoke-N.log` (kernel serial) + `logs\tls_srv.smoke.out` (authoritative TLS server output).

## 4. Smoke Assertion Baseline (PASS when present)

| Assertion line | Meaning |
|---|---|
| `crypto: AES-128 FIPS C.1 OK` | AES primitive passes FIPS 197 Appendix C.1 |
| `crypto: SHA-256 vector OK` | SHA-256 passes standard vectors |
| `rsa: RSA-2048 SHA256 verify OK` | RSA-SHA256 signature verification |
| `ed25519: SHA-512 vector + sign/verify + tamper reject OK` | Ed25519 self-check |
| `shan: 0 1 2 3 4 13 shan-ok gfx-ok` | transient-language interpreter + graphics API self-check |
| `lyx: ring3 selftest` → `exit(0x2a)` | native app ring3 full chain (sign→verify→address setup→iretq→user code→syscall exit→reclaim) |
| `tls: E2E OK bytes=175` | **TLS 1.2 client end-to-end closed loop** (ECDHE-RSA-AES128-GCM-SHA256, body contains OK) |
| `play-tips` → `exit(0x54)` | tips-and-tricks transient app (independently preinstalled, Ed25519-signed .lyx into embed) |
| `>> SMP OK: all online CPUs busy` | SMP 4-core measured (per-CPU worker count ≥1000) |
| `vfs: root on /dev/sda OK` (real-disk mode) | LFS real-disk persistence |

## 5. Manual TLS Comparison (no QMP)

```powershell
& "tools/run-manual-tls.ps1"     # 120s no probe; log logs/manual-tls.log
```

Authoritative server reference implementation `tools/tls_server.py` (pure python: AES-FIPS 197 / GCM-NIST SP 800-38D /
TLS 1.2 record layer), prints `SEND-PROTECTED`/`RECV-PROTECTED` for comparison against the kernel.

## 6. Test Matrix (current state)

| Domain | Verification | Status |
|---|---|---|
| Boot | PVH → long mode → kernel_main | PASS |
| Memory | frame allocator + PML4 paging + per-process independent address space (CR3 switch) | PASS |
| Scheduling | preemptive + TCB + stack canary; SMP 4 cores (IPI + spinlock) | PASS |
| Crypto | SM2/SM4 (national cipher) + Ed25519/SHA-512 + RSA (Montgomery) + AES-GCM | PASS |
| Network | e1000 + ARP/IPv4/ICMP/UDP/DNS/TCP/HTTP + **TLS 1.2** | PASS (E2E OK) |
| File | LFS real-disk persistence (across reboot) | PASS |
| App | .lyx ring3 real process + .lyap transient app + three-state verification gate | PASS |
| Desktop | window/taskbar/Start menu/animation (short, non-modal) | PASS |
| Browser | lightweight self-built renderer + CSS subset + CSP; TLS wiring is the next step | 🔶 Partial |
| OAuth2 | device code/polling/userinfo session; `<local-oauth-proxy>` pending implementation | 🔶 Partial |

## 7. Known Unimplemented (consistent with WHITEPAPER/ROADMAP)

DHCP, TCP server listen, browser https wiring (TLS_HTML placeholder page replacement, /etc/tls certificate loading),
SLAB allocator, component-process isolation, sound card/BT/network file sharing, formalized init/cgroup/cron/ntp/dbus/pm/udev.

## 8. Environment Notes

- In headless mode mouse click injection is unavailable (QEMU has no display); it can be tested on a display environment (`-display` window).
- Under TCG, Ed25519 large-message verification (8223B) is slow (~5–15 minutes); use the long-window smoke (`-WaitSec 900`).
- Official QEMU version differences: e1000 TX DD writeback compatibility on non-tag versions is pending comparison (conclusion: version difference, not a code error).
