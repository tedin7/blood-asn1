# Changelog — `ceralacca`

All notable changes to this project will be documented in this file.

## [Unreleased]
- Added GitHub Pages editorial showcase & interactive `.p7m` envelope inspector (`index.html`, `site/*`).
- Added agent skill (`skills/ceralacca/SKILL.md`), `AGENTS.md`, `SECURITY.md`, and `CHANGELOG.md`.

## [0.1.1]
- Bounded DER/BER TLV parser with indefinite-length BER support (`0x80`..EOC).
- CMS/PKCS#7 `.p7m` recursive unwrapper, X.509 v3 inspector (incl. Italian `serialNumber` / `organizationIdentifier`), and `wasm_asn1` cdylib.
