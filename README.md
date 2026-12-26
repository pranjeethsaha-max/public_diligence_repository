# AEGISSUITE CONTROL SOLUTIONS — Public Diligence & Verification Index

Static verification metadata (checksums, SBOMs, `govulncheck` attestations, and test reports) for standalone commercial releases. Proprietary source code and compiled binaries are maintained privately and provided under NDA / commercial license only (no free trials).

## Standalone Clean-Room Products

| Product | Diligence Artifacts |
|---|---|
| **SignaBrake** | [`./signabrake/`](./signabrake/) |
| **LatticeSift** | [`./latticesift/`](./latticesift/) |
| **PayoutVise** | [`./payoutvise/`](./payoutvise/) |

## Flagship Executable Boundary Verifier

- **`aegis-boundary-verifier`** (`POL-Q2C-001` `v1.0` offline sample verifier): https://github.com/pranjeethsaha-max/aegis-boundary-verifier

## Clean-Room & IP Boundary

- Each standalone product above is strictly separated from proprietary `aegis-core` (`IN 202641151416`) and from one another.
- No customer data, credentials, private keys, signing keys, or internal receipts are included in this repository.
