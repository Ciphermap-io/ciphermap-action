# Security Policy

## Supported Versions

| Version | Tag | Supported |
|---|---|---|
| `v1.0.7` | `v1` / `v1.0.7` | ✅ Active |
| `< v1.0.7` | `v1.0.6`, `v1.0.5` | ⚠️ Upgrade to `v1.0.7` |

## Zero-Egress & Supply-Chain Security Model

1. **No Shell Interpolation of Workflow Inputs:** Every `inputs.*` parameter in `action.yml` is passed exclusively via step `env:` variables into quoted `bash` arrays (`set -euo pipefail`), preventing GitHub Actions expression-injection (`${{ ... }}`) attacks. Inputs such as `path` and `diff-base` explicitly reject leading dashes (`-*`) to prevent CLI option injection.
2. **Cryptographic Binary Pinning & Multi-OS Parity:**
   - Self-hosted air-gapped runners with `/usr/local/bin/ciphermap`, `/opt/homebrew/bin/ciphermap`, `~/.local/bin/ciphermap`, or `~/.cache/ciphermap/bin/ciphermap` matching `cli-version` (`v1.0.7`) pre-baked make **zero** outbound network requests (`egress-policy: block` compatible).
   - Ephemeral Linux, macOS, and Windows (`amd64` & `arm64`) runners using keyless GitHub Actions OIDC (`id-token: write`) or `CIPHERMAP_LICENSE` download the CLI over TLS 1.2+ from `https://www.ciphermap.io/api/dl/ci-cli` and verify the `64`-hex `X-CipherMap-SHA256` digest + exact `CipherMap Version v1.0.7` banner before execution.
   - All composite step dependencies (`github/codeql-action/upload-sarif@v4.39.6`, `actions/checkout@v7.0.1`) are pinned by immutable 40-character commit SHA on native Node 24 runtimes.
3. **Offline Scan Execution:** All scans, CBOM builds, compliance working papers, and wrapper generations execute locally inside your runner with `--offline --no-telemetry` — zero source code, keys, or findings leave your CI environment.
4. **Hardened Step Summaries, PR Annotations & PR Comments:**
   - All untrusted SARIF strings (paths, rule IDs, findings) are HTML/Markdown-escaped and size-capped (`60KB` summary / `64KB` comment) to prevent Markdown/HTML injection or GitHub size-limit failures.
   - Optional `annotate-pr` workflow commands strictly escape `%`, `\r`, `\n`, `:`, and `,` per GitHub Actions workflow-command security guidance.
   - Optional `post-pr-comment` strictly validates credential-free HTTPS GitHub/GHES API origins, disables HTTP redirects (`NoRedirectHandler`) to prevent token leakage, verifies comment authorship against the authenticated bot identity, and gracefully skips fork PRs with read-only tokens.

## Reporting a Vulnerability

Please report security issues privately to **security@ciphermap.io** (see `https://www.ciphermap.io/.well-known/security.txt`). Do not open public GitHub issues for undisclosed vulnerabilities. We acknowledge reports within 24 business hours.
