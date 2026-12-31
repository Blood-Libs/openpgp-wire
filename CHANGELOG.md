# Changelog

## v0.1.0 (2026-12-31)

- Initial release of `openpgp_wire` for Blood `v0.0.26` (`caps: []`, `0 unsafe`, zero external dependencies, freestanding `wasm32-unknown-unknown` compatible).
- Implemented table-driven OpenPGP CRC-24 (`0x1864CFB`), fast-path Radix-64 codec, and full RFC 9580 §6 ASCII Armor parser/encoder (`armor.blood`, `crc24.blood`).
- Implemented Old-format, New-format, and Partial Body Length packet framing & encoding (`packet.blood`).
- Implemented strict MPI decoding/encoding (`mpi.blood`), v3/v4/v6 Public & Secret Key packets with SHA-1/SHA-256 fingerprints, Key IDs, and S2K specifiers including RFC 9580 Argon2 (`key.blood`).
- Implemented v3/v4/v6 Signature packets with full subpacket coverage and `MAX_DEPTH = 64` embedded signature protection (`signature.blood`).
- Implemented PKESK, SKESK, One-Pass Signature, Literal Data, User ID, User Attribute, Compressed Data, SEIPD v1/v2, MDC, Marker, Trust, and Padding packets (`packet.blood`).
- Implemented Transferable Public Key (Certificate) inspector (`cert.blood`).
- Added unit tests, real GnuPG/rPGP vectors, and `std.Tape` property/fuzz tests (`openpgp_wire_tests.blood`).
