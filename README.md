<div align="center">

# Nebügodanēssēr V

**Rust · GNOME · applied cryptography**

*Linux apps in Rust, a pure-Rust drop-in replacement for PostgreSQL's `pgcrypto`, and Vader, a UEFI ISO boot manager.*

[pgcrypto](#pgcrypto--the-extension-rebuilt-in-rust) · [Vader](#vader--uefi-iso-boot-manager) · [Projects](#projects) · [How I work](#how-i-work) · [Contact](#contact)

</div>

---

## Hi

Rust developer from Russia. I write small Linux desktop apps (GTK4/libadwaita,
Rust 2024, MIT, six languages, offline by default), maintain **pgcrypto-rs** —
a pure-Rust replacement for PostgreSQL's contrib `pgcrypto` — and build
**Vader**, a pure-Rust UEFI ISO boot manager.

Rust because it ships small binaries that do not segfault; elliptic curves
because the mathematics is beautiful and the implementations are often
terrifying. This page is a short portfolio; details live in the repositories.

## pgcrypto — the extension, rebuilt in Rust

> **Released: v1.4.0 (2026-12-27).** `CREATE EXTENSION pgcrypto` works
> unchanged on PostgreSQL 15–19. Extension SQL version `2.4` (62 functions,
> 24 in-place rebinds; frozen `2.0`–`2.3` remain installable); MIT; pure Rust;
> no OpenSSL.
> [Source](https://github.com/Nebugodanesser/pgcrypto-rs) ·
> [Release](https://github.com/Nebugodanesser/pgcrypto-rs/releases/tag/v1.4.0) ·
> [Changelog](https://github.com/Nebugodanesser/pgcrypto-rs/blob/main/CHANGELOG.md)

Same name, control file, shared library and SQL scripts as contrib;
byte-for-byte identical output on the differential corpus, plus modern hashes,
every contrib cipher and OpenPGP ECDH on Curve25519/NIST curves. No OpenSSL
means no provider roulette: Blowfish, DES, CAST5 and `ripemd160` always work,
and CVE-2026-14663 (silent cleartext fallback) does not apply —
`ignore-cipher-failure` is accepted for compatibility but is inert.

On top of the contrib-compatible core, the extension ships an additive,
extension-only OpenPGP API: `pgp_sign*` / `pgp_verify*` over RSA, Ed25519 and
NIST ECDSA (SQL `2.1`), explicit-time lifecycle and trust-anchor overloads
with fail-closed revocation policy (SQL `2.2`), `pgp_key_status()` key-status
introspection (SQL `2.3`), and unified V4/V6 RFC 9580 support in SQL `2.4`.
The 2.4 surface upgrades key inspection, lifecycle-aware verification and
signing (Ed25519/X25519 and Ed448/X448, including protected V6 keys,
direct-key-only keys and signing subkeys), PKESK v6 + SEIPDv2
encryption/decryption and SKESK v6/v4 Argon2 decryption in place while V4
encryption stays byte-compatible. There is no `_v6` SQL family, and frozen
SQL `2.0`–`2.3` remain strict V4.

### Why another one?

| | contrib | `pg_crypto` prototype | **pgcrypto-rs** |
|---|---|---|---|
| Drop-in `CREATE EXTENSION pgcrypto` | — | no | yes |
| OpenPGP / crypto backend | C + OpenSSL | external OpenPGP + libsodium | rPGP + RustCrypto |
| Pure Rust, MIT | no | no (LGPL/C) | **yes** |
| PostgreSQL 15–19 | yes | stops at 18 | yes |

### Shipped in 1.4.0

- **SQL surface:** SQL `2.0` stays frozen at all 37 functions of contrib 1.4 —
  same signatures, defaults, unnamed arguments and catalog attributes;
  `trusted = true`; install/upgrade scripts `1.3`, `1.4`, `2.0`–`2.4`. Additive SQL
  `2.1` (53 functions) adds OpenPGP signing/verification: signed messages,
  detached signatures, Ed25519, RSA 2048/3072/4096 and ECDSA NIST
  P-256/P-384/P-521, with two-way GnuPG interop. SQL `2.2` (61 functions) adds
  eight lifecycle-aware overloads: explicit time, caller-supplied trust
  anchors, expiration, primary/subkey/UID revocation and fail-closed
  designated revokers. SQL `2.3` (62 functions) adds `pgp_key_status()` with
  15 columns for validated capabilities, timestamps, trust and status. SQL
  `2.4` keeps the 62 functions and rebinds 24 in place for unified V4/V6 key
  inspection, lifecycle-aware verification and signing, and V4/V6
  encryption/decryption (Argon2/AEAD-protected V6 keys, PKESK v6 + SEIPDv2
  with AEAD/HKDF, V6 and v4 Argon2 SKESK, SHA-256/384/512 and SHA3);
  protected-key handling unlocks once per call and zeroizes SQL password
  copies.
- **Hashes, MACs, passwords:** md5, SHA-1/2/3, SHAKE, BLAKE2, SM3, RIPEMD-160,
  MD5-SHA1 with OpenSSL aliases; `crypt`/`gen_salt` for des, xdes, md5-crypt,
  bcrypt (`$2a$` and the `$2x$` quirk), sha256crypt, sha512crypt.
- **Raw ciphers and armor:** AES-128/192/256, Blowfish, DES, 3DES, CAST5;
  CBC/ECB/CFB; pkcs/no padding; `armor`, `dearmor`, `pgp_armor_headers` with
  CRC-24.
- **OpenPGP:** symmetric (SEIPD/MDC and legacy packet, S2K 0/1/3, ZIP/zlib,
  all contrib options); public-key RSA, ElGamal (local `num-bigint`) and ECDH
  (Curve25519Legacy, NIST P-256/384/521); V4 and V6 key parsing, signing,
  lifecycle/capability validation, V6 PKESK/SEIPDv2 and SKESK Argon2 support,
  including protected keys and direct-key-only/signing-subkey V6 keys.
- **Robustness:** 11 libFuzzer targets nightly with a persistent corpus,
  deterministic soak tests over keyrings/mutations/timestamp boundaries,
  bidirectional OpenPGP.js `6.3.3` RFC 9580 interop on PostgreSQL 19, and
  legacy contrib C entry-point aliases so distro-created databases keep working
  after package takeover before `ALTER EXTENSION UPDATE`. OpenPGP.js is
  test-only tooling installed with `npm ci`, never vendored or packaged.
- **Packaging:** `.deb` and `.rpm` for PostgreSQL 15–19 plus `SHA256SUMS`,
  built and tested by GitHub Actions. Release CI installs the real packages
  over distro contrib, verifies takeover and upgrade paths from
  `1.3`/`1.4`/`2.0`/`2.1`/`2.2`/`2.3` to `2.4`, and clean removal. Supported
  distributions: Debian 12, Debian 13, Ubuntu 22.04, Ubuntu 24.04 and Ubuntu
  26.04; the RPMs are tested on Fedora 45.

### Verified, not asserted

CI runs the differential harness against real contrib on PostgreSQL 15–19:
**zero mismatches** over >20,000 cipher cases (22,464 against contrib 1.4,
20,592 against contrib 1.3), 658 armor cases, 436 symmetric-PGP cross-checks,
166 public-key + 28 error checks, and contrib's own regression suite (25/25).
320 `pg_test` cases cover every algorithm and curve, signing, lifecycle
policy, trust anchors, `pgp_key_status()` and unified V4/V6 SQL 2.4 paths;
all frozen install and upgrade paths through `2.4` are checked, including real
`.deb`/`.rpm` takeover and clean removal. Bidirectional OpenPGP.js `6.3.3`
interop covers protected/unprotected Ed25519+X25519 and Ed448+X448 V6 keys,
PKESK v6 + SEIPDv2 (EAX/OCB/GCM), SKESK v4/v6 and RFC 9580 Appendix A vectors.
Benchmarks: small values are 1.4–1.8× faster than contrib; 1 MiB SHA-2/HMAC
trail OpenSSL's assembly (0.47–0.81×; BLAKE2b and SHA-3 at parity) — the price
of pure Rust; `pgp_key_status()` scales linearly on keyrings up to 1,024 key
blocks.

The stack: `pgrx` 0.20.1, RustCrypto, `bcrypt`, `rPGP` 0.22.1, `num-bigint`,
`flate2` (Rust backend). No OpenSSL; `unsafe` only in the pgrx/PostgreSQL FFI
glue. Details in `Cargo.toml`.

### Limits and next

- **Brainpool** in OpenPGP (P256r1/P384r1/P512r1) and the missing `bp512`
  crate — blocked upstream (rPGP, `elliptic-curves#1914`).
- **SQL ECC primitives and post-quantum** — not in 1.x; a separate API idea,
  not a compatibility requirement (RFC 9980 is distinct from v6). RFC 9580 v6
  support is complete in SQL `2.4` (released in v1.4.0): all six stages,
  including optional third-party OpenPGP.js `6.3.3` interop and full V4
  differential/package hardening, are done. GnuPG follows LibrePGP v5 rather
  than RFC 9580 v6, so v6 interop is tested with rPGP and OpenPGP.js.
- **FIPS** — impossible without OpenSSL; `fips_mode()` returns `false` by
  design.
- **PostgreSQL 20** — when pgrx supports it (expected 2027); strict Base64
  after padding stays permissive for parity with contrib 15–19 and will be
  revisited then.

## Vader — UEFI ISO boot manager

> **Released: v0.2.1 (2026-12-31).** A free, open-source pure-Rust
> alternative to Ventoy for x86_64 UEFI. It boots ISO files as-is from the
> root of an NTFS partition — no extraction, renaming, reformatting, GRUB or
> external bootloader.
> [Source](https://github.com/Nebugodanesser/Vader) ·
> [Release](https://github.com/Nebugodanesser/Vader/releases/tag/v0.2.1)

Vader shows a full-screen graphical picker at the highest GOP resolution
(JetBrains Mono, keyboard and mouse/touchpad support, optional `vader.cfg`
theming). It reads NTFS directly through UEFI `BlockIO`, discovers ISOs in the
root of the `VADER` partition — including files larger than 4 GiB — and never
rewrites them.

- **Linux boot:** loads the kernel and initrd from the ISO, exposes the ISO's
  NTFS extents through device-mapper and appends distro-specific hooks to the
  initrd. Profiles cover Ubuntu, elementary OS and Rescuezilla (casper),
  Fedora (dracut), CentOS Stream (Anaconda), Debian installer, Debian
  live-boot (GParted Live, Clonezilla Live) and Proxmox VE.
- **Windows boot:** exposes the ISO as a virtual read-only El Torito CD-ROM
  and ships a pure-Rust WinPE helper (`vader-winpe.exe`) on the ESP that mounts
  the original ISO inside Windows Setup so `install.wim` / `install.esd` is
  visible. Exercised with Windows 8.1, Windows 10 22H2 and Windows 11; Windows
  7 is documented as not supported on real hardware.
- **Diagnostics:** `D` shows firmware, display, pointer, storage and
  configuration status plus the current session log; every line is also
  appended to `EFI/VADER/vader.log` on the ESP, bounded to 32 KiB.
- **Input:** separate mouse and touchpad speeds, relative-motion preference
  over duplicate absolute samples, and a 12×20 arrow cursor.
- **USB layout:** GPT with a FAT32 `VADERESP` ESP and an NTFS `VADER` data
  partition; verified on physical Insyde UEFI hardware and QEMU/OVMF.

`Rust` · `UEFI` · `NTFS` · `no_std` · `MIT`

## Projects

### [pgcrypto-rs](https://github.com/Nebugodanesser/pgcrypto-rs) — PostgreSQL's pgcrypto in Rust

Drop-in replacement for contrib `pgcrypto`, released `v1.4.0` (SQL `2.4`,
62 functions) with `.deb` and `.rpm` packages for PostgreSQL 15–19 and an
additive extension-only OpenPGP API covering signing, lifecycle/trust,
key-status introspection and unified V4/V6 RFC 9580 inspection, verification,
signing and encryption/decryption.

`Rust` · `pgrx` · `PostgreSQL` · `OpenPGP` · `MIT`

### [Vader](https://github.com/Nebugodanesser/Vader) — UEFI ISO boot manager

Pure-Rust Ventoy alternative that boots Linux and Windows ISOs as-is from an
NTFS partition, with a graphical UEFI picker, diagnostics/logging, optional
theming and a pure-Rust WinPE helper. Released `v0.2.1`.

`Rust` · `UEFI` · `NTFS` · `no_std` · `MIT`

### GNOME applications

Small, offline-first apps — MIT, Rust 2024, six languages, deb and rpm
packages.

- **[Cropper](https://github.com/Nebugodanesser/Cropper)** — video trimmer and
  converter; GStreamer preview, FFmpeg output, H.264/H.265/VP9, drag and drop.
- **[Transmitter](https://github.com/Nebugodanesser/Transmitter)** — file and
  clipboard sharing over local Wi-Fi via QR code and a tiny HTTP server;
  nothing installed on the phone.
- **[Dictate](https://github.com/Nebugodanesser/Dictate)** — offline Russian
  dictation with GigaAM v4 (ONNX), tray widget, text inserted into the focused
  field.
- **[OneTimePasswords](https://github.com/Nebugodanesser/OneTimePasswords)** —
  minimal GNOME TOTP authenticator, no sync service.
- **[RecordScreen](https://github.com/Nebugodanesser/RecordScreen)** — Wayland
  screen recorder via PipeWire, with mic/system audio and MP4 output.
- **[StatusBar](https://github.com/Nebugodanesser/StatusBar)** — Linux tray
  system monitor: CPU, memory and disk gauges with percentages, no windows or
  settings.

## How I work

- **Rust 2024, MIT, no `unsafe` without a reason.**
- **Compatibility is tested, not asserted** — and bug-for-bug, including
  `$2x$`, `strtoint` saturation and permissive armor.
- **Six languages and deb/rpm, not Flatpak, for the apps.**
- **Offline by default.** A network call is a feature, not a default.
- **Test the boring parts** — they are what gets maintained for years.

## Contact

GitHub: [@Nebugodanesser](https://github.com/Nebugodanesser) · issues in the
relevant repository are the best way to reach me.

Working on RustCrypto, rPGP or PostgreSQL internals, or found a missing
contrib quirk in `pgcrypto-rs`? Open an issue there.
