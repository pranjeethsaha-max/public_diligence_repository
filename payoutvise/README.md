# PayoutVise — Public Verification & Diligence Notice

Published by **AEGISSUITE CONTROL SOLUTIONS**

> **Notice:** Proprietary source code and compiled binaries are maintained privately and are not distributed publicly. This directory provides public verification metadata only.

## Verification Artifacts

- **Checksums:** `SHA256SUMS.txt`
- **SBOM:** CycloneDX `sbom.cdx.json` (note: current artifact metadata reflects the `v1.3.0-adapter-ready` baseline; frozen commercial release tag is `v1.1.0`)
- **Vulnerability Scan:** `govulncheck.txt`
- **Test Output:** `test_report.txt`
- **Scope Note:** Verified under Windows `CGO_ENABLED=0` scope; CI `-race` validation and external `internal/license` key-rotation checks are tracked as pre-close diligence gates under NDA.

## Clean-Room & IP Boundary

- Standalone clean-room product, strictly separated from `aegis-core` (`IN 202641151416`) and other portfolio repositories.
- No customer data, signing keys, `license.json`, local paths, or internal receipts are included.

## Commercial & Diligence Inquiries

Source code, binaries, and full diligence packets are available under NDA / commercial license only (no free trials).
