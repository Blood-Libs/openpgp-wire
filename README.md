# openpgp_wire

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/openpgp-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/openpgp-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/openpgp-wire@v0.1.0 --name openpgp_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/openpgp-wire/](https://blood-libs.github.io/openpgp-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.372 ms | 1.006 ms | **Blood 2.70× faster** |
| WASM32 `Oz` gz | 31.3 KiB | 265.3 KiB | -88% |
| Native ELF / RSS | 258.7 KiB / 1920 KiB | 1338.2 KiB / 3300 KiB | -81% ELF |
| LLVM Tests | 17/17 passed (1.37s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure-Blood (`v0.0.26`) parser, encoder, and certificate inspector for the **OpenPGP binary wire format (RFC 9580 / RFC 4880)**, **ASCII Armor + Radix-64 + CRC-24** (`0x1864CFB`), **Signature Subpackets**, **v4/v6 Key Fingerprints & Key IDs**, and **MPIs (Multi-Precision Integers)**.

- **`caps: []`**, **`0 unsafe`**, **`0 extern service`**, **zero external dependencies** (uses only Blood `std`, including `std.crypto.sha1` and `std.crypto.sha256`).
- Zero disk/network I/O — runs identically on Native x86_64/arm64 LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (**0 host imports**).
- Performance-first design: zero-copy `[u8]` packet body slicing for fixed/indeterminate packets, 256-entry `u32` table-driven CRC-24, 256-byte Radix-64 lookup tables with contiguous 4-byte fast path, `std.bytes.load_u{16,32}_be`, pre-sized `Vec`/`Bytes` allocations, and `MAX_DEPTH = 64` recursion guard.

## Installation

Add `openpgp_wire` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    caps: []
    deps: [
        Dep { name: "openpgp_wire", caps: [] }
    ]
}
```

## Quick Start

```blood
namespace example;

pub fn inspect_key(armored: [u8]) -> str fails { openpgp_wire.Error } {
    let cert = openpgp_wire.parse_armored_certificate(armored)?
    let fp = cert.primary_fingerprint()?.to_hex()
    let uid = cert.primary_user_id() ?? "<none>"
    "$fp $uid"
}
```

## Feature & Parity Matrix vs `rpgp` (`pgp` v0.23.1)

| Area | `openpgp_wire` v0.1.0 | Notes |
|---|---|---|
| ASCII Armor (`decode_armor`, `decode_armor_strict`, `decode_all_armor`, `encode_armor`) | Full | `PUBLIC KEY BLOCK`, `PRIVATE KEY BLOCK`, `MESSAGE`, `SIGNATURE`, `SIGNED MESSAGE`, `ARMORED FILE`, `MESSAGE, PART X/Y`; headers, CRLF, 64/76 cols, optional & strict CRC-24 |
| Table-driven CRC-24 (`0x1864CFB`, init `0xB704CE`) | Full | 256×`u32` lookup table, one-shot & streaming `Crc24` |
| Packet Framing (Old 1B/2B/4B/Indeterminate, New 1B/2B/5B/Partial Body) | Full | Continuous Partial Body Length reassembly; enforces RFC 9580 §4.2.1.4 minimum 512B first chunk |
| MPI (`decode_mpi`, `encode_mpi`, `Mpi.from_bytes`) | Full | Strict MSB / `leading_zeros` validation, `MAX_MPI_BITS = 16384` |
| Public Key / Subkey (v2/v3/v4/v6) | Full | RSA, DSA, Elgamal, ECDSA, ECDH, EdDSALegacy, X25519, X448, Ed25519, Ed448; exact v4 SHA-1 (20B) & v6 SHA-256 (32B) fingerprints + 8B Key ID |
| Secret Key / Subkey & S2K | Full | Usage `0`, `1..252` Legacy CFB, `253` AEAD, `254` CFB+SHA1, `255` Malleable CFB; Simple, Salted, Iterated+Salted (`decode_s2k_count`), Argon2 (`decode_argon2_memory_kib`), v6 S2K length checks |
| Signature Packet (v2/v3/v4/v6) & Subpackets | Full | All 27 standard subpackets (2..39) + Experimental/Unknown, critical bit, recursive `EmbeddedSignature` bounded by `MAX_DEPTH = 64`, v6 salt length check |
| All Standard Packet Tags | Full | PKESK (v3/v6), Signature (2), SKESK (v4/v6), OPS (v3/v6), SecretKey (5), PublicKey (6), SecretSubkey (7), CompressedData (8), SymEncryptedData (9), Marker (10), LiteralData (11), Trust (12), UserId (13), PublicSubkey (14), UserAttribute (17), SEIPD (v1/v2), MDC (19), Padding (21) |
| Transferable Public Key Inspector (`cert.blood`) | Full | Groups primary key, direct-key sigs, revocations, certified User IDs, User Attributes, and bound subkeys; resolves primary UID, key flags, and expiration |
| Cryptographic signing / verification / decryption / decompression | Out of scope (wire layer) | Focused strictly on wire parsing, encoding, framing, fingerprinting, and certificate inspection |

## Verification

```sh
blood check
blood lint
blood test --engine vm
```

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `pgp` 0.23.1 using identical fixtures, identical FNV-1a 64-bit output checksums (`11822199401563638610`), ABBA interleaving, and `5×` liveness gates. Full harness and all 108 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 107-openpgp-wire Benchmark Workload (RFC 4880 / RFC 9580 ASCII Armor, CRC-24, Packet Framing, v4 Keys/Fingerprints, Signatures & Subpackets)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.372 ms/call | 1.006 ms/call | **Blood 2.70× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1920 KiB | 3300 KiB | -42% |
| **Native ELF binary** (stripped release) | 258.7 KiB | 1338.2 KiB | -81% |
| **Release build time** (cold) | 2.6s | 39.6s | 15.2× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.510 ms/call | 1.534 ms/call | **Blood 3.01× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 117.0 KiB / **39.9 KiB** | 1146.1 KiB / 378.1 KiB | -89% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 75.7 KiB / **31.3 KiB** | 679.9 KiB / 265.3 KiB | -88% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=17 executed=17 passed=17 failed=0 skipped=0 refused=0` (1.37s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.70× faster natively** (`0.372 ms` vs `1.006 ms`) and **Blood is 3.01× faster in WASM32** (-88% `Oz` gz), with `0 unsafe`, `caps: []`, -81% native ELF, and -42% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for RFC references and attribution to `rpgp/rpgp`.
