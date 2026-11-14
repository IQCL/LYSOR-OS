# LYSOR OS System Architecture

> Language: English · [中文](../ARCHITECTURE.md)

## Layered Overview (Microkernel Red Line)

```
┌────────────────────────────────────────────────────────┐
│ User mode / shell (single binary, multi-threaded)      │
│   desktop / wm / apps / tty / uservice / snapapp        │
│   All graphics calls go through the gfx KC; no direct    │
│   framebuffer access                                    │
├────────────────────────────────────────────────────────┤
│ KC (kcomponent) = optional in-kernel component, residing │
│ in kernel shared memory                                 │
│   graphics component (graphics subsystem: sole render exit)      │
│   crypto component (national dual track + Ed25519, optional)│
│   Private dynamic stack + independent fault domain +     │
│   policy enable/disable (next reboot takes effect)       │
│   Hot-plug prohibited; fault policy:                    │
│   capture → disable → restart loader → persist          │
├────────────────────────────────────────────────────────┤
│ Microkernel TCB (minimal, formally verifiable)          │
│   interrupt/exception, scheduler, virtual memory, IPC,  │
│   syscall, block-device HAL                             │
└────────────────────────────────────────────────────────┘
```

## Microkernel (TCB, Minimal Non-Removable Part)

- Interrupts/exceptions: IRQ dispatch, page fault, divide-by-zero, privilege violation
- Scheduler: PIT 100Hz preemptive round-robin, TCB[16], stack canary
- Virtual memory: PML4, bitmap frame allocation, map_page/invlpg
- IPC: message port (Channel A) + shared-memory whitelist (Channel B)
- Real syscall: INT 0x80 trap gate, `write_volatile` writes back rax
- Block-device HAL: ATA PIO + LFS real disk

## KC (kcomponent) Layer (Optional Components That Do Not Pollute the Microkernel)

| Component | slot | Contents |
|------|------|------|
| crypto component | 0 | National SM2/SM3/SM4 (preferred) + Ed25519 dual track, self-check + tamper reject |
| graphics component | 1 | Graphics subsystem: 16-item API (clear/fill/text/rect/rrect/line/pixel/wallpaper/blit…), the sole graphics exit for desktop/window/app |

### KC Fault Isolation and Fault Policy

1. ISR captures a KC-domain exception (when CURRENT_KC is valid)
2. Policy marks `-1` (fault-locked, cannot be re-enabled)
3. Loader restarts (normal context) and persists uniformly to `/etc/kcomp.conf`
4. Enable/disable takes effect on the **next reboot**; hot-plug prohibited

## Adaptive Resource Allocation

| Resource | Policy |
|---|---|
| Physical memory | `ram=NNN`(MiB) boot parameter → fw_cfg RAM_SIZE (≥32MB) → CMOS 0x35/0x36 (extended >16MB) → 256MB default |
| KC stack | The frame allocator allocates 4 pages on demand at registration, mapped to `0xFFFF800000400000 + slot*16KB`, with a 16-byte guard left at the stack top; unmap + return on unregistration |
| Thread stack | TCB fixed 4 pages/thread (on-demand allocation in later versions) |

## User Mode / Shell Layer

> Target layering: the services below are user-mode / trusted shell processes; app processes run ring 3 in independent address spaces. In the current build the shell and built-in apps are still linked into the kernel image. Migration proceeds in stages: A — expose the user-mode GUI call surface; B — move apps out one by one as signed packages; C — slim the kernel (see "Preinstall & Packaging Policy" and "Known Boundaries").

| Service | Module |
|------|------|
| Desktop shell | desktop (taskbar/Start Menu/context menu/animation/power, real input routing) |
| Window management | wm (hit test/focus/draw API/animation tick/drag; all drawing forwarded to the gfx KC) |
| System applications | apps (10 applications, all real data) |
| Terminal | tty (real command set: ls/cd/pwd/cat/mkdir/rm/run/ps/kcmd/echo/date/…) |
| Component signing | sig (SM2 national track + Ed25519 dual-track verification) |

### Preinstall & Packaging Policy

- **Small, important** apps (lightweight utilities) ship as **signed application packages** in the system's application partition alongside the image; they remain user-mode programs and are not compiled into the kernel base as kernel code.
- **Large, low-frequency** apps are pulled from the server on first use, written to the app directory and registered after the install gate verifies the signature and a permission second confirmation. The install chain (download → verify → copy → register permissions → rollback on failure) is always retained.
- The kernel base and KCs carry no application business logic; app icons, wallpapers, font subsets and other assets ship with their app package or a separate resource package, not compiled into the kernel ELF.

## Graphics Call Chain (Sole Exit Principle)

```
app/desktop → gfx graphics API (forwarded) → kcomponent call (slot, idx, regs)
             → graphics component (private stack) → rasterize/draw → FB
```

Applications and the desktop are **forbidden** to write the framebuffer directly; wallpaper drawing also goes uniformly through gfx (`blit_wallpaper_at` already resides on the KC side).

## Real Data Chain (No Stubs)

- Task manager ← `ly_sched_list` (real TCB table + real tick count)
- Settings Storage ← `ly_lfs_stats` (real superblock usage)
- Registry editor ← real LFS `/registry/...` directory tree
- File manager ← `ly_vfs_list` real directory traversal
- Clock ← CMOS RTC (0x70/0x71, BCD + century register), 40px vector font
- Terminal ← `ly_term_exec` real command execution + serial capture hook echo

## Asset Artwork

- Brand icon and wallpapers are user-provided, converted directly by scripts (alpha channel + proportional cover-crop, RGB888), no OCR;
- Font: an embedded SIL OFL 1.1 open-source vector font, cmap4+cmap12 full UTF-8 coverage, Chinese is a first-class rendering citizen.

## Document Index

- `APP_DEV_GUIDE.md`: application development and rendering/animation integration guide
- `WM_API.md`: window manager API
- `XMLUI_SPEC.md`: declarative UI spec
- `../LFS_SPEC.md`: lightweight file system format (no journaling)
- `LYAP_MANIFEST.md`: transient app package format
- `TESTING.md`: verification flow and boot anchors

## Known Boundaries (Honest Statement)

- Network: e1000 driver + ARP/IPv4/ICMP/UDP/DNS/TCP/HTTP client + **TLS 1.2 client** (smoke `tls: E2E OK bytes=175` passed); DHCP/TCP server listen/browser https wiring pending implementation
- `ly_exec_lyx` is already a real ring 3 process (independent address space + CR3 switch + per-frame recovery), not run directly in kernel context
- Kernel/user address-space separation and SMP 4-core testing are implemented (see ROADMAP.md)
- init/auth/cgroup/cron/ntp/dbus/pm/udev are framework logs (ready/starting)
- The mouse click/drag path code has landed (hit_test/DRAG_WIN); under QEMU without display, HMP mouse injection produces no aux bytes (environment limit); only the keyboard path is empirically verified; the real-machine path awaits verification
- **Layering migration progress (honest statement)**: the ring 3 native process loader is already usable (independent address space + CR3 switch + per-frame recovery), but the window/draw/input call surface for user-mode apps is not yet exposed. Built-in apps and the shell are still linked into the kernel image in the current build; once that call surface lands, they move out one by one into signed packages bundled in the image or pulled from the server, and the kernel base does not grow with the app catalog.
