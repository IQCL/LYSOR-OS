# LYSOR OS App Development Guide (APP_DEV_GUIDE)

> Language: English · [中文](../APP_DEV_GUIDE.md)

This guide targets application developers: how to write, package, and run **native apps (`.lyx`)** and **transient apps (`.lyap`)** on LYSOR OS.

## 1. Environment Setup

```bash
# Rust (x86_64-unknown-none target)
rustup target add x86_64-unknown-none

# QEMU (run/debug)
# obtain the SDK (includes the lybuild / lyap-pack packaging tools)
```

## 2. Two App Types

| | Native app | Transient app |
|---|---------|--------|
| Format | `.lyx` (native binary) | `.lyap` (container package) |
| Entry | Compiled native code | `.lyx` entry + XMLUI layout + logic script |
| Lifecycle | Installed to `/bin`, persistent | Loaded and run on demand, reclaimed on close, not persisted to disk |
| UI | Hand-drawn via WM/GFX API | Declarative XMLUI layout (optional) |
| Spec | See §3 | See [LYAP_SPEC.md](LYAP_SPEC.md) |

## 3. Native App: LYX Format

LYX ("LYX1") is the native executable format of LYSOR OS (analogous to .exe / ELF):

```
[ Header 64B ][ .text ][ .rodata ][ .data ][ algo 1B ][ sig 64B ]
```

- magic = `0x4C595831` ("LYX1"); the header structure `LyxHeader` is 64 bytes (fields see the app loader public contract)
- **Signature at the file tail**: 1-byte algorithm identifier (0 = SM2 national track, 1 = Ed25519) + 64-byte signature; the signed content is all bytes before the file tail
- The loader mandatorily verifies: illegal magic, too-new version, text/data over limit (1MB), unknown algorithm, or **verification failure all reject loading**

### 3.1 First Window Program

```rust
#![no_std]
#![no_main]

// SDK module: wm (provides ly_wm_*, LyInputEvent, LyColor)

#[no_mangle]
pub extern "C" fn _start() -> ! {
    // create a 400x300 window
    let win = wm::ly_wm_create("Hello", 100, 100, 400, 300).unwrap();

    // client-area drawing (goes through the GFX component; direct framebuffer write prohibited)
    wm::ly_wm_rect(120, 150, 160, 80, LyColor::accent());
    wm::ly_wm_text_sz(150, 180, "Hello LYSOR!", 18, LyColor::text());

    // event loop
    loop {
        if let Some(ev) = wm::ly_wm_poll_input() {
            match ev {
                LyInputEvent::Key(code) => { /* keyboard */ }
                LyInputEvent::MouseMove(x, y) => { /* hover */ }
                LyInputEvent::MouseClick(x, y, btn) => { /* click */ }
            }
            wm::ly_wm_dispatch(ev);
        }
    }
}

#[panic_handler]
fn panic(_: &core::panic::PanicInfo) -> ! {
    loop { unsafe { core::arch::asm!("hlt"); } }
}
```

### 3.2 Compile and Package

```bash
# compile into .lyx with the SDK's lybuild (header generated automatically and wired to the signing tool)
lybuild hello.rs -o hello.lyx

# after installing to the system /bin, it can be run
# system terminal: run hello
```

Signing requirement: the `.lyx` tail must carry a valid developer signature (dual track: SM2 preferred / Ed25519). The signing tools and developer certificates are managed by the SDK / release flow.

## 4. Transient App: LYAP Package

Transient apps suit lightweight utility programs: declarative XMLUI layout + interpreted logic, reclaimed on close.

```bash
# 1. write the package directory (manifest.toml + layout/main.xml + logic/main.js)
# 2. package
lyap-pack myapp/ -o myapp.lyap
# 3. load from the system terminal
install myapp.lyap
```

The complete package format, permission bits, and verification semantics are in [LYAP_SPEC.md](LYAP_SPEC.md); XMLUI tags are in [XMLUI_SPEC.md](XMLUI_SPEC.md).

## 5. System Service API Overview

All system capabilities available to apps (docs are in this repository's docs/):

| Capability | API | Doc |
|------|-----|------|
| File read/write | INT 0x80 `open/read/write/close` | [SYSCALL_API.md](SYSCALL_API.md) |
| Inter-process communication | `ly_chan_*` (message) / `ly_shm_*` (shared-memory whitelist) | [IPC_API.md](IPC_API.md) |
| Drawing | `ly_gfx_*` (sole exit, 16 items) | [GFX_API.md](GFX_API.md) |
| Window | `ly_wm_create/move/focus/destroy/poll_input/…` | [WM_API.md](WM_API.md) |
| Yield scheduling | INT 0x80 `sched_yield` | [SYSCALL_API.md](SYSCALL_API.md) |

### 5.1 Calling Conventions and Error Handling

- **Syscall ABI**: `INT 0x80`; rax = syscall number, rdi/rsi/rdx = arguments; returns `isize`, ≥0 on success, negative error code on failure; an unknown number returns `-38` ENOSYS.
- **Syscall numbers**: 1 `open`, 2 `read`, 3 `write`, 4 `close`, 5 `exit`, 10 `ipc_send`, 11 `ipc_recv`, 20 `sched_yield`, 30 `net_socket`, 31 `net_connect`, 32 `net_send`, 33 `net_recv`, 34 `net_close`.
- **Result wrappers**: channel and shared-memory wrapper APIs return `Result<..., &'static str>`; `Err` means the operation was refused. Shared-memory access outside the whitelist returns `Err("whitelist denied")`.
- **Message format**: `LyMsg` (repr(C)): `src_tid: u32, dst_tid: u32, len: u32, data: [u8; 128]` (MSG_SIZE=128). `owner_tid=0` opens an open channel; `dst_tid=0` accepts any receiver.
- **Input events**: `LyInputEvent::Key(u8) | MouseMove(i32, i32) | MouseClick(i32, i32, u8)`; poll with `ly_wm_poll_input()`, dispatch with `ly_wm_dispatch(ev)`.

## 6. Style Rules

- Accent `#2196F3`, background `#F5F5F5`, text `#212121`; corner radius 8px, flat with no shadow
- Pure-black square buttons and default system gray are prohibited
- Text goes uniformly through `ly_gfx_text_sz` / `ly_wm_text_sz` (component-side vector font, full UTF-8)

## 7. Debugging

- Serial output is the primary debug channel: serial log (COM1, QEMU `-serial stdio`)
- The system terminal can run coreutils such as `ls / cat / ps` to inspect state
- Kernel build/run verification see [TESTING.md](TESTING.md)

## 8. Installation and Signing Gate (v0.2)

App loading uniformly goes through the three-state verification path:

| Result | Behavior |
|------|------|
| `Valid` (signature valid) | Install directly |
| `Unsigned` (algo=0xFF, no signature) | Risk dialog; **developer session only** (IQCL `is_dev` + valid `dev_grade`) may "install anyway"; the button is disabled for non-developers |
| `Bad` (signed but verification failed) | Immediate error; **cannot be bypassed in any session** (strictly separated from the Unsigned semantics) |

- Installed registry `/etc/apps.conf`: `name|version|path|signed`, rendered in the Start Menu "Installed" group;
- Developer determination: IQCL login session with `userinfo.is_dev` and a valid `dev_grade` (device-code flow see the network section of [SYSCALL_API.md](SYSCALL_API.md) and whitepaper §4.8);
- Signing tools and key management: signing is completed on an external server (`sign_lyx.py` / `sign_lyap.py`); private keys never enter the kernel or repository — the full procedure is documented in SIGNING_GUIDE.md, and the public repository provides only the interface contract and format specification.

## 9. Sandbox and Permission Boundaries

- Apps default to zero permissions; capability bits bit0 PERM_NET, bit1 PERM_STORAGE, bit2 PERM_AUDIO, bit3 PERM_CAMERA must be declared in the manifest, checked at load time, and cannot be elevated at runtime.
- Transient app sandbox: may draw only its own window; cannot read other windows' pixels; callbacks may call only in-sandbox APIs; out-of-bounds drawing is clipped.
- Lifecycle boundary: native apps install to `/bin` and persist; transient apps are loaded on demand, run in a sandbox directory with minimal permissions, and are reclaimed on close without persisting to disk.
