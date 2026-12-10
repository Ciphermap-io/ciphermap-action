# CipherMap PQC & CBOM Scan — GitHub Action

[![Validate Action Metadata & Shell Safety](https://github.com/Ciphermap-io/ciphermap-action/actions/workflows/ci.yml/badge.svg)](https://github.com/Ciphermap-io/ciphermap-action/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-CipherMap%20PQC%20%26%20CBOM%20Scan-7c3aed?logo=github)](https://github.com/marketplace/actions/ciphermap-pqc-cbom-scan)
[![Latest Release](https://img.shields.io/github/v/release/Ciphermap-io/ciphermap-action?label=release&color=7c3aed)](https://github.com/Ciphermap-io/ciphermap-action/releases/latest)
[![CycloneDX CBOM](https://img.shields.io/badge/CycloneDX-1.6%20%26%201.7%20CBOM-0ea5e9)](https://cyclonedx.org/tool-center/)
[![SARIF 2.1.0](https://img.shields.io/badge/GitHub%20Code%20Scanning-SARIF%202.1.0-10b981)](https://www.ciphermap.io/github?utm_source=github_action&utm_medium=badge&utm_campaign=marketplace_action&utm_content=sarif_badge)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg)](LICENSE)

Zero-egress post-quantum cryptography (PQC) code, bytecode (`.jar`/`.whl`/`.dll`), and keystore (`.jks`/`.p12`) discovery across **12 languages** directly inside your GitHub Actions runner — uploading **SARIF 2.1.0** to **GitHub Security → Code Scanning**, rendering a rich **$GITHUB_STEP_SUMMARY** + optional **PR Readiness Comment** & inline **PR Annotations**, and generating deterministic **CycloneDX 1.7 (ECMA-424) CBOM** artifacts with **zero source code leaving your workflow**.

- **5-Second Copy-Paste Quickstart** below · **78 Pre-Scanned OSS PQC Scorecards:** [ciphermap.io/scan](https://www.ciphermap.io/scan)
- **2027 100-Day TLS & PQC Benchmark (5,818 Domains):** [ciphermap.io/benchmarks](https://www.ciphermap.io/benchmarks) · **Offline In-Browser CBOM Verifier:** [ciphermap.io/verify](https://www.ciphermap.io/verify)
- **Signed Offline CLI & Guided Evaluation Key (`CIPHERMAP_LICENSE`):** [ciphermap.io/eval-pack](https://www.ciphermap.io/eval-pack) · [Book 25-Min Live Walkthrough](https://www.ciphermap.io/book) · [Commercial Plans](https://www.ciphermap.io/pricing)
- **Dedicated GitHub Actions & Air-Gapped Runner Guide:** [ciphermap.io/github](https://www.ciphermap.io/github) · **3PAO / QSA Assessor Workbench:** [ciphermap.io/for-assessors](https://www.ciphermap.io/for-assessors)

---

## 1. Quickstart (`5 Seconds` — Zero Secrets via GitHub OIDC)

Add `.github/workflows/ciphermap-pqc.yml` with `id-token: write` to run **keyless Free 12-language PQC Discovery + GitHub Security Code Scanning SARIF 2.1.0 + Job Step Summary** across Linux, macOS, and Windows (`amd64` & `arm64`) runners — no API keys or secrets required:

```yaml
name: PQC Security Scan (Keyless OIDC)
on: [push, pull_request]

permissions:
  contents: read
  id-token: write          # Keyless GitHub OIDC runner verification (zero secrets)
  security-events: write   # Uploads SARIF 2.1.0 to GitHub Security -> Code Scanning

jobs:
  pqc-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: Ciphermap-io/ciphermap-action@v1
        with:
          fail-on: high
```

### Private Repos Without GitHub Advanced Security (GHAS)
GitHub Code Scanning (`upload-sarif`) requires GHAS on private repositories. If your private repository does not have GHAS enabled, set `upload-sarif: "false"` and enable `annotate-pr: "true"` + `post-pr-comment: "true"` to get native inline PR diff annotations, a collapsible Top-10 findings table, and an idempotent PR Readiness Comment at **$0 extra cost**:

```yaml
permissions:
  contents: read
  id-token: write
  pull-requests: write

jobs:
  pqc-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: Ciphermap-io/ciphermap-action@v1
        with:
          fail-on: high
          upload-sarif: "false"
          annotate-pr: "true"
          post-pr-comment: "true"
```

### PR Diff-Only Mode (Block Only Newly Introduced PQC Debt)
Adopt a blocking PR gate on Day 1 without getting blocked by legacy RSA/ECDSA debt:

```yaml
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0   # Required so git merge-base can resolve the PR diff
      - uses: Ciphermap-io/ciphermap-action@v1
        with:
          diff-only: "true"
          exclude-vendored: "true"
          fail-on: high
          post-pr-comment: "true"
```

### Monorepo Matrix Workflow (Scoped SARIF & PR Comments)
Use `path` and `sarif-category` so parallel matrix jobs never overwrite each other's Code Scanning alerts or PR comments:

```yaml
  pqc-matrix:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: [services/payments, services/auth, infra/edge]
    steps:
      - uses: actions/checkout@v7
      - uses: Ciphermap-io/ciphermap-action@v1
        with:
          path: ${{ matrix.service }}
          sarif-file: ciphermap-${{ strategy.job-index }}.sarif
          sarif-category: ciphermap-${{ matrix.service }}
          fail-on: high
          post-pr-comment: "true"
```

### Add `CIPHERMAP_LICENSE` for CNSA 2.0 Gate + CycloneDX 1.7 CBOM
Store your guided evaluation, Single-Repo Audit, or Enterprise Fleet license key as `CIPHERMAP_LICENSE` in **Settings → Secrets and variables → Actions** to unlock `--target cnsa-2.0`, CycloneDX 1.7 CBOMs, HTML CBOM Explorer, SLSA v1.1 hybrid PQC provenance, and 17-mandate compliance reports (including `eu-nis2` and `pci-dss-4`):

```yaml
      - uses: Ciphermap-io/ciphermap-action@v1
        with:
          fail-on: high
          target: cnsa-2.0
          include-archives: "true"
          cbom-file: ciphermap-cbom-1.7.json
          cbom-spec-version: "1.7"
          cbom-html-file: ciphermap-cbom-explorer.html
          compliance-framework: eu-nis2
          license-key: ${{ secrets.CIPHERMAP_LICENSE }}
```

---

## 2. Enterprise Supply-Chain Hardened Workflow (`StepSecurity` + 40-Char SHA Pin)

For regulated financial, defense (`CMMC 2.0` / `CNSA 2.0`), and `FedRAMP` environments enforcing immutable commit-SHA pinning, `actions/cache`, and `step-security/harden-runner` egress policies:

```yaml
name: CipherMap PQC, CNSA 2.0 & Signed CBOM Gate
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read
  security-events: write

jobs:
  pqc:
    runs-on: ubuntu-latest
    steps:
      - name: Harden GitHub Runner (StepSecurity)
        uses: step-security/harden-runner@ec9f2d5744a09debf3a187a3f4f675c53b671911 # v2.13.0
        with:
          egress-policy: block
          allowed-endpoints: >
            github.com:443
            api.github.com:443
            www.ciphermap.io:443

      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Cache CipherMap CLI v1.0.7
        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
        with:
          path: ~/.local/bin
          key: ciphermap-${{ runner.os }}-${{ runner.arch }}-v1.0.7

      - name: Run CipherMap Zero-Egress PQC & CBOM Gate
        id: pqc
        uses: Ciphermap-io/ciphermap-action@v1 # Or pin the v1.0.7 40-char commit SHA from the Release page
        with:
          fail-on: high
          target: cnsa-2.0
          include-archives: "true"
          exclude-vendored: "true"
          cbom-file: ciphermap-cbom-1.7.json
          cbom-spec-version: "1.7"
          compliance-framework: oscal
          license-key: ${{ secrets.CIPHERMAP_LICENSE }}

      - name: Print Machine-Readable Outputs
        if: always()
        run: |
          echo "Grade=${{ steps.pqc.outputs.grade }} Risk=${{ steps.pqc.outputs.risk-density }} Total=${{ steps.pqc.outputs.findings-total }}"
```

### Air-Gapped Self-Hosted Runners (`0` Outbound Network Calls)
If `/usr/local/bin/ciphermap` (or `~/.local/bin/ciphermap` or `~/.cache/ciphermap/bin/ciphermap`) matching `cli-version` (`v1.0.7`) is pre-baked onto a self-hosted GitHub Enterprise Server runner image, `ciphermap-action` automatically detects the local binary and makes **zero** outbound `curl` calls — running 100% under `egress-policy: block` without even needing `www.ciphermap.io:443` allowlisted.

> **Security Note on `pull_request_target` & Custom App Tokens:** Always trigger PR scans using `on: pull_request`, never `on: pull_request_target` with an untrusted fork checkout. When `post-pr-comment: "true"` is enabled, the action validates HTTPS GitHub/GHES origins, disables HTTP redirects (`NoRedirectHandler`), deduplicates comments authored by the authenticated token login (falling back to `github-actions[bot]` for default `GITHUB_TOKEN` runs), escapes all Markdown cells, and gracefully skips fork PRs with read-only tokens.

---

## 3. Inputs & Outputs

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `path` | No | `.` | Directory to scan (single-file paths are supported for `scan`/`report`; `cbom-file` requires a directory) |
| `fail-on` | No | `high` | Severity threshold that fails the workflow (`info`, `low`, `medium`, `high`, `critical`, `none`) |
| `target` | No | `""` | Compliance target profile (`cnsa-2.0`, `fips-140-3`, `nist-sp-800-56b`, `bsi-tr-02102`, `anssi-pqc`) |
| `license-key` | No | `""` | Signed `CIPHERMAP_LICENSE` secret (`CIPHERMAP-TEAM-...`, `CIPHERMAP-ENTERPRISE-...`, or guided evaluation key) |
| `diff-only` | No | `false` | Scan only committed lines changed in the PR/branch (`--diff`; requires `fetch-depth: 0`) |
| `diff-base` | No | `""` | Optional trusted Git base ref for `diff-only: "true"` (`--diff-base`; auto-detects `GITHUB_BASE_REF`) |
| `exclude-vendored` | No | `false` | Exclude `vendor/`, `third_party/`, `extern/`, etc. across `scan`, `cbom`, `report`, and `fix` |
| `cli-version` | No | `v1.0.7` | Exact CipherMap CLI version verified prior to scan execution |
| `installer-sha256` | No | `ee8493...` | SHA-256 of `install.sh` when falling back to the standalone installer |
| `sarif-file` | No | `ciphermap.sarif` | Output path for the SARIF 2.1.0 report |
| `upload-sarif` | No | `true` | Upload SARIF 2.1.0 to GitHub Code Scanning (`set false` on private repos without GHAS) |
| `sarif-category` | No | `""` | Optional Code Scanning SARIF category to isolate matrix jobs (also scopes PR comment marker) |
| `sarif-wait-for-processing` | No | `false` | Wait for GitHub Code Scanning to finish processing the uploaded SARIF before completing |
| `cbom-file` | No | `""` | Emit deterministic CycloneDX `1.6` or `1.7` (ECMA-424) CBOM JSON |
| `cbom-spec-version` | No | `1.7` | CycloneDX CBOM specification version (`1.6` or `1.7`) |
| `cbom-html-file` | No | `""` | Emit standalone zero-backend Interactive HTML CBOM Explorer |
| `attest-slsa` | No | `false` | Emit Hybrid PQC (`Ed25519 + ML-DSA-65`) SLSA v1.1 DSSE provenance (with `pqc-device-key`) |
| `pqc-device-key` | No | `""` | Path to composite `Ed25519 + ML-DSA-65` seed JSON file when `attest-slsa: "true"` |
| `compliance-framework` | No | `""` | Emit regulatory report (`cnsa-2.0`, `pci-dss-4`, `fedramp`, `cmmc`, `eu-dora`, `eu-nis2`, `eu-cra`, `oscal`, `crosswalk`, `all`, etc.) |
| `compliance-output` | No | `""` | Custom output path for `compliance-framework` report |
| `wrapper-target` | No | `""` | Generate zero-code PQC edge wrapper (`auto`, `envoy`, `nginx`, `haproxy`, `caddy`, `traefik`, `apache`, `stunnel`, `k8s-sidecar`, `ipsec`, `cert-manager`, `cnsa-2.0`) |
| `wrapper-output-dir` | No | `""` | External output directory (outside `path`) for `wrapper-target` artifacts |
| `include-archives` | No | `false` | Inspect packaged `.jar`, `.war`, `.ear`, `.whl`, `.apk`, `.aab`, `.nupkg`, `.zip` archives |
| `baseline-file` | No | `""` | Compare against a prior scan JSON baseline to gate PRs on continuous PQC drift |
| `vendor-sla` | No | `false` | Emit Third-Party Vendor PQC SLA procurement scorecard (`ciphermap-vendor-sla.json`) |
| `annotate-pr` | No | `false` | Opt-in: emit up to 10 native GitHub workflow annotations (`::error`/`::warning`) on PR diffs |
| `post-pr-comment` | No | `false` | Opt-in: upsert a single idempotent PQC & CBOM readiness comment on pull requests (`pull-requests: write`) |
| `args` | No | `""` | Extra whitespace-delimited CLI flags passed safely as argv elements |

### Outputs

| Output | Description |
|---|---|
| `sarif-file` | Path of the SARIF 2.1.0 report written by the scan |
| `cbom-file` | Path of the generated CycloneDX 1.6 / 1.7 CBOM JSON (when `cbom-file` is set) |
| `cbom-html-file` | Path of the standalone Interactive HTML CBOM Explorer (when `cbom-html-file` is set) |
| `cbom-slsa-file` | Path of the Hybrid PQC SLSA v1.1 DSSE provenance file (when `attest-slsa` is enabled) |
| `compliance-file` | Path of the generated compliance working paper (when `compliance-framework` is set) |
| `drift-file` | Path of the continuous PQC drift report (`ciphermap-drift.json` when `baseline-file` is set) |
| `vendor-sla-file` | Path of the Vendor PQC SLA scorecard (`ciphermap-vendor-sla.json` when `vendor-sla` is enabled) |
| `wrapper-output-dir` | Directory containing generated zero-code PQC edge wrappers (when `wrapper-target` is set) |
| `grade` | Canonical PQC Readiness Grade (`A+` through `F`, or `N/A`) |
| `risk-density` | Normalized repository PQC risk density score |
| `findings-total` | Total active (non-suppressed) findings detected |
| `findings-critical` | Active `CRITICAL` severity findings count |
| `findings-high` | Active `HIGH` severity findings count |
| `summary-file` | Path of the generated Markdown readiness summary file |

---

## 4. OWASP Dependency-Track (`v4.12–4.14` & `v5.x Hyades`) & External CBOM Import

CipherMap supports **both** native OWASP Dependency-Track `v5.x` (`Hyades` `cryptographic-asset` ingestion) **and** Dependency-Track `v4.12.x–4.14.x` (`--dt-compat auto` projects `cryptographic-asset` components into lossless `cdx:cbom:*` file carriers with async token polling and readback verification so `4.x` never silently drops cryptographic assets). Note: omit `--offline` when using `--push-url`, because Dependency-Track delivery sends the CBOM over HTTPS to your configured server:

```yaml
      - name: Push Signed CBOM to OWASP Dependency-Track (v4 or v5 Auto-Detect)
        env:
          CIPHERMAP_LICENSE: ${{ secrets.CIPHERMAP_LICENSE }}
          CIPHERMAP_DEPENDENCY_TRACK_API_KEY: ${{ secrets.DTRACK_API_KEY }}
          DTRACK_URL: ${{ secrets.DTRACK_URL }}
          DTRACK_PROJECT_UUID: ${{ secrets.DTRACK_PROJECT_UUID }}
        run: |
          if [ -n "${CIPHERMAP_DEPENDENCY_TRACK_API_KEY:-}" ]; then
            "${CIPHERMAP_EXECUTABLE:-ciphermap}" cbom . \
              --no-telemetry \
              --include-archives \
              --spec-version 1.6 \
              --dt-compat auto \
              --push-url "${DTRACK_URL}" \
              --project-id "${DTRACK_PROJECT_UUID}"
          fi
```

### Normalize External CBOMs / SBOMs into CycloneDX 1.7 (`--import-external`)
Ingest existing IBM `cbomkit`, Trivy, Syft, or SandboxAQ BOM documents and normalize them into deterministic CycloneDX 1.7 (ECMA-424) with zero egress:

```yaml
      - name: Normalize External BOM to CycloneDX 1.7
        run: |
          "${CIPHERMAP_EXECUTABLE:-ciphermap}" cbom . \
            --offline \
            --no-telemetry \
            --import-external external-bom.json \
            --spec-version 1.7 \
            -o normalized-cbom-1.7.json
```

---

## 5. Shift-Left Companion: Local `stdio` MCP Referee (`Claude Code`, `Cursor`, `Windsurf`)

Pair this CI gate with [`Ciphermap-io/ciphermap-mcp`](https://github.com/Ciphermap-io/ciphermap-mcp) (`@ciphermap/mcp` on npm) so AI coding assistants never introduce Round-3 `kyber768` drafts, `RSA-2048`/`SHA-1` regressions, or Trojan Unicode `.cursorrules` / `CLAUDE.md` configs (`IMM-AICFG-001`) before opening a PR.

---

*Maintained by **Ciphermap Technologies LLC** ([www.ciphermap.io](https://www.ciphermap.io), Denver, CO, USA) — independent and unaffiliated with unrelated third-party domains.*
