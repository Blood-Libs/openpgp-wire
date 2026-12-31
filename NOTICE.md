# Third-Party Notices and Attribution

`openpgp_wire` is an independent pure-Blood implementation of the OpenPGP binary
wire format, ASCII Armor, Radix-64, CRC-24, Signature Subpackets, MPI, Key/Fingerprint,
and Transferable Public Key inspection, written from scratch for Blood `v0.0.26`.

## Specifications

- **RFC 9580** — *OpenPGP* (IETF, July 2024): packet framing (old/new/partial body length),
  v4 and v6 key packets, fingerprints, Key IDs, S2K (Simple, Salted, Iterated+Salted, Argon2),
  v3/v4/v6 signatures and subpackets, PKESK v3/v6, SKESK v4/v6, One-Pass Signature v3/v6,
  SEIPD v1/v2, ASCII Armor, Radix-64, and CRC-24.
- **RFC 4880** — *OpenPGP Message Format* (IETF, November 2007).

## Reference Upstream Studied

- **Repository:** <https://github.com/rpgp/rpgp> (crate `pgp` `v0.23.1`)
- **Commit studied:** `5ca41487cb8f67c7efcd3ca1727e173e61d36572` (2026-12-26)
- **Original License:** `MIT OR Apache-2.0`
- **Original Authors / Copyright:** dignifiedquire (`dignifiedquire@gmail.com`) and the rPGP contributors

Test vectors in `openpgp_wire_tests.blood` include RFC 4880/9580 CRC-24 vectors and
real public test artifacts from `rpgp`'s test suite (`test_unknown_revocation_code` and
`tests/adsk.pub.asc`, licensed under `MIT OR Apache-2.0`).
