# openpgp_wire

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
export BLOOD_DB=/tmp/blood-107-openpgp-wire-db
export BLOOD_PKG_CACHE=/tmp/blood-107-openpgp-wire-pkg-cache
blood check
blood lint
blood test --engine vm
```

## License & Credits

Licensed under the **MIT License** (see [LICENSE](LICENSE)). See [NOTICE.md](NOTICE.md) for RFC references and attribution to `rpgp/rpgp`.
