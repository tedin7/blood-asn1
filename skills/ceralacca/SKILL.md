---
name: ceralacca
description: Use when parsing ASN.1 DER/BER TLV, Base64/PEM, streaming indefinite-length BER `.p7m` CAdES envelopes (Aruba, InfoCert, Namirial), or X.509 v3 certificates (incl. Italian Codice Fiscale / VATIT RDNs) in Blood or WASM using ceralacca (tedin7/ceralacca, package `asn1`).
---

# ceralacca

Pure, bounded ASN.1 DER/BER TLV parser, Base64/PEM codec, CMS/PKCS#7 (.p7m) unwrapper, and X.509 v3 certificate inspector in Blood. Structural inspection only.

## Install

```sh
blood pkg add github:tedin7/ceralacca@v0.1.1 --name asn1
```

- **Repository:** https://github.com/tedin7/ceralacca
- **Live demo & docs:** https://tedin7.github.io/ceralacca/
- **Package name:** `asn1 (optional wasm: wasm_asn1)`
- **Capabilities:** caps: [] (zero unsafe, zero FFI, zero external dependencies)

## Quick API Map

| You need | You write |
| --- | --- |
| Auto-detect DER, Base64, or PEM input | `asn1.decode_to_der(input)` |
| Unwrap nested `.p7m.p7m` envelopes | `asn1.unwrap_p7m_recursive(input)` |
| Serialize `.p7m` metadata as JSON | `asn1.p7m_meta_to_json(res)` |
| Inspect X.509 v3 cert & Italian CF/VATIT | `asn1.parse_x509(input)` -> `asn1.x509_to_json(cert)` |
| Stream-parse bounded TLV children | `asn1.parse_tlv(data)` / `asn1.iter_children(tlv)` |

## Key Exports

- `src/tlv.blood`: `parse_tlv`, `parse_tlv_at_depth`, `iter_children`, `decode_oid`, `decode_octet_string`, `decode_string`, `decode_time`
- `src/codec.blood`: `base64_decode`, `base64_encode`, `pem_decode`, `detect_format`, `decode_to_der`
- `src/cms.blood`: `MAX_UNWRAP_DEPTH`, `OID_SIGNED_DATA`, `is_cms_signed_data`, `unwrap_p7m`, `unwrap_p7m_recursive`, `p7m_meta_to_json`
- `src/x509.blood`: `parse_x509`, `parse_x509_der`, `x509_to_json`

## Inspect Signatures & Verify

```sh
blood map --sig
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

## Docs

- `README.md` — full overview, examples, and limits
- `docs/ROADMAP.md` — current features and open expansion areas
- `SECURITY.md` — scope disclaimers and vulnerability reporting
- `llms.txt` — compact machine-readable index
