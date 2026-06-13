## 2026-06-13 - GitHub Actions Workflow Hardening
**Vulnerability:** Potential for secret exposure and injection risks in CI/CD workflows.
**Learning:** Job-level environment variables (like GH_TOKEN) are exposed to all steps in a job. Untrusted data from GitHub events should be mapped to environment variables before use in steps to prevent injection risks.
**Prevention:**
- Use step-level `env` blocks for sensitive tokens (Principle of Least Privilege).
- Map untrusted `github.event` data to environment variables.
- Use job-level `if` conditions to prevent runner provisioning for unauthorized events.
