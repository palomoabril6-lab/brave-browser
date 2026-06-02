## 2026-06-02 - [GitHub Workflow Token Hardening]
**Vulnerability:** Excessive token exposure and privilege in GitHub Actions workflows.
**Learning:** Defining tokens like `GH_TOKEN` at the job level makes them available to every step in the job, including third-party actions, increasing the attack surface. Furthermore, using a highly privileged token (like one with repo write access) for read-only operations (like `gh api`) violates the Principle of Least Privilege.
**Prevention:** Always define environment variables at the step level. Use `GITHUB_TOKEN` for read-only tasks and only use custom, privileged secrets for specific steps that strictly require them.
