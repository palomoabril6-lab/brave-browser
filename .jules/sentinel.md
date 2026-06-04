## 2025-02-12 - Hardening GitHub Actions Workflows
**Vulnerability:** Excessive scope of privileged tokens in GitHub Actions workflows. Specifically, `AUDIT_CONFIG_TOKEN` was exposed as a job-level environment variable, making it available to all steps in the job, including those that only need to read public data.
**Learning:** Using the default `GITHUB_TOKEN` for read-only operations and reserving custom secrets for the specific steps that require them significantly reduces the risk of token leakage if a step is compromised or if there's an error in the script.
**Prevention:** Always define environment variables, especially sensitive secrets, at the step level rather than the job level. Move job-level `if` conditions to prevent unnecessary job execution and secret loading.
