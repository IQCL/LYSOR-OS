# LYSOR App Package (.lyap) Manifest Specification

> Language: English · [中文](../LYAP_MANIFEST.md)

## 1. Overview

`.lyap` is the native application package format for LYSOR OS.
It is a container with a root 256-byte manifest header describing the
application, its permissions, resources, and signature.

## 2. File layout

```
[256-byte manifest header][resource 0][resource 1]...[resource N]
```

The manifest header is `LyapManifest` (256 bytes, packed, repr(C)):

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0x00 | 8 | magic | Must be `0x4B47505041594C` ("LYAPPKG", little-endian u64) |
| 0x08 | 64 | app_name | Null-terminated app name |
| 0x48 | 16 | version | Null-terminated version string (e.g. "1.0.0") |
| 0x58 | 4 | perms | Permission bitmask (see below) |
| 0x5C | 4 | resource_count | Number of resources following manifest |
| 0x60 | 64 | entry | Path to entry executable (e.g. "/bin/main.lyx" or "shan:main.sl") |
| 0xA0 | 1 | algo | Signature algorithm id: 0 = SM2 (national cipher preferred), 1 = Ed25519, 0xFF = unsigned |
| 0xA1 | 64 | sig | 64-byte raw signature over manifest[0..160] |
| 0xE1 | 31 | (reserved) | Zero |

**Signature layout changed** (old 32-byte `sig`/`pubkey` stub fields are
obsolete): the signed region is manifest bytes `[0..160)` (`LYAP_SIGNED_LEN`),
the algorithm byte sits at 160, and the 64-byte raw signature at 161..225.
Verification is real and dual-track (SM2 GB/T 32918.2 / Ed25519 RFC 8032); the
internal implementation is kept private. Unsigned or badly-signed packages are
rejected at parse time, never silently loaded.

Signing procedure (external signing server): see `SIGNING_GUIDE.md`.

## 3. Permission bits

| Bit | Name | Description |
|-----|------|-------------|
| 0 | PERM_NET | Network access |
| 1 | PERM_STORAGE | Filesystem write |
| 2 | PERM_AUDIO | Audio playback/capture |
| 3 | PERM_CAMERA | Camera access |

Applications default to zero permissions; undeclared bits are denied at load
time and cannot be elevated at runtime.

## 4. Manifest extension fields

Declared in the package's `manifest.toml` (mapped into the header resources):

```
layout_path = "/layout/main.xml"   # XMLUI layout file
script_path = "/logic/main.js"     # interpreted logic file
```

## 5. Sandbox extraction

Resources are extracted to `/sandbox/<app_name>/`. Each app runs in its own
isolated directory. No persistence across reboots.

## 6. Loading API

```rust
use lysor::lyap;
let manifest = lyap::lyap_parse(package_image, package_len)?;
// Flow: parse → magic → dual-track signature verify → perms → sandbox → run entry.
```

## 7. Instant app script semantics (v2, tap-to-run)

An instant app package sets its `entry` field to `shan:main.sl` (the `shan:`
prefix denotes a Shan-language script entry):

- At load time, the `main.sl` resource is extracted to
  `/sandbox/<app>/main.sl`;
- Tapping the app (Start menu / Shan Run launcher) →
  `lyap::lyap_launch_script(app, "shan:main.sl", out)` → the kernel's built-in
  Shan interpreter **executes it directly, with no installation and no
  compilation**;
- The language specification is in `../SHAN_LANG.md` (a Python-like subset,
  purely interpreted, with built-in safety limits);
- Signature rules are identical to v1: dual-track verification over the first
  160 manifest bytes (SM2 national cipher preferred / Ed25519); an unsigned
  package with `algo=0xFF` is restricted to developer sessions; `Bad` is never
  admitted;
- The Shan IDE (Control Panel → Shan IDE) provides an integrated workflow for
  editing, syntax checking, trial running, and packaging:
  `lyap::lyap_pack_unsigned(app_name, script, out)` generates an unsigned
  `.lyap` (algo=0xFF); after the external signing server signs it with
  `tools/sign_lyap.py`, it can be distributed.

Detection: `lyap::lyap_is_script_pkg(&manifest)` returning true means this is
an instant app script package.
