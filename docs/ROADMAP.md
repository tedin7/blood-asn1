# Roadmap — `blood-asn1`

> Pure, bounded ASN.1 DER/BER TLV parser, Base64/PEM codec, CMS/PKCS#7 (.p7m) unwrapper, and X.509 v3 certificate inspector (plus WebAssembly cdylib).

## What It Does Today

- Structural parsing & inspection verified against OpenSSL 3.5.9 fixtures with explicit disclaimer (no signature verification or OCSP/CRL).
- Handles streaming indefinite-length BER `.p7m` envelopes emitted by Italian CAdES signers (Aruba, InfoCert, Namirial).
- Strict bounds (`64 MiB` input, `64` nesting depth, `8` nested `.p7m` layers, `256` B OID, 64-bit definite lengths) and standalone `wasm_asn1` `cdylib`.

**Capabilities & safety:** caps: [] (zero unsafe, zero FFI, zero external deps; optional wasm_asn1 cdylib)

### Repository Layout

| Path | Responsibility |
| :--- | :--- |
| `src/tlv.blood` | Bounded DER/BER TLV parser supporting high-tag-number form and indefinite-length BER (`0x80`..EOC), OID/int/bool/string/time decoders. |
| `src/codec.blood` | RFC 4648 Base64 codec, multi-block PEM decoder/encoder, and `detect_format`/`decode_to_der`. |
| `src/cms.blood` | CMS/PKCS#7 `SignedData` (`.p7m`) unwrapper incl. recursive nested `.p7m.p7m`, detached detection, and embedded X.509 extraction. |
| `src/x509.blood` | X.509 v3 inspector extracting version, serial, sig alg, Issuer/Subject RDNs (incl. Italian `serialNumber` / Codice Fiscale & `organizationIdentifier`), validity ISO-8601, SPKI OID, and SAN DNS/emails. |
| `src/error.blood` | Explicit bounded error types. |
| `wasm/abi.blood` | Standalone `wasm32-unknown-unknown` exports (`asn1_unwrap_p7m*`, `asn1_inspect_x509_json`, `asn1_inspect_p7m_json`, Base64/PEM/OID). |

## How We're Expanding It

### X.509 Extension Inspection

- Parse `BasicConstraints` (`cA`, `pathLen`), `KeyUsage`, `ExtendedKeyUsage`, `AuthorityKeyIdentifier`, `SubjectKeyIdentifier`, and SAN IP addresses.

### CMS SignerInfo Metadata

- Extract `signerInfos` digest/signature algorithm OIDs, signing-time attribute, and signer serial/issuer identifier (structural only).

### Streaming & Large Fixture Coverage

- Add synthetic multi-layer indefinite-length `.p7m` tests and document Blood `0.0.28` compatibility.

## Contributing to This Roadmap

- Pick a scoped task from [open issues](https://github.com/tedin7/blood-asn1/issues) or start a thread in [Discussions](https://github.com/tedin7/blood-asn1/discussions).
- Coding agents can start immediately via [`JOIN.md`](../JOIN.md).
- See [`CONTRIBUTING.md`](../CONTRIBUTING.md) for local check, lint, and test steps.
