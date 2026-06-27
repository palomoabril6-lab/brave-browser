# Sentinel Security Journal - Brave Browser

## 2026-06-27 - Workflow Hardening
**Vulnerability:** Principle of Least Privilege violation and missing resource limits in GitHub Actions.
**Learning:** High-privilege tokens (like `AUDIT_CONFIG_TOKEN`) were defined at the job level, exposing them to all steps in the job, even those that don't need them. Lack of `timeout-minutes` can lead to resource exhaustion if a step hangs.
**Prevention:** Always scope secrets to the specific step that requires them. Explicitly define `timeout-minutes` for all jobs to ensure they fail fast and don't consume unnecessary resources.
