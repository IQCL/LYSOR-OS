# LYSOR OS Developer Guide v1.0

> Language: English · [中文](../DEVELOPER_GUIDE.md)

> Companion: `WHITEPAPER.md` (architecture whitepaper), `SIGNING_GUIDE.md` (verification system),
> `../SHAN_LANG.md` (Shan language spec), `LYAP_MANIFEST.md` (transient app package format),
> `../BROWSER_PLAN.md` (browser/WebView selection), `../PUBLIC_SYNC.md` (public repo policy).

## 0. System Layering (Required Reading for Developers)

LYSOR OS is a general system that "does not stay compatible with other people's software": **all APIs are proprietary**, and no third-party compatibility layer is provided. Code is divided into four layers; migration or new software **may only enter UC or ship as a preinstalled native app**, and must not be stuffed into the kernel or a KC.

| Layer | Location | Responsibility | Auditability |
|----|------|------|----------|
| Kernel | root modules (main/wm/gfx/sched/exec…) | scheduling, memory, interrupts, graphics, process/thread, verified loading | minimum trusted set; changes must align with the whitepaper |
| KC (kernel component) | kernel component layer | **only speed-sensitive base libraries** (crypto, font, vfs primitives…) | lean and auditable; bloat prohibited |
| UC (user component) | apps/services (native `.lyx` / transient `.lyap`) | **main migration battlefield**: rewrite software as real apps on the proprietary APIs | arbitrary extension, no kernel touch |
| Preinstalled software | `/apps/` (This PC/network/file manager/settings/app store…) | ships with the system, but **software, not kernel**, independently signed and uninstallable | decoupled from the kernel |

**Hard rules**:
- A KC only takes base libraries (speed-sensitive, widely depended on); otherwise panic-level error handling;
- UC carries all business software; preinstalled software = native apps, just preinstalled by the system;
- Migrating software = rewrite with the proprietary APIs; **compatibility layer prohibited** (no translation, no emulation of third-party calls).

## 1. Native App Development (Compiled Language, Rust)

Native apps **do not support the Shan language**; only compiled languages are accepted; required runtime dependencies must be **packaged in**.

### 1.1 SDK (Host-Side Toolchain)

```
sdk/            # lyx-sdk: no_std Rust native app SDK
  Cargo.toml    # crate linked into the .lyx image
  linker-lyx.ld # LYSOR image linker script
  src/lib.rs    # app entry macro + syscall wrappers (proprietary APIs)
examples/lyx_hello/   # minimal native app example (ring3 self-check same source)
tools/lyx_build_app.ps1  # one-click build: cargo → .lyx image
tools/lyx_build.py       # image post-processing (layout/alignment/ELF .rela relocation)
tools/sign_lyx.py        # signing (server side)
```

Build flow:
```
tools/lyx_build_app.ps1 <app-dir>      # produces embed/<app>.lyx (unsigned image)
python tools/sign_lyx.py <app>.lyx <out>.lyx <private-key> 0   # SM2 national track
python tools/sign_lyx.py <app>.lyx <out>.lyx <private-key> 1   # Ed25519
```
- Signing algorithm: algo=0x00 SM2 (GB/T 32918.2, SM3+ZA default ID `1234567812345678`, raw r‖s 32+32 big-endian); algo=0x01 Ed25519 (raw 64B).
- Private keys are **stored only on the signing server** (chmod 600); the kernel holds only the public-key certificate table (`ly_cert_add`, 8 slots, several each for the SM2 track and the Ed25519 track).
- Loading gate: `ly_exec_lyx` → real dual-track verification → failure rejected (Bad never passes).

**Address model contract (ring3 high region, settled in smoke-82)**:
- Link base **0** + app-level `relocation-model=pic` (`examples/<app>/.cargo/config.toml`): code references to rodata/data are RIP-relative (automatically correct at runtime).
- Data segment pointers are relocated by `lyx_build.py` per the ELF `.rela` plus `USER_BASE+LYX_OFF(96)` (RELATIVE=r_addend / R_X86_64_64=sym+addend; the text segment starts at file_offset 96).
- **Cannot link to USER_BASE**: under the static model rodata absolute addresses are bare offsets (ring3 #PF CR2=0x101B verified), and a high base triggers rust-lld `R_X86_64_32S out of range`.
- **`cargo clean` mandatory**: linker.ld / .cargo config changes do not trigger relinking (`Finished in 0.06s` is a false success; embed still holds the old image — verify by byte-level read).
- The kernel syscall pointer check `user_ptr` admits `USER_BASE..USER_STACK_TOP` (lyx apps run in the 0x400000000000 high region, not legacy low memory; see §1.2).
- New/old image identification: the PIC version has `lea rsi,[rip+...]` (RIP-relative) at 0x130; the old static defective version contains the bare offset imm32=0x101B.

**Preinstalled app demo (power-user tip)**: `examples/lyx_tips/` is an independently preinstalled native app — the SDK uses only `ly_open/ly_read/ly_write/ly_close/ly_exit`; at runtime it reads the installed list `/etc/apps.conf` and writes `/tmp/tips.txt`, with exit code `0x54` (84, 'T'=Tips) for the smoke assertion. Preinstall chain: build → Ed25519 signing → `include_bytes!(embed/lyx_tips_selftest.lyx)` into the kernel image → loaded and executed at boot via `lyx_tips_selftest()`. Smoke assertions (dual anchor): `selftest PROCESS started tid=10` → `exit(0x2A)` (ring3 self-check same-source hello) + `play-tips PROCESS started tid=11` → `exit(0x54)`. **New preinstalled apps follow these three steps** (source / signed image / app loader load entry); after verification passes, they enter the smoke baseline assertion table.

### 1.2 Native App System Calls (Proprietary APIs)

See the SDK syscall wrapper module (exit / serial / vfs read-write…).
- Calling convention: `int 0x80`, rax=nr, rdi/rsi/rdx=params; `ly_exit(code)` must use `sc3(5, code, 0, 0)` to pass the exit code explicitly (sc0(5) drops the param → kernel log `exit(0x0)`).
- Pointer param check: the kernel `user_ptr` admits `p < 0x4000_0000` (legacy low-memory identity map) or `USER_BASE..USER_STACK_TOP` (lyx app high region, including image and private user stack).

Adding a syscall = kernel `syscall` entry + SDK wrapper + documentation, three steps in sync.

### 1.3 Packaging as a Transient App (Compiled Artifact Entry)

To bring a compiled language into a transient app: put `main.lyx` as an in-package resource, manifest `entry = "bin:main.lyx"`.
- Loading: `lyap::lyap_launch_bin` → read `/sandbox/<app>/main.lyx` → `ly_exec_lyx` (same loader, same dual-track verification as native apps);
- Distribution: on ShanRun start, `lyap::lyap_launch` auto-prefers `main.lyx` → otherwise `main.sl`;
- Precompilation: transient apps allow precompiled artifacts for speed (same bin: path).

## 2. Transient App Development (Shan Language / Embeddable Rust)

A transient app = mini-program semantics: **open-and-use, no installation, at most precompiled**.

### 2.1 Shan Language (`../SHAN_LANG.md`)

- Python-like subset, **optional parentheses** (`if a < 2 {`, `print "hi", i;`);
- **Native graphics**: `cls/px/rect/line/text` write directly to the canvas (256×192), window blit to screen, no third-party annotation library; `print` output is retained in the output area;
- Safety limits: step budget, call depth 15, token 512, string pool 1024B, source ≤8KB.

### 2.2 Transient App Embedded Rust (Compiled)

- Compile the Rust `.lyx` as a package resource, `entry = "bin:main.lyx"` (see §1.3);
- Runtime dependencies must be packaged into the package (SDK static link, no external DLL concept).

### 2.3 JS/TS (Interpreted, Planned)

- A matching interpreter is required to enter transient apps (the Shan interpreter already exists; JS interpreter selection see `../BROWSER_PLAN.md` §4, MIT/Apache-2.0 lightweight engine; after integration JS/TS can be compiled to bytecode and precompiled into the package).

## 3. IDE (Shan IDE, Loginable)

The built-in Shan IDE (10th tile of the control panel) reuses the existing IDE with added features; four tabs (F10 cycles):

| Tab | Function |
|----|------|
| 0 Edit | edit `main.sl` (Shan source); Tab syntax check; Save writes to disk |
| 1 Run output | canvas (draw graphics) + print text output |
| 2 Signing params | App id (dev id) + algo (left/right toggle SM2/Ed25519) |
| 3 Native toolchain | native app (.lyx) build/sign/install guidance; dev id + algo toggled on the same page |

- Packaging gate: `Pack` requires `auth_is_developer()` (`userinfo.is_dev` plus a valid `dev_grade`);
- Native app: `tools/lyx_build_app.ps1` (host build) + server signing → install/package.

## 4. Verification System (`SIGNING_GUIDE.md`)

- Dual-track real verification: SM2 national preferred / Ed25519 backup; private keys server-only;
- Install three states: Valid (signature passes) / Unsigned (algo=0xFF, passed only for developer sessions) / Bad (always rejected);
- KC/.lykc has no `allow_unsigned`;
- Tools: `sign_lyx.py` (native/.lykc), `sign_lyap.py` (transient package), `ed25519.py` (pure-python signing chain).

## 5. App Store and Software Library (Configuration Guide)

### 5.1 App Store (System Preinstalled Software)

The app store is a **preinstalled native app** (not the kernel): list, search, install entry. Install source = software library download address (`.lyap`/`.lyx` signed package) → verify → install → register `/etc/apps.conf` (line format `name|version|path|signed(0/1)`).

### 5.2 Software Library Configuration (User-Provided Download Address)

The software library configuration is governed by this section; there is only one config point:

```
tools/app_store.conf (or the same source as /etc/apps.conf)
format:
[store]
base_url = <user-provided download address, replace this line>
```

- After the user provides the download address, replace it into `base_url` above;
- The store fetches the directory page `index.json` (fields: name/version/entry/bin|shan/url/algo/dev_id) → check → download `.lyap`/`.lyx` → verify → install;
- **Before an address is provided, the store shows "software library not configured"**; no default value is invented.

## 6. Public Repo Policy (`../PUBLIC_SYNC.md`)

- The public repo holds only the **minimum trusted set**, not all kernel code;
- Privacy-sensitive code is all instrumented (public code matches the private version; not running through after instrumentation is expected);
- Private keys, certificate seeds, and internal-address files are **prohibited from the repository** (red line listed in .gitignore).

## 7. Document Sync Rules

- The whitepaper (`WHITEPAPER.md`) and implementation have **zero divergence**: any architecture/API change must sync the whitepaper + this guide + the corresponding spec (SHAN_LANG / LYAP_MANIFEST / SIGNING_GUIDE);
- New syscall/builtin/format field = three-place sync (code, spec, guide) + self-check;
- Verification: `cargo build --release` 0 warning → QEMU smoke (self-check sequences see the respective docs).

## 8. Common Command Quick Reference

```
cargo build --release                          # build (0 warning gate)
qemu-system-x86_64 -kernel target/x86_64-unknown-none/release/lysor-os ^
  -m 256 -smp 4 -no-reboot -drive file=tools/disk.img,format=raw,if=ide,index=0 ^
  -device e1000,netdev=n0 -netdev user,id=n0 -display none ^
  -serial file:logs/smoke.log -monitor none    # smoke (serial log)
python tools/sign_lyx.py in.lyx out.lyx <private-key> 0   # SM2 signing
python tools/sign_lyap.py in.lyap out.lyap <private-key> 1 # Ed25519 signing
python tools/shan_pack.py main.sl out.lyap appname    # local packaging of unsigned transient app
```
