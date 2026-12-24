# SRINIOLO2 Reusable GitHub Workflows

Centralized, SHA-pinned reusable GitHub Actions workflows (`workflow_call`) for security scanning across repositories.

## Available Workflows

### 1. Gitleaks Secret Scan
```yaml
jobs:
  gitleaks:
    uses: SRINIOLO2/github/.github/workflows/reusable-gitleaks.yml@main
```

### 2. Trivy Config / Filesystem Scan
```yaml
jobs:
  trivy:
    uses: SRINIOLO2/github/.github/workflows/reusable-trivy-config.yml@main
    with:
      scan-type: "config"        # "config" or "fs"
      scan-ref: "."
      severity: "HIGH,CRITICAL"
      exit-code: "0"             # set to "1" to gate PRs
```

## Security Practices
- Every third-party Action is pinned to an immutable 40-character commit SHA with a trailing version comment for Dependabot updates.
- All workflows declare least-privilege `permissions: { contents: read }`.
- This repository intentionally contains no secrets, private infrastructure details, or environment-specific values.
