# blood-asn1

[![BloodPkg](https://bloodpkg.org/badge/tedin7/blood-asn1.svg)](https://bloodpkg.org/pkg/tedin7/blood-asn1/)

[![CI](https://github.com/tedin7/blood-asn1/actions/workflows/ci.yml/badge.svg)](https://github.com/tedin7/blood-asn1/actions/workflows/ci.yml) &nbsp; [Roadmap](docs/ROADMAP.md) · [Join with an agent](JOIN.md) · [Contributing](CONTRIBUTING.md) · [llms.txt](llms.txt)

Pure, bounded ASN.1 DER/BER TLV parser, Base64/PEM codec, CMS/PKCS#7 SignedData (`.p7m`) unwrapper, and X.509 v3 certificate inspector written in [Blood](https://github.com/anomalyco/blood).

Independent project — **not** part of the official Blood distribution. Built with AI assistance and verified with Blood `0.0.19` against OpenSSL `3.5.9` fixtures.

> **Security disclaimer:** This library performs **structural parsing and inspection only**. It does **not** perform cryptographic signature verification, digest checking, certificate chain validation, trust-anchor verification, or live OCSP/CRL revocation checks. Do not treat unwrapped payloads or parsed certificate fields as cryptographically authenticated.

## Capabilities & Safety

- **`asn1` (core package):** `caps: []`, zero `unsafe`, zero FFI, zero external dependencies.
- **`wasm_asn1` (`wasm/` subpackage):** `caps: []`, zero `unsafe`, `ffi: Ffi { symbols: ["asn1_*"] }` for WebAssembly / C ABI exports over `asn1`.

## Features

1. **Bounded ASN.1 DER & BER TLV Parser (`src/tlv.blood`)**
   - `parse_tlv`, `parse_tlv_at_depth`, `parse_tlv_slice`, `iter_children`, `iter_children_at_depth`, `child_cursor` / `next_child`.
   - Supports short/long definite lengths, high-tag-number form (base-128), and **indefinite-length BER (`0x80` ... `0x00 0x00` EOC)** using an explicit stack scanner (used by streaming CAdES `.p7m` signers such as Aruba, InfoCert, and Namirial).
   - Decoders: `decode_oid` / `decode_oid_bytes`, `decode_boolean`, `decode_integer_bytes` / `u64` / `i64` / `hex`, `decode_octet_string` (including recursive concatenation of constructed BER `0x24` chunks), `decode_bit_string` (primitive and constructed BER), `decode_string` (`UTF8String`, `PrintableString`, `IA5String`, `NumericString`, `VisibleString`, `GeneralString`, `TeletexString`/`T61String`, `BMPString` UTF-16BE with surrogate pairs, `UniversalString` UTF-32BE), and `decode_time` (`UTCTime` with RFC 5280 year pivot and `GeneralizedTime` -> ISO-8601).

2. **Base64 & PEM Codec (`src/codec.blood`)**
   - `base64_decode`, `base64_decode_str`, `base64_encode`, `base64_encode_lines` (RFC 4648; skips ASCII whitespace on decode).
   - `pem_decode`, `pem_decode_str`, `pem_decode_all`, `pem_encode` (validates matching `BEGIN`/`END` labels).
   - `detect_format` and `decode_to_der`: auto-detects raw DER/BER, Base64, and PEM-wrapped `.p7m` / `.crt` / `.cer` inputs.

3. **CMS / PKCS#7 SignedData (`.p7m`) Unwrapper (`src/cms.blood`)**
   - `unwrap_p7m`, `unwrap_p7m_der`, `unwrap_p7m_recursive`, `unwrap_p7m_recursive_with_limit`, `is_cms_signed_data`, `p7m_meta_to_json`.
   - Extracts `encapContentInfo.eContent` (both definite and indefinite-length constructed `OCTET STRING`s) and handles detached signatures (`detached: true`).
   - Recursively unwraps nested `.p7m.p7m` envelopes up to `MAX_UNWRAP_DEPTH` (`8`).
   - Collects all embedded X.509 certificates from `SignedData.certificates` (`[0] IMPLICIT`) across every unwrapped layer.

4. **X.509 v3 Certificate Inspector (`src/x509.blood`)**
   - `parse_x509`, `parse_x509_der`, `parse_x509_slice`, `x509_to_json`.
   - Extracts version (`1`/`2`/`3`), lowercase serial hex, signature algorithm OID, Issuer and Subject RDNs (`CN`, `O`, `OU`, `C`, `serialNumber` / Codice Fiscale `2.5.4.5`, `givenName`, `surname`, `organizationIdentifier` `2.5.4.97`, `emailAddress`, plus full `entries`), Validity `not_before`/`not_after` ISO-8601 strings, SubjectPublicKeyInfo algorithm OID, and SubjectAltName `dns` / `emails`.

## Limits

| Constant | Value | Purpose |
|---|---|---|
| `MAX_INPUT_BYTES` | `67_108_864` (64 MiB) | Maximum input and reconstructed chunk size |
| `MAX_DEPTH` | `64` | Maximum ASN.1 nesting depth |
| `MAX_UNWRAP_DEPTH` | `8` | Maximum nested CMS `.p7m` unwrap layers |
| `MAX_OID_LEN` | `256` | Maximum encoded OID content length in bytes |
| `MAX_LENGTH_BYTES` | `8` | Maximum definite length octets (64-bit) |

## Installation

```sh
blood pkg add github:tedin7/blood-asn1@v0.1.1 --name asn1
```

No `caps` or `grants` are required for the core `asn1` package.

## Build & Test

```sh
# Type-check both packages
blood check --all-errors

# Run tests (fast dev build for iteration, release for final check)
blood test --dev
blood test --release

# Lint
blood lint

# Build WebAssembly cdylib
blood build wasm --target wasm32-unknown-unknown --emit cdylib --release -o dist/asn1.wasm
```

## WebAssembly Exports (`wasm_asn1`)

- `asn1_abi_version() -> u32` (`1`)
- `asn1_detect_format(input) -> i32` (`0` = DER/BER, `1` = Base64, `2` = PEM)
- `asn1_base64_decode(input, mut out) -> i64`
- `asn1_base64_encode(input, mut out) -> i64`
- `asn1_pem_decode(input, mut out) -> i64`
- `asn1_decode_oid(bytes, mut out) -> i64`
- `asn1_unwrap_p7m(input, mut out) -> i64`
- `asn1_unwrap_p7m_recursive(input, mut out) -> i64`
- `asn1_inspect_x509_json(input, mut out) -> i64`
- `asn1_inspect_p7m_json(input, mut out) -> i64`

Status codes returned by buffer-writing exports: `>= 0` bytes written, `-1` malformed, `-2` output buffer too small, `-3` input too large, `-4` depth limit exceeded, `-5` not CMS SignedData, `-6` unsupported construct.

## License

MIT — see [LICENSE](LICENSE).
