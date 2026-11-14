# LYSOR Instant App Package Format Specification (LYAP_SPEC)

> Language: English · [中文](../LYAP_SPEC.md)

`.lyap` is the native distribution format for LYSOR OS instant apps: a container that carries a `manifest` header describing the application's metadata, permissions, resources, and signature.

## 1. File layout

```
[256-byte manifest header][resource 0][resource 1]...[resource N]
```

Resources are laid out in order according to `resource_count` in the manifest. At load time they are extracted into the sandbox directory `/sandbox/<app_name>/`; each app is isolated from the others, and nothing persists across reboots.

## 2. Manifest header (`LyapManifest`, 256 bytes, packed, `repr(C)`)

| Offset | Size | Field | Description |
|------|------|------|------|
| 0x00 | 8 | magic | Must be `0x4B47505041594C` ("LYAPPKG", little-endian u64) |
| 0x08 | 64 | app_name | NUL-terminated app name |
| 0x48 | 16 | version | NUL-terminated version string (e.g. "1.0.0") |
| 0x58 | 4 | perms | Permission bitmask (see below) |
| 0x5C | 4 | resource_count | Number of resources following the manifest |
| 0x60 | 64 | entry | Path to the entry executable (e.g. `/bin/main.lyx` or `shan:main.sl`) |
| 0xA0 | 1 | algo | Algorithm id: `0x00`=SM2 (national cipher preferred), `0x01`=Ed25519, `0xFF`=unsigned |
| 0xA1 | 64 | sig | 64-byte raw signature over manifest `[0..160)` |
| 0xE1 | 31 | (reserved) | Zero |

> The signed region is the first 160 manifest bytes (`LYAP_SIGNED_LEN`, `[0..160)`),
> covering magic through entry; the algorithm byte sits at 160 and the signature at
> 161..225. The old 32-byte `sig`/`pubkey` stub layout is obsolete.

Additional declared manifest fields (written into the resource area / manifest attached data):

```
layout_path = "/layout/main.xml"   # path to the XMLUI layout file
script_path = "/logic/main.js"     # path to the interpreted logic file
```

## 3. Permission bits

| Bit | Name | Description |
|-----|------|------|
| 0 | PERM_NET | Network access |
| 1 | PERM_STORAGE | Filesystem write |
| 2 | PERM_AUDIO | Audio playback/capture |
| 3 | PERM_CAMERA | Camera access |

Instant apps **default to zero permissions**: undeclared bits are all denied. Permissions are checked at load time and cannot be elevated at runtime.

## 4. Signature

- `algo` selects the track: `0x00` SM2 (national cipher preferred) / `0x01` Ed25519 (backup track); `0xFF` means unsigned, allowed only for developer sessions; `Bad` (corrupt signature / illegal algorithm) is never admitted.
- `sig` is a 64-byte raw signature over the first 160 manifest bytes `[0..160)`; developer identity is checked against the system's trusted certificate table.
- **Packages without a signature, or whose signature fails verification, are rejected at load**; they are never silently admitted.

The verification chain reuses the kernel signature verification component: algorithm identifiers and certificate-table semantics match the `.lyx` native app (dual-track SM2 national cipher preferred / Ed25519).

## 5. Loading API (system side)

```rust
use lysor::lyap;

/// Parse the package image and return the manifest (including app_name / perms / entry).
let manifest = lyap::lyap_parse(package_image, package_len)?;
```

Loading flow: `parse → verify signature → permission check → sandbox extraction → launch entry`.

## 6. Packaging

Package with the SDK's `lyap-pack` tool:

```bash
lyap-pack myapp/ -o myapp.lyap
```

Package directory convention:

```
myapp/
├── manifest.toml        # metadata (generates the manifest header)
├── bin/main.lyx         # entry native application (optional)
├── layout/main.xml      # XMLUI layout (optional)
└── logic/main.js        # interpreted logic (optional)
```

Run: load it from the system terminal with `install myapp.lyap`. The instant app is reclaimed when closed; nothing is persisted to disk.
