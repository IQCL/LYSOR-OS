# LYSOR OS Development Roadmap (updated 2026-10-24)

> Language: English · [中文](../ROADMAP.md)

## Completed (all-green verified)

### Phase 1 — Kernel Base ✅
- [x] PVH boot → long mode (GDT/IDT 256 gates/serial)
- [x] physical memory bitmap + PML4 virtual page tables
- [x] PIT 100Hz preemptive scheduling + stack canary (armed per thread)
- [x] dual IPC channels + whitelist
- [x] real syscall (INT 0x80, open/write/ipc/yield/ENOSYS self-check)
- [x] dual-track crypto kcomponent: national cipher SM2/SM3/SM4 (GB/T vectors) + Ed25519 (RFC 8032); **both tracks parallel, optional; the resident kcomponent does not pollute the microkernel**

### Phase 2 — Graphics Desktop ✅
- [x] stdvga real initialization: PCI BAR + Bochs VBE 800x600x32 + LFB mapping
- [x] wm window manager + drawing API + Bresenham
- [x] real input routing (PS/2 keyboard full event scancodes + CapsLock/Win/Alt/F4/F10/arrows/E0; PS/2 mouse aux-only pump checks bit5 first to prevent swallowing keyboard bytes)
- [x] Win11-style desktop (centered taskbar + logo bitmap + PINNED + RTC clock)
- [x] Start menu (3×3 rounded tiles + search box + user/power + keyboard navigation + slide-up animation)
- [x] Shift+F10 context menu / window scale-in animation / titlebar drag / Alt+F4 shutdown (ACPI S5 + 8042 fallback)
- [x] personalized wallpaper (two horizontal/vertical user assets, switchable in Settings Personalization)
- [x] vector font: LXGW WenKai (OFL 1.1) embedded + TrueType rasterization + full UTF-8 cmap (NUL terminator bug fixed)

### Phase 3 — System Software ✅ (against the Windows system configuration tool checklist + user-named items, 10 total)
- [x] Task Manager (real TCB/tick)    [x] Registry Editor (real LFS tree)
- [x] Control Panel (app tile grid)     [x] Settings Center (About/Storage/Display/Personalization)
- [x] Notepad (LFS persistence /home/user/notes.txt)
- [x] Calculator (ACC/OP/CUR state machine + keyboard/grid click, 10 digits pixel-perfect upright verified)
- [x] Clock/Calendar (CMOS RTC + 2026-10 calendar)
- [x] Paint (freehand draw + palette)   [x] File Manager (real VFS directory tree)
- [x] Terminal (real tty command set + serial capture echo)
- [x] desktop clock widget (auto-enabled at boot)

### Phase 4 — Persistence ✅
- [x] ATA PIO real block device + LFS 64MiB disk write
- [x] fsck repair (load_bitmaps before fsck — root cause of the boot29 corrupted disk)
- [x] cross-boot persistence verification (bootcount increment + file round-trip + directory intact)

### Phase 5 — Desktop Experience Refactor ✅ (user assets + empirical closed loop)
- [x] user-rasterized logo `path2.png` → transparent + LANCZOS → embedded icon resource (no OCR, no shape splitting)
- [x] horizontal/vertical wallpaper cover-crop → embedded wallpaper resource
- [x] Start menu keyboard navigation (arrow keys + Enter to open app, scan_sel pixel-verified)
- [x] context menu 5 items (Terminal/Settings/Personalization/Power off/Restart)
- [x] shutdown chain verified: `sendkey alt-f4` combo → ACPI S5 → 8042 fallback → QEMU exit (boot78/85/90)
- [x] Uptime NUL terminator fix (8888 string → single digit, verified boot89)

## In Progress / TODO

### Network Stack
- [x] e1000 NIC driver (MMIO polling model, QEMU user-net power-on, gateway/DNS auto-config)
- [x] ARP (request/cache/reply), IPv4 send/receive/checksum, ICMP echo, UDP/DNS client, TCP client (three-way handshake/ACK/FIN/simple retransmission), HTTP/1.1 client (GET/POST, double decode, 1-hop redirect)
- [x] **TLS 1.2 client** (ECDHE-RSA-AES128-GCM-SHA256: RSA-SHA256 verify → PRF key derivation → GCM record AEAD; smoke `tls: E2E OK bytes=175` passed, compared against the pure-python authoritative server implementation)
- [ ] browser https wiring (TLS_HTML placeholder replacement, /etc/tls certificate loading), DHCP auto-acquire, TCP server listen, e1000 TX descriptor DD writeback compatibility on non-tag QEMU versions

### User-Mode Services
- [x] `ly_exec_lyx` real process loading (independent address space + ring 3, replacing direct in-context kernel run)
- [ ] init PID1 real service management (currently framework log)
- [ ] formal implementation of auth/cgroup/cron/ntp/dbus/pm/udev
- [x] kernel/user address space separation (per-process independent page table root + CR3 switch + TSS/ring3 + per-frame reclaim on exit)

### System Software Enhancements
- [ ] window scaling, multi-window concurrency
- [ ] notepad multi-line scrolling, calculator scientific mode
- [ ] Settings center brightness/resolution hot-switch (VBE reset)
- [ ] mouse click/drag path real-machine verification (under QEMU no-display, HMP mouse injection produces no aux bytes; environment limitation)

### Low Level
- [x] SMP multicore + spinlocks (delivered 2026-10-21: AP woken via LAPIC IPI, per-CPU independent TSS/GS_BASE/local IDT, BSP PIT tick sends a fixed IPI driving AP scheduling; TCB_LOCK spinlock protects the TCB table; `-smp 4` measured 4 cores fully parallel (per-CPU worker count 210k+), single-core no regression, multicore BSOD forensic verification passed)
- [x] kernel heap allocator (first-fit free list + boundary tags, `ly_heap`)
- [ ] SLAB allocator (optimize the small-object path based on the existing kernel heap)
- [ ] sound card/BT
- [ ] network file sharing (NFS/SMB)

## Verification Baseline (boot90, 2026-10-18)
```
rtc: 2026/10/18 08:21
DISK PERSISTENCE VERIFIED (cross-boot)
desktop: shell ready (Win11 style, user logo + wallpapers)
desktop: shell loop started (real input routing)
apps: Settings opened            (keyboard navigation verified)
desktop: Alt+F4 -> shutdown       (ACPI S5 + 8042 fallback)
SHUTDOWN_EXITED: True            (QEMU exit verified)
```

## SMP Verification Baseline (-smp 4, 2026-10-21)
```
>> spawning SMP per-CPU workers...
   sched: created tid=2..5 "smp_worker" aff=cpu0..cpu3
>> SMP verification: per-CPU worker counters (after 5s)
   cpu0 counter=243778 OK
   cpu1 counter=223511 ticks=3 OK
   cpu2 counter=260877 ticks=3 OK
   cpu3 counter=217199 ticks=3 OK
>> SMP OK: all online CPUs busy
```
- Single-core regression: boots normally without `-smp`; SMP verification also passes on a single core.
- Multicore BSOD forensic: the `smp_bsod_test` feature triggers #PF, and [BSOD] vec/rip/CR2/CR3/RSP are printed in full.
