# Security Policy — `ceralacca`

## Scope & Guarantees

- **Structural parsing and inspection only.** `ceralacca` does **NOT** verify cryptographic signatures, digests, certificate chains, trust anchors, or OCSP/CRL revocation status.
- Strict parser bounds prevent resource exhaustion: `MAX_INPUT_BYTES = 64 MiB`, `MAX_DEPTH = 64`, `MAX_UNWRAP_DEPTH = 8`, `MAX_OID_LEN = 256`, `MAX_LENGTH_BYTES = 8`.
- Core package `asn1` declares `caps: []`, zero `unsafe`, zero FFI, and zero external dependencies.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities privately via **GitHub Security Advisories** on this repository:
`https://github.com/tedin7/ceralacca/security/advisories/new`

Include:
- Affected version / commit SHA
- Minimal reproduction steps or test case
- Expected vs. actual behavior and impact assessment

We aim to acknowledge reports within 72 hours and coordinate a fix before public disclosure.

## Supported Versions

Only the latest release tag (`v0.1.1`) and `main` branch receive security fixes.
