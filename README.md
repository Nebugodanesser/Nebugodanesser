<div align="center">

# Nebügodanēssēr V

**Rust · GNOME · applied cryptography**

*I build small, sharp Linux applications in Rust, and a pure-Rust drop-in replacement for PostgreSQL's `pgcrypto`.*

[Projects](#projects) · [pgcrypto](#pgcrypto--the-extension-rebuilt-in-rust) · [How I work](#how-i-work) · [Contact](#contact)

</div>

---

## Hi

I am a Rust developer from Russia. I write desktop software for Linux: GTK4 and
libadwaita, the Rust 2024 edition, MIT license, deb packages, six interface
languages, no telemetry and no network calls unless the feature is literally
about the network.

Two things keep me at the keyboard:

1. **Rust.** Not because it is fashionable, but because it lets me ship small
   binaries that do not segfault, and because `Result` forces me to think about
   failure before I think about success.
2. **Elliptic curves.** The mathematics is beautiful, the implementations are
   often terrifying, and the gap between the two is where I want to work.

Since December 2026 the second interest has a released artefact:
**pgcrypto 1.0.1**, a pure-Rust replacement for PostgreSQL's contrib
extension. It is the main thing on this page; the GNOME applications are what
I build between releases.

This page is a short portfolio. Compatibility tables, the test corpus and
packaging details live in the repositories.

---

## pgcrypto — the extension, rebuilt in Rust

> **Status: released — v1.0.1 (2026-12-16).**
> `CREATE EXTENSION pgcrypto` works unchanged on PostgreSQL 15–19.
> Extension SQL version `2.0`; MIT; pure Rust; no OpenSSL.
> [Source](https://github.com/Nebugodanesser/pgcrypto-rs) ·
> [Release](https://github.com/Nebugodanesser/pgcrypto-rs/releases/tag/v1.0.1) ·
> [Changelog](https://github.com/Nebugodanesser/pgcrypto-rs/blob/main/CHANGELOG.md)

### What it is

PostgreSQL ships `contrib/pgcrypto`: hashing, HMAC, password hashing, raw
ciphers, and an OpenPGP implementation. It is reliable, it is everywhere, and
it is written in C on top of OpenSSL.

I rebuilt it in Rust with the same extension name, control file, shared
library and SQL scripts. On the differential corpus the output is
byte-for-byte identical to contrib; around that surface the extension is a
superset: modern hashes, every contrib cipher always available, and OpenPGP
ECDH on Curve25519 and NIST curves.

Two consequences are worth stating up front:

- **No OpenSSL provider roulette.** Blowfish, DES, CAST5 and `ripemd160` work
  even where stock OpenSSL 3 refuses them without the legacy provider.
  CVE-2026-14663 — silently treating encryption or decryption as a no-op when
  the cipher is unavailable — does not apply here: there is no OpenSSL and no
  cleartext fallback. `ignore-cipher-failure` is accepted for SQL
  compatibility but is intentionally inert.
- **It is the same extension, not a lookalike.** Installing it means taking
  over contrib's file names. The deb/rpm packages do that with `Replaces`;
  the two implementations cannot coexist in production.

### Why another one?

There is already a Rust project in this space (`RustedBytes/pg-crypto`). It is
a useful prototype and I learned from reading it, but it does not target what
I want:

| | contrib `pgcrypto` | `pg_crypto` (prototype) | **`pgcrypto-rs`** |
|---|---|---|---|
| SQL surface | full | most of it | full, differentially tested |
| Extension name | `pgcrypto` | `pg_crypto` | **`pgcrypto`** |
| Drop-in `CREATE EXTENSION pgcrypto` | — | no | yes |
| OpenPGP backend | own C + OpenSSL | Sequoia | rPGP + own packet/option layer |
| Pure Rust | no (OpenSSL) | no (libsodium via `dryoc`) | yes |
| License | PostgreSQL license | MIT declared (LGPL via Sequoia) | **MIT** |
| PostgreSQL 15–19 | yes | stops at 18 | yes |
| Curves in OpenPGP | none (RSA/ElGamal only) | Ed25519 + X25519 | Curve25519 + NIST P-256/384/521 |

**Different trade-offs.** `pg_crypto` chose Sequoia for OpenPGP and `dryoc`
(libsodium) for modern primitives. Both are well-tested, and that is a
reasonable shortcut. It does mean the linked binary inherits the LGPL and pulls
in C code. I wanted a different point on the curve — MIT, pure Rust, no C — and
I was willing to pay for it in effort. That is a preference, not a verdict on
their choices.

### Shipped in 1.0.1

- **SQL surface.** All 37 functions of contrib 1.4 with the same signatures,
  defaults and unnamed arguments; `trusted = true`; volatility, strictness and
  parallel safety match contrib, so planner behaviour does not change.
- **Hashes and MACs.** `md5`, `sha1`, `sha224/256/384/512`,
  `sha512-224/256`, `sha3-224/256/384/512`, `shake128/256`, `blake2b512`,
  `blake2s256`, `sm3`, `ripemd160`, `md5-sha1`, with OpenSSL's
  case-insensitive aliases.
- **Password hashing.** `crypt`/`gen_salt` for `des`, `xdes`, `md5-crypt`,
  `bcrypt` (`$2a$` and the `$2x$` sign-extension bug), `sha256crypt` and
  `sha512crypt`, including contrib's salt and rounds quirks.
- **Raw ciphers.** AES-128/192/256, Blowfish, DES, 3DES and CAST5; CBC, ECB
  and CFB; pkcs and no padding; contrib's key truncation, IV zero-padding and
  cipher aliases.
- **ASCII armor.** `armor`, `dearmor`, `pgp_armor_headers`: PGP-style headers,
  76-column wrapping and the CRC-24 line, with contrib's permissive scanner.
- **Symmetric OpenPGP.** SEIPD with MDC and the legacy pre-MDC packet, S2K
  modes 0/1/3, ZIP/zlib, session keys, and every contrib option including the
  quirky `expect-*` notices.
- **Public-key OpenPGP.** RSA, ElGamal and ECDH (Curve25519Legacy, NIST
  P-256/384/521); V4 key parsing for RSA/ElGamal/DSA/ECDH/ECDSA/EdDSA,
  including password-protected secret keys; `pgp_key_id`. ElGamal and RSA
  arithmetic are implemented locally on `num-bigint`, because rPGP does not
  provide them.
- **Install and upgrade.** Extension version `2.0`, with `1.3` and `1.4`
  install scripts and `1.3 → 1.4 → 2.0` upgrade paths, so old dumps and
  `ALTER EXTENSION ... UPDATE` keep working.
- **Packaging.** `.deb` and `.rpm` for PostgreSQL 15, 16, 17, 18 and 19, plus
  `SHA256SUMS`, built and smoke-tested by the release workflow.

### Compatibility, honestly

"Compatible" is three different promises, and it is dishonest to blur them:

| Level | Promise | Status |
|---|---|---|
| **1. SQL API** | Same function names, signatures, defaults, error behaviour | verified against contrib 1.3 and 1.4 |
| **2. Data** | Messages, keys and hashes produced by contrib can be read, and vice versa | verified on the differential corpus |
| **3. Identity** | `CREATE EXTENSION pgcrypto` works unchanged | yes |

The extension is called **`pgcrypto`** — the same name contrib uses — so
existing dumps, setup scripts and `ALTER EXTENSION` flows keep working without
edits. For new databases it defaults to version `2.0`; the `1.3` and `1.4`
scripts exist so an old database upgrades in place.

The price is packaging, not code: `pgcrypto.control`, `pgcrypto.so` and
`pgcrypto--*.sql` are contrib's file names. On Debian and Ubuntu they belong
to `postgresql-NN`, so the packages replace those files. There is no quiet
side-by-side mode in production; the `pgcrypto_contrib` alias in the test
harness exists only so both implementations can be compared on one server.

### How it is tested

Compatibility claims are cheap; this is how they are earned:

- **Differential harness in CI.** The same SQL corpus runs against real contrib
  and against this build on PostgreSQL 15–19, comparing output as bytes: over
  20,000 cipher cases, the full armor corpus, HMAC key lengths 0–1000, catalog
  shape and error SQLSTATEs/messages — zero mismatches. The harness is in the
  repository and runs on every push.
- **PGP cross-checks.** 436 symmetric-PGP cross-encryptions, 166 public-key
  cross-checks and 28 error checks, with GnuPG-generated keys (RSA, ElGamal,
  cv25519, NIST P-256/384/521; protected and unprotected).
- **Contrib's own regression suite.** 25/25 tests, including the
  `pgcrypto.builtin_crypto_enabled` GUC and the `debug=1` notices.
- **Unit tests.** 147 `pg_test` cases, plus known-answer tests for every
  cipher, hash, S2K mode and curve, and `fmt`/`clippy -D warnings` in CI.
- **Upgrade tests.** A database created at `1.3` or `1.4` reaches `2.0` with
  every object intact; both paths are checked.
- **Benchmarks.** `BENCHMARKS.md` compares throughput with contrib on the same
  machine: small values are 1.4–1.8× faster here, while 1 MiB hashes trail
  OpenSSL's hand-written assembly (0.47–0.81×; BLAKE2b and SHA-3 at parity).
  That is the price of pure Rust, stated plainly.

### Limits and what comes next

- **Brainpool in OpenPGP** (P256r1/P384r1/P512r1) — blocked on rPGP, which
  parses the keys but reports them unsupported. Contrib parity is unaffected:
  contrib knows only RSA and ElGamal.
- **`bp512`** — the pure-Rust brainpool-512 crate does not exist yet
  (`elliptic-curves#1914`); tracked together with the rPGP blocker.
- **RFC 9580 v6 keys** (X25519, X448, Ed25519, Ed448) — out of scope while
  contrib has no v6 compatibility surface and the SQL functions do not sign.
  The primitives exist in rPGP if that changes.
- **SQL ECC primitives** — ECDSA/ECDH as first-class SQL functions, secp256k1,
  Ed448/X448 and post-quantum experiments are **not in 1.0**. They are a
  separate API idea, not a compatibility requirement; I would rather ship one
  honest extension first.
- **FIPS** — impossible by design without OpenSSL. `fips_mode()` returns
  `false` and the `fips` GUC behaves like `on`; documented behaviour, not a
  bug.
- **PostgreSQL 20** — when pgrx supports it (expected 2027). CI currently
  covers 15–19.
- **Strict Base64 after padding** — PostgreSQL commit `7f81519ec3` was not
  backpatched, and contrib 15–19 still accepts such blocks. I keep the
  permissive behaviour for drop-in parity and will revisit it for
  PostgreSQL 20.

### Architecture and dependencies

The stack is deliberately small: `pgrx` 0.20.1 for the extension boundary;
RustCrypto crates for hashes, HMAC and raw ciphers; `bcrypt` plus my own
MD5-crypt/SHA-crypt and vendored DES for password hashes; `rPGP` 0.22.1 for key
parsing and ECDH primitives; `num-bigint` for RSA and ElGamal arithmetic;
`flate2` with the Rust backend for compression.

The OpenPGP packet framing, armor, option parsing and error mapping are mine,
because contrib's output and messages have to match exactly. No OpenSSL, and
the cryptographic stack is pure Rust; `unsafe` is confined to the pgrx and
PostgreSQL FFI glue. The full dependency list with versions and licenses is in
`Cargo.toml`.

---

## Projects

Two kinds of work: a PostgreSQL extension and a set of small GNOME
applications.

### [pgcrypto-rs](https://github.com/Nebugodanesser/pgcrypto-rs) — PostgreSQL's pgcrypto, rebuilt in Rust

A drop-in replacement for contrib `pgcrypto`: identical SQL catalogue and
output, plus modern hashes, every contrib cipher and OpenPGP ECDH. Released as
`v1.0.1` with deb/rpm packages for PostgreSQL 15–19 and `SHA256SUMS`.

`Rust` · `pgrx` · `PostgreSQL` · `OpenPGP` · `MIT`

### GNOME applications

Small, focused, offline-first. All MIT, all on the Rust 2024 edition, all with
six interface languages (English, Russian, Simplified Chinese, Spanish, French,
German) and deb packaging.

#### [Cropper](https://github.com/Nebugodanesser/Cropper) — video trimmer and converter

Trim and convert video without a timeline editor's worth of UI. GStreamer
provides the preview, FFmpeg does the output, H.264/H.265/VP9 are supported,
and the whole thing stays out of your way. Light and dark themes, drag and
drop, precise cut points.

`Rust` · `GTK4` · `libadwaita` · `GStreamer` · `FFmpeg`

#### [Transmitter](https://github.com/Nebugodanesser/Transmitter) — file and text sharing over Wi-Fi

The desktop starts a tiny HTTP server on the local network and shows a QR
code. The phone scans it, opens a responsive web page, and can download files,
upload files into `~/Downloads`, or exchange clipboard text. **Nothing is
installed on the phone.** Also available from the Nautilus context menu.

`Rust` · `GTK4` · `libadwaita` · `QR` · local HTTP

#### [Dictate](https://github.com/Nebugodanesser/Dictate) — local Russian dictation

Offline speech recognition for Linux: GigaAM v4 (int8 CTC, ONNX), a tray
widget instead of a window, and text inserted into whatever field currently
has focus. No cloud, no account, no audio leaving the machine.

`Rust` · `ONNX Runtime` · `GigaAM` · `tray` · `Wayland`

#### [OneTimePasswords](https://github.com/Nebugodanesser/OneTimePasswords) — TOTP authenticator

A minimal two-factor authenticator for GNOME. TOTP codes, automatic refresh,
light and dark themes, and no sync service in the middle. The kind of utility
that should be boring and is.

`Rust` · `GTK4` · `libadwaita` · `TOTP`

#### [RecordScreen](https://github.com/Nebugodanesser/RecordScreen) — screen recorder for Wayland

Records the screen on GNOME Wayland through PipeWire, with microphone, system
audio, or no audio at all. Area selection, MP4 output, and a CLI for when a
button is too much.

`Rust` · `GTK4` · `PipeWire` · `GStreamer` · `MP4`

---

## How I work

- **Rust 2024, no exceptions.** If a dependency needs `unsafe`, I want to know
  why before I add it.
- **MIT.** Permissive by default, so the code can be used, vendored, and
  audited without a lawyer.
- **Six languages, always — for the apps.** English, Russian, Simplified
  Chinese, Spanish, French, German, with English as fallback.
- **deb, not Flatpak, for the apps.** They integrate with the system, not with
  a sandbox.
- **Offline by default.** A network call is a feature, not a default.
- **Compatibility is tested, not asserted.** For pgcrypto, "compatible" means
  the differential harness says so, not that the function names match.
- **Bug-for-bug, including the strange parts.** `$2x$`, `strtoint` saturation,
  option quirks and permissive armor are reproduced on purpose; a drop-in
  that is "better" in undocumented ways breaks somebody's restore.
- **Test the boring parts.** The interesting code gets written once; the
  boring code gets maintained for years.

---

## Contact

- GitHub: [@Nebugodanesser](https://github.com/Nebugodanesser)
- Issues and discussions in the relevant repository are the best way to reach
  me. I read everything, even if I am slow to reply.

If you work on RustCrypto, rPGP or PostgreSQL internals — or you find a
compatibility bug or a missing contrib quirk in `pgcrypto-rs` — open an issue
there. That is the fastest way to make it right.
