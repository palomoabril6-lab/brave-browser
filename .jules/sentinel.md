## 2025-05-15 - GitHub Actions Least Privilege Scoping
**Vulnerability:** Job-level environment variables (including secrets) were exposed to all steps in the job.
**Learning:** Scoping sensitive environment variables (like `GH_TOKEN`) at the job level increases the blast radius of a potential compromise in any step.
**Prevention:** Always define `env` blocks at the step level for tokens and sensitive data. In this repository, specifically ensure the `env:` block precedes the `run:` block for clarity and correct syntax.
