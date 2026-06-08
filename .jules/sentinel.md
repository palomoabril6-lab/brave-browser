# Sentinel Security Journal

## 2025-01-24 - GitHub Actions Hardening: Least Privilege and Input Handling
**Vulnerability:** Over-privileged secrets (job-level GH_TOKEN) and direct interpolation of untrusted issue data in GitHub Action workflows.
**Learning:** Workflows often default to job-level environment variables for convenience, which exposes sensitive tokens to all steps in the job. Additionally, direct interpolation of `${{ github.event.issue.title }}` in `run` or `with` blocks can lead to injection risks if not properly handled.
**Prevention:** Always define sensitive environment variables at the step level. Map untrusted input to environment variables and reference them via shell syntax (`$VAR`) in `run` steps or `${{ env.VAR }}` in `with` blocks. Move initial filtering `if` conditions to the job level to prevent unnecessary execution and secret exposure.
