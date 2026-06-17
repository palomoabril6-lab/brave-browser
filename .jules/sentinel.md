## 2025-05-15 - GitHub Workflow Security Hardening
**Vulnerability:** Potential for command injection, unauthorized secret exposure, and job hangs in GitHub Actions.
**Learning:** Workflows in this meta-repo often use untrusted issue data and broad token permissions, creating risks if an attacker can manipulate issue titles or if secrets are exposed to untrusted steps.
**Prevention:** Always map untrusted data to step-level environment variables, restrict secrets (e.g., GITHUB_TOKEN) to the specific steps that need them, and add mandatory 'timeout-minutes' to all jobs to prevent resource exhaustion.
