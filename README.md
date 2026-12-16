<div align="center">

# Nebügodanēssēr V

**Rust · GNOME · applied cryptography**

*Linux apps in Rust, and a pure-Rust drop-in replacement for PostgreSQL's `pgcrypto`.*

[pgcrypto](#pgcrypto--the-extension-rebuilt-in-rust) · [Projects](#projects) · [How I work](#how-i-work) · [Contact](#contact)

</div>

---

## Hi

Rust developer from Russia. I write small Linux desktop apps (GTK4/libadwaita,
Rust 2024, MIT, six languages, offline by default) and, since December 2026,
maintain **pgcrypto-rs** — a pure-Rust replacement for PostgreSQL's contrib
`pgcrypto`.

Rust because it ships small binaries that do not segfault; elliptic curves
because the mathematics is beautiful and the implementations are often
terrifying. This page is a short portfolio; details live in the repositories.

## pgcrypto — the extension, rebuilt in Rust

> **Released: v1.0.1 (2026-12-16).** `CREATE EXTENSION pgcrypto` works
> unchanged on PostgreSQL 15–19. Extension SQL version `2.0`; MIT; pure Rust;
> no OpenSSL.
> [Source](https://github.com/Nebugodanesser/pgcrypto-rs) ·
> [Release](https://github.com/Nebugodanesser/pgcrypto-rs/releases/tag/v1.0.1) ·
> [Changelog](https://github.com/Nebugodanesser/pgcrypto-rs/blob/main/CHANGELOG.md)

Same name, control file, shared library and SQL scripts as contrib;
byte-for-byte identical output on the differential corpus, plus modern hashes,
every contrib cipher and OpenPGP ECDH on Curve25519/NIST curves. No OpenSSL
means no provider roulette: Blowfish, DES, CAST5 and `ripemd160` always work,
and CVE-2026-14663 (silent cleartext fallback) does not apply —
`ignore-cipher-failure` is accepted for compatibility but is inert.

### Why another one?

| | contrib | `pg_crypto` prototype | **pgcrypto-rs** |
|---|---|---|---|
| Drop-in `CREATE EXTENSION pgcrypto` | — | no | yes |
| OpenPGP / crypto backend | C + OpenSSL | Sequoia + libsodium | rPGP + RustCrypto |
| Pure Rust, MIT | no | no (LGPL/C) | **yes** |
| PostgreSQL 15–19 | yes | stops at 18 | yes |

### Shipped in 1.0.1

- **SQL surface:** all 37 functions of contrib 1.4 — same signatures, defaults,
  unnamed arguments and catalog attributes; `trusted = true`; install/upgrade
  scripts `1.3`, `1.4`, `2.0`.
- **Hashes, MACs, passwords:** md5, SHA-1/2/3, SHAKE, BLAKE2, SM3, RIPEMD-160,
  MD5-SHA1 with OpenSSL aliases; `crypt`/`gen_salt` for des, xdes, md5-crypt,
  bcrypt (`$2a$` and the `$2x$` quirk), sha256crypt, sha512crypt.
- **Raw ciphers and armor:** AES-128/192/256, Blowfish, DES, 3DES, CAST5;
  CBC/ECB/CFB; pkcs/no padding; `armor`, `dearmor`, `pgp_armor_headers` with
  CRC-24.
- **OpenPGP:** symmetric (SEIPD/MDC and legacy packet, S2K 0/1/3, ZIP/zlib,
  all contrib options); public-key RSA, ElGamal (local `num-bigint`) and ECDH
  (Curve25519Legacy, NIST P-256/384/521); V4 key parsing including protected
  keys.
- **Packaging:** `.deb` and `.rpm` for PostgreSQL 15–19 plus `SHA256SUMS`,
  built and smoke-tested by GitHub Actions. Supported distributions: Debian
  12, Debian 13, Ubuntu 22.04, Ubuntu 24.04 and Ubuntu 26.04; the RPMs are
  tested on Fedora 45.

### Verified, not asserted

CI runs the differential harness against real contrib on PostgreSQL 15–19:
**zero mismatches** over >20,000 cipher cases, 436 symmetric-PGP
cross-checks, 166 public-key + 28 error checks, and contrib's own regression
suite (25/25). 147 `pg_test` cases cover every algorithm and curve; upgrade
paths `1.3`/`1.4 → 2.0` are checked. Benchmarks: small values are 1.4–1.8×
faster than contrib; 1 MiB SHA-2/HMAC trail OpenSSL's assembly (0.47–0.81×;
BLAKE2b and SHA-3 at parity) — the price of pure Rust.

The stack: `pgrx` 0.20.1, RustCrypto, `bcrypt`, `rPGP` 0.22.1, `num-bigint`,
`flate2` (Rust backend). No OpenSSL; `unsafe` only in the pgrx/PostgreSQL FFI
glue. Details in `Cargo.toml`.

### Limits and next

- **Brainpool** in OpenPGP (P256r1/P384r1/P512r1) and the missing `bp512`
  crate — blocked upstream (rPGP, `elliptic-curves#1914`).
- **RFC 9580 v6 keys** — out of scope while contrib has no v6 surface and the
  SQL API does not sign.
- **SQL ECC primitives and post-quantum** — not in 1.0; a separate API idea,
  not a compatibility requirement.
- **FIPS** — impossible without OpenSSL; `fips_mode()` returns `false` by
  design.
- **PostgreSQL 20** — when pgrx supports it (expected 2027); strict Base64
  after padding stays permissive for parity with contrib 15–19 and will be
  revisited then.

## Projects

### [pgcrypto-rs](https://github.com/Nebugodanesser/pgcrypto-rs) — PostgreSQL's pgcrypto in Rust

Drop-in replacement for contrib `pgcrypto`, released `v1.0.1` with `.deb`
and `.rpm` packages for PostgreSQL 15–19.

`Rust` · `pgrx` · `PostgreSQL` · `OpenPGP` · `MIT`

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
