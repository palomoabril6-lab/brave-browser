# Sentinel Security Journal

## 2025-05-15 - GitHub Action Workflow Hardening
**Vulnerability:** Untrusted data from GitHub events (like issue titles) can lead to command injection if used directly in `run` steps. While `with` inputs are generally safer, mapping them to environment variables is a best practice to prevent accidental injection if the workflow is expanded.
**Learning:** Standard hardening for GHA includes: 1. `timeout-minutes` to prevent resource exhaustion. 2. Job-level `permissions` for Principle of Least Privilege. 3. Mapping untrusted event data to environment variables at the job or step level.
**Prevention:** Apply these three hardening steps to all new or modified GitHub Action workflows.
