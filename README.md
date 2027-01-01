# Verity MCP Security Scan Action

[![Test Verity Action](https://github.com/JMartynov/verity-scan-action/actions/workflows/test_action.yml/badge.svg)](https://github.com/JMartynov/verity-scan-action/actions/workflows/test_action.yml)
[![PyPI - verity-redteam-core](https://img.shields.io/pypi/v/verity-redteam-core)](https://pypi.org/project/verity-redteam-core/)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Official GitHub Action for **[Verity MCP Security Scanner](https://github.com/JMartynov/verityredteam-free)** (`verity-redteam-core`). Deterministically audit Python ASTs, IDE/workspace MCP client configurations, MCP tool schemas, and OSV v1.6.0 CVEs directly in CI/CD.

---

## Quickstart

Add Verity to any workflow in 6 lines:

```yaml
steps:
  - uses: actions/checkout@v5
  - uses: JMartynov/verity-scan-action@v1
    with:
      path: '.'
      fail-on-severity: HIGH
```

Out of the box (Open-Core Apache-2.0), the action writes a raw JSON report (`outputs.json-file`), renders a Markdown summary to `$GITHUB_STEP_SUMMARY`, and enforces deterministic exit-code gating based on `fail-on-severity`.

---

## Common Workflows

### Brownfield PR Diff Mode

Report and gate **only findings newly introduced by the pull request** against the PR base commit. Requires `fetch-depth: 0` so the action can inspect `github.event.pull_request.base.sha` via an isolated git worktree:

```yaml
on:
  pull_request:
    branches: [main]

jobs:
  verity-pr-diff:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0
      - uses: JMartynov/verity-scan-action@v1
        with:
          diff-pr: "true"
          fail-on-severity: HIGH
```

### Air-Gapped / Offline Mode

Run purely offline against cached fingerprint and OSV vulnerability snapshots without making outbound network requests during the scan:

```yaml
steps:
  - uses: actions/checkout@v5
  - uses: JMartynov/verity-scan-action@v1
    with:
      offline: "true"
      fail-on-severity: HIGH
```

### OASIS SARIF v2.1.0 Upload

Open-Core Free (`verity-redteam-core`) generates single-repo OASIS SARIF v2.1.0 reports (`verity-results.sarif`, `sarif-generated: "true"`), JSON reports, `$GITHUB_STEP_SUMMARY` Markdown tables, and deterministic exit-code gating out of the box (no `verity-pro` required). Enterprise, fleet-wide, and AIVSS exports remain Pro features.

When `upload-sarif: "true"` and `security-events: write` permission is granted, the action uploads `verity-results.sarif` to **GitHub Code Scanning** using `github/codeql-action/upload-sarif@v4`:

```yaml
permissions:
  contents: read
  security-events: write

jobs:
  verity-sarif:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: JMartynov/verity-scan-action@v1
        with:
          upload-sarif: "true"
          sarif-category: "verity-mcp-scan"
```

---

## Inputs

| Input | Description | Required | Default |
| :--- | :--- | :--- | :--- |
| `path` | Path(s) to scan (space-separated for multiple). | `false` | `'.'` |
| `config-file` | MCP config file(s) to scan (space-separated for multiple). | `false` | `''` |
| `schema-file` | JSON file containing MCP tool definitions. | `false` | `''` |
| `fail-on-severity` | Return non-zero when a finding meets or exceeds this severity (`CRITICAL`, `HIGH`, `MEDIUM`, `LOW`, `INFO`, or `NONE`). | `false` | `'HIGH'` |
| `offline` | Run in offline mode (use cached snapshots only). | `false` | `'false'` |
| `live-probe` | Actively probe configured MCP servers (opt-in). | `false` | `'false'` |
| `explain` | Opt-in plain-English finding triage rationale via `verity scan --explain` (requires `verity-pro` in `extra-packages`). | `false` | `'false'` |
| `upload-sarif` | Upload OASIS SARIF v2.1.0 to GitHub Code Scanning (single-repo export runs in Free; no `verity-pro` required). | `false` | `'true'` |
| `sarif-category` | SARIF category label. | `false` | `'verity-mcp-scan'` |
| `diff-pr` | Only report findings introduced by this PR. | `false` | `'false'` |
| `version` | Verity version to install (`'latest'`, `'local'`, or explicit version). | `false` | `'latest'` |
| `python-version` | Python version for the Verity virtualenv. | `false` | `'3.12'` |
| `cache` | Whether to cache the Verity virtualenv. | `false` | `'true'` |
| `extra-packages` | Extra packages to install in the virtualenv (space-separated). | `false` | `''` |

---

## Outputs

| Output | Description |
| :--- | :--- |
| `findings-count` | Number of findings in the scan report. |
| `critical-count` | Number of `CRITICAL` findings. |
| `high-count` | Number of `HIGH` findings. |
| `has-critical-or-high` | Whether any `CRITICAL` or `HIGH` finding exists (`'true'` / `'false'`). |
| `sarif-file` | Path to the generated OASIS SARIF v2.1.0 file. |
| `json-file` | Path to the raw JSON scan report. |
| `sarif-generated` | Whether SARIF was actually emitted (`'true'` / `'false'`). |
| `exit-code` | Computed exit code for the run (`0` or `1`). |

---

## Companion Pre-Commit Hooks

Shift left by running the same deterministic checks locally before committing via [pre-commit](https://pre-commit.com/):

```yaml
repos:
  - repo: https://github.com/JMartynov/verityredteam-free
    rev: v0.8.17
    hooks:
      # Scan staged Python, JSON, and YAML files offline
      - id: verity-scan
      # Audit staged IDE/workspace MCP configs (.cursor/mcp.json, claude.json, etc.)
      # - id: verity-scan-configs
      # Zero-venv execution via ephemeral uvx
      # - id: verity-scan-uvx
```

---

## Links

- **Open-Core Repository**: https://github.com/JMartynov/verityredteam-free
- **Documentation**: https://jmartynov.github.io/verityredteam-free/
- **PyPI Package**: https://pypi.org/project/verity-redteam-core/
