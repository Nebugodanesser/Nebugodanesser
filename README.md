<div align="center">

# Nebügodanēssēr V

**Rust · GNOME · applied cryptography**

*I build small, sharp Linux applications in Rust — and I am slowly working my way toward a database-grade crypto extension.*

[Projects](#projects) · [pgcrypto](#pgcrypto--the-extension-rebuilt-in-rust) · [Roadmap](#roadmap) · [Dependencies](#dependency-checklist)

</div>

---

## Hi

I am a Rust developer from Russia. I write desktop software for Linux: GTK4 and
libadwaita, the Rust 2024 edition, MIT license, deb packages, six interface
languages, no telemetry and no network calls unless the feature is literally
about the network.

Two things keep me coming back to the keyboard:

1. **Rust.** Not because it is fashionable, but because it lets me ship small
   binaries that do not segfault, and because `Result` forces me to think about
   failure before I think about success.
2. **Elliptic curves.** The mathematics is beautiful, the implementations are
   often terrifying, and the gap between the two is where I want to work.

This page is my public notebook. The long-term goal described below is large,
so I am writing it down in the open, with an honest roadmap and an honest list
of what is missing.

---

## pgcrypto — the extension, rebuilt in Rust

> **Status: design phase.** Nothing is published yet. No crates, no extension,
> no promises of a release date. What follows is the plan I am working from.

### The dream

PostgreSQL ships `contrib/pgcrypto`: hashing, HMAC, password hashing, raw
ciphers, and an OpenPGP implementation. It is reliable, it is everywhere, and
it is written in C on top of OpenSSL.

I want to rebuild it in Rust, byte-for-byte compatible, and then take it
further than the original ever went: **full support for modern elliptic
curves**, both inside OpenPGP messages and as first-class SQL primitives.

That is the whole idea. Everything below is detail.

### Why another one?

There is already a Rust project in this space (`RustedBytes/pg-crypto`). It is
a useful prototype and I learned from reading it, but it does not target what
I want:

| | contrib `pgcrypto` | `pg_crypto` (prototype) | **`pgcrypto`** (this plan) |
|---|---|---|---|
| SQL surface | full | most of it | full, differentially tested |
| Extension name | `pgcrypto` | `pg_crypto` | **`pgcrypto`** |
| Drop-in `CREATE EXTENSION pgcrypto` | — | no | yes |
| OpenPGP backend | own C code | Sequoia | rPGP |
| Pure Rust | no (OpenSSL) | no (libsodium via `dryoc`) | yes |
| License | PostgreSQL license | MIT declared (LGPL via Sequoia) | **MIT** |
| PostgreSQL 19 | yes | no (stops at 18) | yes |
| Modern curves as SQL API | none | Ed25519 + X25519 only | P-256/384/521, secp256k1, brainpool, Ed25519/X25519, Ed448/X448 |
| Post-quantum (exploratory) | none | none | ML-KEM, ML-DSA, SLH-DSA |

Two rows deserve a sentence.

**Different trade-offs.** `pg_crypto` chose Sequoia for OpenPGP and `dryoc`
(libsodium) for modern primitives. Both are well-tested, and that is a
reasonable shortcut. It does mean the linked binary inherits the LGPL and pulls
in C code. I want a different point on the curve — MIT, pure Rust, no C — and I
am willing to pay for it in effort. That is a preference, not a verdict on
their choices.

**Scope.** `pg_crypto` treats the SQL surface as the product and modern crypto
as a bonus. I want the same compatibility, with curves promoted to a
first-class part of the API.

### What "compatible" actually means

"Compatible" is three different promises, and it is dishonest to blur them:

| Level | Promise | Status |
|---|---|---|
| **1. SQL API** | Same function names, signatures, defaults, error behaviour | required |
| **2. Data** | Messages, keys and hashes produced by contrib can be read, and vice versa | required |
| **3. Identity** | `CREATE EXTENSION pgcrypto` works unchanged | **required** |

I am going for all three. The extension is called **`pgcrypto`** — the same
name contrib uses — so existing dumps, setup scripts and `ALTER EXTENSION`
flows keep working without edits.

That decision has a price, and it is packaging, not code. The artifact has to
be `pgcrypto.control`, `pgcrypto.so` and the `pgcrypto--*.sql` scripts — the
same file names contrib installs. On Debian and Ubuntu those belong to the
`postgresql-NN` package, so the two implementations cannot coexist: installing
mine means replacing the contrib files (`dpkg-divert`, or a `postgresql-NN`
built from source). There is no quiet side-by-side mode, and I will document
that loudly instead of pretending otherwise.

It also raises the compatibility bar. If `pgcrypto` on a server is my
implementation, then every name contrib accepts must keep working — including
OpenSSL digest names I might not otherwise care about (`ripemd160`, `sm3`,
`blake2s`, `sha3-224/384`). The requirement is a **superset of contrib**, not
"the subset I happen to use".

Two smaller obligations follow from the same logic: the control file has to
keep `trusted = true` (contrib is trusted, and database owners rely on it), and
the function catalog must match contrib in volatility, strictness and parallel
safety, or planner behaviour changes for queries nobody edited.

For new databases the extension will default to version `2.0`, and it will ship
SQL scripts for `1.3` and `1.4` plus upgrade paths from both, so restoring an
old dump or running `ALTER EXTENSION pgcrypto UPDATE` does the expected thing.

### Scope

The contrib surface I intend to reproduce:

```text
digest(data, algo)                          hmac(data, key, algo)
crypt(password, salt)                       gen_salt(algo [, rounds])
gen_random_bytes(n)                         gen_random_uuid()
fips_mode()

encrypt(data, key, type)                    decrypt(data, key, type)
encrypt_iv(data, key, iv, type)             decrypt_iv(data, key, iv, type)

armor(data)                                 armor(data, keys, values)
dearmor(text)                               pgp_armor_headers(text)
pgp_key_id(bytea)

pgp_sym_encrypt[_bytea](data, psw [, opts])
pgp_sym_decrypt[_bytea](data, psw [, opts])
pgp_pub_encrypt[_bytea](data, key [, opts])
pgp_pub_decrypt[_bytea](data, key [, psw [, opts]])
```

Details that decide whether this is a real replacement or a lookalike:

- `crypt`/`gen_salt`: `des`, `xdes`, `md5`, `bf`, `sha256crypt`, `sha512crypt` —
  including the strange ones. `xdes` defaults to 725 rounds, `bf` emits `$2a$`,
  and existing password hashes must keep validating.
- `encrypt`: `bf` and `aes` only, modes `cbc`/`cfb`/`ecb`, padding `pkcs`/`none`,
  key length selecting AES-128/192/256, and an IV that is clipped or
  zero-padded to the block size.
- PGP options: `cipher-algo` (`bf`, `aes128/192/256`, `3des`, `cast5`),
  `compress-algo` 0/1/2, `compress-level`, `convert-crlf`, `sess-key`,
  `s2k-mode` 0/1/3, `s2k-count`, `s2k-digest-algo`, `s2k-cipher-algo`,
  `unicode-mode`, and a decision about `disable-mdc=1` (contrib accepts it;
  I am inclined to reject it and document the deviation).
- `armor`/`dearmor`: `pgcrypto` uses its own ASCII armor, **not** RFC 9580
  armor with CRC24. This layer has to be written by hand.

### Modern curves

Two separate features that are easy to confuse:

**Inside OpenPGP messages** — the curve set is defined by RFC 9580:
Curve25519Legacy/Ed25519Legacy, NIST P-256/P-384/P-521, brainpoolP256r1/
P384r1/P512r1, and the v6 curves Ed25519, X25519, Ed448, X448.

**As SQL primitives** — a new API with no compatibility constraints:
ECDSA and ECDH over P-256/P-384/P-521, secp256k1, brainpool, Ed25519, X25519,
Ed448/X448; and, as an experiment, ML-KEM, ML-DSA and SLH-DSA.

The second one is where a Rust implementation can genuinely be better than
anything that exists today. contrib has no ECC at all, and most "crypto in the
database" extensions stop at symmetric encryption.

### Architecture

```text
                    ┌──────────────────────────────┐
   SQL              │  pgrx 0.20  (PG 15–19)       │
                    └──────────────┬───────────────┘
                                   │
        ┌──────────────────────────┼───────────────────────────┐
        │                          │                           │
   ┌────▼─────┐            ┌───────▼────────┐          ┌───────▼────────┐
   │ hashing  │            │  raw ciphers   │          │  OpenPGP       │
   │ MD5 SHA  │            │  AES Blowfish  │          │  rPGP (MIT)    │
   │ SHA-2/3  │            │  CBC CFB ECB   │          │  RFC 4880/9580 │
   │ BLAKE2   │            │  PKCS#7        │          │  + armor layer │
   └──────────┘            └────────────────┘          └───────┬────────┘
                                                               │
   ┌──────────┐            ┌────────────────┐          ┌───────▼────────┐
   │ password │            │  modern ECC    │          │  ECC backend   │
   │ DES XDES │            │  p256 p384     │          │  same crates   │
   │ bcrypt   │            │  p521 k256     │          │  + bp512 later │
   │ sha-crypt│            │  bp256 bp384   │          │                │
   └──────────┘            └────────────────┘          └────────────────┘
```

No OpenSSL. No C. `#![forbid(unsafe_code)]` in my own crates, and a dependency
set small enough to audit.

### Roadmap

| Version | Content | Blocked by |
|---|---|---|
| **0.1** | `digest`, `hmac`, `gen_random_*`, `fips_mode`, `crypt`/`gen_salt`, `encrypt*`/`decrypt*`, `armor`/`dearmor` — level-1/2 compatibility for everything except PGP | — |
| **0.2** | PGP v4: symmetric + RSA/DSA public-key, S2K, MDC, ZIP/zlib, all options | — |
| **0.3** | ECC in PGP (P-256/384/521, Ed25519, X25519) + SQL `ecdsa_*`, `ecdh` over NIST curves | — |
| **0.4** | brainpoolP256r1 / brainpoolP384r1 | — |
| **0.5** | brainpoolP512r1 | upstream `bp512`, and for PGP also rPGP |
| **0.6** | ElGamal decrypt-only (legacy corpora) | decision + upstream work |
| **1.0** | stable SQL surface, in-place upgrade from contrib `1.3`/`1.4`, deb packaging for PG 15–19 | — |

The rule I set for myself: **a crate without a consumer in the extension
within two months is a crate I close.**

### Dependency checklist

#### Crates

| Purpose | Crate | Version | License |
|---|---|---|---|
| Extension framework | `pgrx` | 0.20 | MIT |
| OpenPGP | `pgp` (rPGP) | 0.22 | MIT/Apache-2.0 |
| Hashes | `md-5`, `sha1`, `sha2`, `sha3`, `blake2` | current | MIT/Apache |
| HMAC | `hmac` | 0.13 | MIT/Apache |
| Raw ciphers | `aes`, `blowfish`, `des`, `cast5` | current | MIT/Apache |
| Modes | `cbc`, `cfb-mode`, `ecb` | current | MIT/Apache |
| Password hashes | `pwhash` (DES/XDES/MD5/bcrypt/sha-crypt in one crate) | 1.0 | MIT |
| NIST curves | `p256`, `p384`, `p521` | 0.14 | MIT/Apache |
| secp256k1 | `k256` | 0.14 | MIT/Apache |
| brainpool 256/384 | `bp256`, `bp384` | 0.14 | MIT/Apache |
| brainpool 512 | `bp512` | **does not exist** | — |
| Edwards / Montgomery | `ed25519-dalek`, `x25519-dalek` | current | BSD-3/Apache |
| Ed448 / X448 | `ed448-goldilocks` | 0.14-pre | MIT/Apache |
| Compression | `flate2` | current | MIT/Apache |
| Randomness | `getrandom`, `rand_core` | current | MIT/Apache |
| Utilities | `base64`, `uuid`, `subtle`, `zeroize` | current | MIT/Apache/BSD-3 |
| Post-quantum (exploratory) | `ml-kem`, `ml-dsa`, `slh-dsa` | current | MIT/Apache |

#### Upstream work

| Repository | Item | Why | Status |
|---|---|---|---|
| `RustCrypto/hybrid-array` | `ArraySize` for `U513` | 512-bit scalar multiplication would not compile | **done** — 0.4.15, PR #233 |
| `RustCrypto/elliptic-curves` | new `bp512` crate | the only missing modern curve | planned — issue #1914 |
| `rpgp/rpgp` | brainpool ECDH/ECDSA | rPGP parses brainpool keys but returns `Unsupported` | planned — new issue |
| `rpgp/rpgp` | ElGamal decrypt-only | pure-Rust OpenPGP has no ElGamal; needed only for old corpora | optional |
| `pgcentralfoundation/pgrx` | — | PG 15–19 already supported | no action |
| `postgres/postgres` | ECC in contrib `pgcrypto` | would be the "real" upstream | out of scope |

Why `bp512` is not hand-waved: the field modulus is 512 bits, which is exactly
where the ecosystem had a gap — `wnaf` needs `ArraySize` for 513. That gap is
now closed upstream, so `bp512` is a normal `primeorder` curve plus generated
field code, not a research project.

### Testing strategy

Compatibility claims are cheap; this is how I intend to earn them:

- **Differential testing** — the same SQL corpus runs against contrib
  `pgcrypto` and against the Rust build; every output is compared as bytes.
  This is the acceptance criterion for "level 2 compatible".
- **GnuPG interoperability** — messages produced by `gpg` must decrypt, and
  messages produced by the extension must decrypt in `gpg`.
- **Known-answer tests** — RFC 5639 parameters and OpenSSL-generated ECDSA/
  ECDH vectors for brainpool; Wycheproof where a suite exists.
- **Property tests** — `a·G == G·a`, `sqrt(x²) == |x|`, scalar reduction,
  round-trips for every cipher/mode/padding combination.
- **Fuzzing** — OpenPGP packet parsing, armor, option strings.
- **Upgrade tests** — a database created with contrib `1.3` or `1.4` must reach
  `2.0` with `ALTER EXTENSION pgcrypto UPDATE`, keeping every object.

### Non-goals

- FIPS certification. `fips_mode()` will exist for API compatibility and will
  return `false`. RustCrypto is not FIPS-validated, and I will not pretend
  otherwise.
- Network access of any kind from inside the extension.
- Key management UI. Keys are bytes; bring your own tooling.
- Replacing OpenSSL for TLS. This is about the database, not the transport.

---

## Projects

Small, focused, offline-first GNOME applications. All MIT, all on the Rust
2024 edition, all with six interface languages (English, Russian, Simplified Chinese,
Spanish, French, German) and deb packaging.

### [Cropper](https://github.com/Nebugodanesser/Cropper) — video trimmer and converter

Trim and convert video without a timeline editor's worth of UI. GStreamer
provides the preview, FFmpeg does the output, H.264/H.265/VP9 are supported,
and the whole thing stays out of your way. Light and dark themes, drag and
drop, precise cut points.

`Rust` · `GTK4` · `libadwaita` · `GStreamer` · `FFmpeg`

### [Transmitter](https://github.com/Nebugodanesser/Transmitter) — file and text sharing over Wi-Fi

The desktop starts a tiny HTTP server on the local network and shows a QR
code. The phone scans it, opens a responsive web page, and can download files,
upload files into `~/Downloads`, or exchange clipboard text. **Nothing is
installed on the phone.** Also available from the Nautilus context menu.

`Rust` · `GTK4` · `libadwaita` · `QR` · local HTTP

### [Dictate](https://github.com/Nebugodanesser/Dictate) — local Russian dictation

Offline speech recognition for Linux: GigaAM v4 (int8 CTC, ONNX), a tray
widget instead of a window, and text inserted into whatever field currently
has focus. No cloud, no account, no audio leaving the machine.

`Rust` · `ONNX Runtime` · `GigaAM` · `tray` · `Wayland`

### [OneTimePasswords](https://github.com/Nebugodanesser/OneTimePasswords) — TOTP authenticator

A minimal two-factor authenticator for GNOME. TOTP codes, automatic refresh,
light and dark themes, and no sync service in the middle. The kind of utility
that should be boring and is.

`Rust` · `GTK4` · `libadwaita` · `TOTP`

### [RecordScreen](https://github.com/Nebugodanesser/RecordScreen) — screen recorder for Wayland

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
- **Six languages, always.** English, Russian, Simplified Chinese, Spanish,
  French, German — with English as fallback.
- **deb, not Flatpak**, for the apps: they integrate with the system, not with
  a sandbox.
- **Offline by default.** A network call is a feature, not a default.
- **Test the boring parts.** The interesting code gets written once; the
  boring code gets maintained for years.

---

## Contact

- GitHub: [@Nebugodanesser](https://github.com/Nebugodanesser)
- Issues and discussions in the relevant repository are the best way to reach
  me. I read everything, even if I am slow to reply.

If you work on RustCrypto, rPGP, or PostgreSQL internals and you think this
plan is wrong somewhere — please tell me. That is the fastest way to make it
right.
