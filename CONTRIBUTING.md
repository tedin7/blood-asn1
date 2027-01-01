# Contributing to `blood-asn1`

Thanks for contributing to `blood-asn1`! Contributions from both humans and coding agents are welcome. For a fast agent-ready prompt, see [`JOIN.md`](JOIN.md).

## Requirements

- [Blood](https://github.com/anomalyco/blood) toolchain `0.0.28` (verified in CI)

## Project Layout

| Path | What Lives Here |
| :--- | :--- |
| `src/tlv.blood` | Bounded DER/BER TLV parser supporting high-tag-number form and indefinite-length BER (`0x80`..EOC), OID/int/bool/string/time decoders. |
| `src/codec.blood` | RFC 4648 Base64 codec, multi-block PEM decoder/encoder, and `detect_format`/`decode_to_der`. |
| `src/cms.blood` | CMS/PKCS#7 `SignedData` (`.p7m`) unwrapper incl. recursive nested `.p7m.p7m`, detached detection, and embedded X.509 extraction. |
| `src/x509.blood` | X.509 v3 inspector extracting version, serial, sig alg, Issuer/Subject RDNs (incl. Italian `serialNumber` / Codice Fiscale & `organizationIdentifier`), validity ISO-8601, SPKI OID, and SAN DNS/emails. |
| `src/error.blood` | Explicit bounded error types. |
| `wasm/abi.blood` | Standalone `wasm32-unknown-unknown` exports (`asn1_unwrap_p7m*`, `asn1_inspect_x509_json`, `asn1_inspect_p7m_json`, Base64/PEM/OID). |

## Local Checks

Use the fast dev loop while iterating, then run the full CI gate before opening a PR:

```sh
# Fast inner loop
blood check --all-errors
blood test --dev

# Full verification gate (matches CI)
blood check --all-errors
blood lint
BLOOD_NO_VERDICT_CACHE=1 blood test
```

If modifying `wasm/`, also rebuild the WebAssembly `cdylib` target documented in `README.md`.

## Guidelines

1. **Preserve capability boundaries:** caps: [] (zero unsafe, zero FFI, zero external deps; optional wasm_asn1 cdylib). Do not add unnecessary capabilities, `unsafe`, or third-party dependencies.
2. **One focused change per PR:** Keep diffs minimal and add deterministic unit tests for behavior changes.
3. **Public hygiene:** Use a noreply Git commit email; never commit secrets, tokens, private paths, or personal data.
4. **Honest verification:** List the exact commands you ran in your PR description. If you did not run optional checks (root-only kernel tests, Android device builds, or WASM smoke tests), say so clearly.

## PR Checklist

- [ ] Focused diff addressing a single issue or feature
- [ ] `blood check --all-errors` passes
- [ ] `blood lint` reports 0 findings
- [ ] `BLOOD_NO_VERDICT_CACHE=1 blood test` passes
- [ ] Tests added/updated for new behavior or bug fixes
- [ ] Documentation (`README.md`, `docs/ROADMAP.md`, `llms.txt`) updated if public API or limits changed
- [ ] Contributions are licensed under MIT (see [`LICENSE`](LICENSE))
