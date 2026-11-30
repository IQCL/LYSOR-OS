# LYSOR OS Software Signing Guide (External Server Edition)

> Language: English · [中文](../SIGNING_GUIDE.md)

> **Audience**: complete signing and key management for `.lyx` native apps and `.lyap` transient apps on your external signing server.
> **Principle**: private keys exist **only on the signing server**; the kernel, repository, and build machine hold public keys only.
> **Code status**: the verification chain is a fully real implementation (no stubs) — `exec` loading `.lyx` and `lyap` loading transient app packages both go through the signature verification component → crypto component verification (SM2 national-cipher priority / Ed25519 dual track); unsigned files or verification failures are **rejected at load**.

---

## 1. What Is Signed and the Signed Range

### 1.1 Native app `.lyx`

File layout and signed range:

```
┌──────────────────────────────────────────────┬────────┬─────────────┐
│ Header(64B) + .text + .rodata + .data        │ algo 1B│ sig 64B     │
└──────────────────────────────────────────────┴────────┴─────────────┘
 ←──────────── signed payload = file[0 .. len-65] ──────────────→
```

- **Fixed 65-byte trailer**: `algo` (1 byte) + `sig64` (64 bytes), located at the **end** of the file.
- Signed content = **all bytes** of the file after the trailer is removed (`image[0..len-65]`).
- The loader (app loader) reads the algorithm id at `len-65` and the signature at `len-64..len` according to `algo`.

### 1.2 Transient app package `.lyap`

Signature area inside the manifest header (`LyapManifest`, 256 bytes):

```
Offset 0x00 ── 0x9F (160 bytes): signed content (LYAP_SIGNED_LEN)
Offset 0xA0 (160)      : algo, 1-byte algorithm id
Offset 0xA1 ── 0xE0 (161..225): sig64, 64-byte signature
```

- **Signed content = the first 160 bytes of the manifest** (covers magic/app_name/version/perms/entry/resource_count in full).
- A change to packaged resources → re-sign the whole manifest; resources are not signed individually, and their integrity is guaranteed by manifest.entry and the loading flow.
- Parsing and verification: the transient-app load chain (`lyap_parse` → magic check → signature verification component over 160 bytes, algo, sig64).

### 1.3 Algorithm id byte

| algo | Algorithm | Digest | Signature | Priority |
|------|-----------|--------|-----------|----------|
| `0x00` | SM2 (GB/T 32918.2) | SM3 + ZA (default ID `1234567812345678`) | raw `r‖s`, 32B big-endian each | **national-cipher priority** |
| `0x01` | Ed25519 (RFC 8032) | SHA-512 (built-in) | raw 64B (`R‖S`) | backup track |

An unknown algorithm id → the loader rejects outright.

---

## 2. Key Generation (on the signing server)

### 2.1 SM2 (national-cipher track)

```bash
# Private key (PEM, kept offline and secured)
openssl ecparam -genkey -name SM2 -out <sm2-private-key>
chmod 600 <sm2-private-key>

# Export the raw private scalar d (32-byte big-endian, HEX) — keep only for yourself, never enter the kernel/repo
openssl ec -in <sm2-private-key> -text -noout | awk '/priv:/{f=1} f&&/:/{getline; while($0!~/pub:/){gsub(/:/," ");printf "%s",$0; getline}} f&&/pub:/{exit}' | tr -d ' ' > <scalar-hex>

# Export the public key (64-byte x‖y big-endian, HEX) — this value is registered into the kernel certificate table
openssl ec -in <sm2-private-key> -pubout -outform DER \
  | tail -c 65 | tail -c 64 | xxd -p | tr -d '\n' > <public-key-hex>
```

- SM2 public key = uncompressed point `04‖X‖Y` with the `04` prefix removed = **64-byte `x‖y`**.
- These 64 bytes are the certificate table's `key64` (SM2 track).

### 2.2 Ed25519 (backup track)

```bash
openssl genpkey -algorithm ed25519 -out <ed25519-private-key>
chmod 600 <ed25519-private-key>

# Raw 32-byte public key (HEX) — registered into kernel cert table key64[..32]
openssl pkey -in <ed25519-private-key> -pubout -outform DER \
  | tail -c 32 | xxd -p | tr -d '\n' > <public-key-hex>
```

---

## 3. Server-Side Signing Commands

### 3.1 Ed25519 track (simplest, output directly usable)

```bash
# Payload.bin = .lyx with the 65-byte trailer removed (or the first 160 bytes of the .lyap manifest)
openssl pkeyutl -sign -inkey <ed25519-private-key> -rawin -in payload.bin -out sig64.bin
# sig64.bin = 64-byte raw (R‖S), no conversion needed; embed directly into the trailer
```

### 3.2 SM2 track (national-cipher priority, requires DER → raw conversion)

```bash
# -rawin performs GB/T 32918.2 signing over the SM2 key (SM3 digest + default ID 1234567812345678,
# fully matching the kernel SM2 ZA computation)
openssl pkeyutl -sign -inkey <sm2-private-key> -rawin -in payload.bin -out sig.der
```

OpenSSL outputs a DER-encoded `ECDSA-Sig-Value { r INTEGER, s INTEGER }`, which must be converted to a 64-byte raw `r‖s` (32-byte big-endian each, left-padded with zeroes). Use the script below to do it in one step.

---

## 4. One-Click Signing Scripts (run on the server)

### 4.1 `sign_lyx.py` — sign native apps

```python
#!/usr/bin/env python3
"""sign_lyx.py <in.lyx> <out.lyx> <private-key> <algo 0|1>
Sign a .lyx: payload = file with the 65-byte trailer removed, trailer = algo(1B) + sig64(64B).
Depends on: openssl 3.x."""
import subprocess, sys, struct

def sm2_sign_raw(priv: bytes, payload: bytes) -> bytes:
    """SM2 sign and DER→raw(r||s, 32+32 big-endian)."""
    p = subprocess.run(["openssl", "pkeyutl", "-sign", "-inkey", priv,
                        "-rawin", "-in", "/dev/stdin"],
                       input=payload, capture_output=True, check=True)
    der = p.stdout
    # Minimal DER: 30 LL 02 lr r... 02 ls s...
    assert der[0] == 0x30
    i, out = 2, []
    for _ in range(2):
        assert der[i] == 0x02
        ln = der[i + 1]; i += 2
        v = der[i:i + ln]; i += ln
        assert len(v) <= 32
        out.append(v.rjust(32, b"\x00"))   # left-pad to 32B
    return out[0] + out[1]

def ed_sign_raw(priv: bytes, payload: bytes) -> bytes:
    p = subprocess.run(["openssl", "pkeyutl", "-sign", "-inkey", priv,
                        "-rawin", "-in", "/dev/stdin"],
                       input=payload, capture_output=True, check=True)
    assert len(p.stdout) == 64
    return p.stdout

def main():
    src, dst, priv, algo = sys.argv[1], sys.argv[2], sys.argv[3], int(sys.argv[4])
    data = open(src, "rb").read()
    assert len(data) > 64 + 65, "image too small"
    if data[-65] in (0, 1):            # already carries a trailer → strip and re-sign
        data = data[:-65]
    payload = data
    sig = sm2_sign_raw(priv, payload) if algo == 0 else ed_sign_raw(priv, payload)
    open(dst, "wb").write(payload + bytes([algo]) + sig)
    print(f"OK: {dst}  payload={len(payload)}B  algo={'SM2' if algo==0 else 'Ed25519'}")

if __name__ == "__main__":
    main()
```

### 4.2 `sign_lyap.py` — sign transient app packages

```python
#!/usr/bin/env python3
"""sign_lyap.py <in.lyap> <out.lyap> <private-key> <algo 0|1>
Sign a .lyap: signed content = the first 160 bytes of the manifest,
algo written to 0xA0(160), sig64 written to 0xA1..0xE1(161..225).
Depends on: openssl 3.x. (DER→raw logic same as sign_lyx.py)"""
import subprocess, sys
# —— reuse sm2_sign_raw / ed_sign_raw from sign_lyx.py (import from the same directory or copy) ——
from sign_lyx import sm2_sign_raw, ed_sign_raw

LYAP_SIGNED_LEN = 160      # number of bytes covered by the manifest signature
ALGO_OFF = 0xA0            # 160
SIG_OFF  = 0xA1            # 161

def main():
    src, dst, priv, algo = sys.argv[1], sys.argv[2], sys.argv[3], int(sys.argv[4])
    data = bytearray(open(src, "rb").read())
    assert len(data) >= 256, "manifest header incomplete"
    if data[0:8] != b"LYAPPKG":
        # Note: the magic is stored as a little-endian u64 = 0x4B47505041594C; hexdump should show
        # 4C 59 41 50 50 47 4B 00 — i.e. ASCII "LYAPPKG\0"
        pass
    payload = bytes(data[:LYAP_SIGNED_LEN])
    sig = sm2_sign_raw(priv, payload) if algo == 0 else ed_sign_raw(priv, payload)
    data[ALGO_OFF] = algo
    data[SIG_OFF:SIG_OFF + 64] = sig
    open(dst, "wb").write(bytes(data))
    print(f"OK: {dst}  algo={'SM2' if algo==0 else 'Ed25519'}")

if __name__ == "__main__":
    main()
```

### 4.3 Server-side self-verification (verify once yourself after signing)

```bash
# Extract the payload, then self-verify with the public key (Ed25519 example)
openssl pkeyutl -verify -inkey <public-key-hex> -pubin -rawin \
    -in payload.bin -sigfile sig64.bin
# SM2 same: -inkey <public-key-hex> -pubin -rawin
```

---

## 5. Registering the Public Key into the Kernel (what remains on the system side after signing)

The signing server only produces signed files; **the kernel must already hold your developer's public-key certificate**, otherwise every verification is rejected (an empty certificate table = deny all).

### 5.1 Registration API (signature verification component)

```rust
/// dev_id: any identifier within 16 bytes; algo=0 SM2 / 1 Ed25519;
/// key64: SM2 track fills 64B x‖y; Ed25519 track fills the 32B public key (placed in key64[..32], remaining 32B zeroed).
ly_cert_add(b"<dev-id>\0\0\0\0", ALGO_SM2, &pub_xy_64b)?;

/// Revoke (on leak/rotation):
ly_cert_revoke(slot_idx)?;
```

### 5.2 Registration location

- Built-in developer certificates are registered when the signature verification component initializes, and take effect at kernel boot.
- The certificate table has **8 slots** (`MAX_CERTS = 8`); when full it returns `Err("cert store full")`.
- To rotate to a new key: add with `ly_cert_add` + revoke the old slot, then rebuild and release the kernel.

---

## 6. Key Compatibility Points (verify carefully)

| Item | Kernel implementation | Server-side counterpart | Consequence of mismatch |
|------|------------------------|--------------------------|--------------------------|
| SM2 ZA ID | `1234567812345678` (kernel SM2 ZA computation) | OpenSSL default ID (same in 3.x) | verification always fails |
| SM2 signature format | raw `r‖s`, 32B big-endian each | OpenSSL outputs DER | conversion required (§4.1) |
| SM2 digest | SM3 + ZA, `e = SM3(ZA‖msg)` | automatic with `pkeyutl -rawin` | do not use a bare `dgst -sm3` digest |
| Ed25519 | RFC 8032 standard | standard raw 64B | directly usable |
| `.lyx` signed range | `image[0..len-65]` | payload with 65B trailer removed | off by one byte fails verification |
| `.lyap` signed range | manifest `[0..160)` | first 160B | same as above |
| Trailer | `algo(1B)+sig(64B)` | written automatically by the script | old 32B sig format deprecated |

> **Deprecation note**: the early `.lyap` manifest 32-byte `sig`/`pubkey` (`0xA0`/`0xC0`) ed25519-stub layout is **obsolete**; the current layout is `algo@160 + sig64@161..225`, and verification goes through the kernel dual-track real implementation.

---

## 7. Key Management Red Lines

1. **Private keys exist only on the signing server**: kernel source, public repository, build machine, and CI hold no private keys at any point.
2. `.gitignore` permanently excludes private keys, certificate seeds, and internal-address files.
3. Private-key files are `chmod 600`, the server disk is encrypted, and operations are kept in an audit log.
4. **Signing must be completed on the external server** — the in-kernel sign/verify loop is used only for boot self-check (sign→verify loop), not for production issuance.
5. Rotation: new certificate `ly_cert_add` → sign all new versions with the new key → revoke the old slot with `ly_cert_revoke`.
6. Leak response: immediately `ly_cert_revoke` (effective after reboot) + rotate the server key + full re-sign.
7. Verification failure **never degrades to allow**: the loader rejects outright, with no bypass.

---

## 8. Full Flow Quick Reference

```
[Signing server]                          [Kernel/system]
Generate SM2/Ed25519 keypair
Public key HEX → handed to the kernel developer for registration
      │
Build artifact in.lyx / in.lyap
      │
sign_lyx.py / sign_lyap.py
(payload → openssl -rawin → raw sig64 → write back trailer/manifest)
      │
Server self-verify (pkeyutl -verify)
      │
Distribute out.lyx / out.lyap  ──────────→  At load time:
                                            exec/lyap → signature verification component
                                            → walk cert table (not revoked + algo match)
                                            → crypto component verification
                                            → pass: load / fail: reject + audit
```

---

## 9. IQCL Developer Authentication Configuration (v0.2 server side)

The "unsigned, developers only" branch of the app install gate depends on session developer determination (`userinfo.is_dev` plus a valid `userinfo.dev_grade`). The following configuration is performed on the IQCL site (written to the Cloudflare side of `<account-portal-host>` and the skin-site OAuth service):

### 9.1 Cloudflare allow plaintext HTTP (transition)

- The `<device-code-endpoint>` path prefix **must have Always Use HTTPS redirect disabled**, allowing plaintext HTTP (during the v0.2 integration period the OS-side network stack has no TLS implementation yet, so plaintext is used as a transition);
- Record the security cost honestly: `authorization_pending` responses during device-code polling and tokens are transmitted in plaintext; plaintext is allowed for this path only, all other paths keep HTTPS;
- Transitional by nature: once TLS is implemented (see roadmap), restore site-wide forced HTTPS.

### 9.2 Developer flag (explicit OAuth fields; the OS side never trusts level)

- `userinfo` returns `is_dev` (bool), `dev_grade` (canonical `A/B/C/D + sub-permission` string), and `dev_no` (certificate number);
- The OS accepts only `is_dev == true` with a `dev_grade` that parses: both are required to issue a developer token;
- `dev_grade` is granted item by item from the server-side permission table; never derive it from the account `level`;
- `userinfo` identity fields must be Ed25519-signed (`sig`/`kid`/`iat`/`exp`/`nonce`), including non-developers; verification failure is treated as non-developer;
- Non-developers omit `dev_grade`/`dev_no` (the canonical string uses `-` for them); missing fields, `-`, or unparsable values are all treated as non-developer (fail-closed).

### 9.3 Abuse prevention (following the OAuth2 security recommendations)

- Device code 10-minute expiry (`expires_in` tightened to 600s);
- A session can be revoked in the skin-site backend (after revocation, the OS side receives `access_denied` on the next poll, clears the local session, and returns to the login screen);
- `refresh_token` rotation: each refresh issues a new token, and the old token is invalidated immediately.

### 9.4 Red lines

- `client_secret` **never issued down**: the OS side uses only the registration-free device-code track, not the generic OAuth authorization-code track;
- The OS side stores no server-side private keys; signing/key management all stays on the signing server (§7 red lines unchanged).

---

## 10. `.lykc` Driver Signing (open terminal)

The `.lykc` container trailer is fully isomorphic to `.lyx` (`algo 1B + sig 64B`, signed range = 65B trailer removed), so **the signing server scripts sign it with zero changes**:

```bash
# 1) Package (kernel-side tool, flattens the fixed-base-address linked driver ELF into a .lykc)
python tools/mklykc.py --elf out/lykc_hello.elf --out out/lykc_hello.lykc --algo none

# 2) Sign (server side, reuse §4.1 sign_lyx.py — payload = .lykc with the 65B trailer removed)
python sign_lyx.py in.lykc out.lykc <private-key> 0     # SM2 track (default kernel cert track)
python sign_lyx.py in.lykc out.lykc <private-key> 1     # Ed25519 backup track
```

- **Revocation means rejection**: signed-driver loading forces the signature verification component (fail-closed); after certificate revocation (§5.1 `ly_cert_revoke`) that driver refuses to load immediately, with no change to the driver itself required;
- **The KC/.lykc path has no allow_unsigned switch**: unsigned / verification failure / ABI mismatch all return `Err`, with serial audit plus a direct error in the loading interface (consistent with the kernel component loading policy);
- A walkthrough of the example driver appears in the public repo bluepaper [DRIVER_SPEC.md](../DRIVER_SPEC.md).

---

## 11. App Install Gate Policy (v0.2 item E)

### 11.1 Three-state semantic table (`lyx_verify_tri` / `lyap_verify_tri`)

| Verification result | Meaning | Install behavior | Developer session |
|---------------------|---------|------------------|-------------------|
| `Valid` | valid signature (in the cert table, not revoked) | install directly (progress bar → success → "Installed" in the Start menu) | same as left |
| `Unsigned` | no signature (algo=0xFF, `ALGO_NONE`) | **risk dialog**: "This software is unsigned and from an unknown source. Continuing to install is for developers only" | when `auth_is_developer()` holds, "Install anyway" is selectable; otherwise the button is disabled |
| `Bad` | signed but verification failed (≠ no signature) | **direct error dialog** | **developers cannot bypass either** (separated from Unsigned semantics) |

### 11.2 Loader layering (`ly_install_ex(image, len, allow_unsigned)`)

- `Valid` → silent load; `Unsigned` and `allow_unsigned=false` → reject; `Unsigned` and `allow_unsigned=true` → load and register into the `/apps/` registry with an "unsigned" mark; `Bad` → **reject under any circumstances** (fail-closed, no break);
- Installed registry `/etc/apps.conf` line format: `name|version|path|signed(0/1)`, read and rendered by the Start menu "Installed" group;
- Install = copy into `/apps/<name>.lyx` + register the entry + double-click launch goes through the exec load chain.

### 11.3 Hard-error policy (non-negotiable)

- **KC/.lykc path**: unsigned is a hard error, no dialog, no bypass (explicitly required, distinguished from the .lyx app path);
- **`Bad` and `Unsigned` must be distinguished**: `Unsigned` may be let through by the developer gate, `Bad` can never be let through — confusing the two would give tampered packages the "unsigned" treatment.
