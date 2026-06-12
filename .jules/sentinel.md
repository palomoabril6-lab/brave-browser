# Sentinel Security Journal

## 2026-06-12 - GitHub Actions Expression Injection and Least Privilege
**Vulnerability:** Potential command injection via `${{ github.event.issue.title }}` and excessive secret exposure due to job-level environment variables.
**Learning:** Untrusted input from GitHub events (like issue titles) can be manipulated to execute arbitrary commands if interpolated directly into `run` steps. Additionally, job-level `env` blocks expose secrets to all steps in the job, even those that don't need them.
**Prevention:** Always map untrusted data to step-level environment variables and reference them using shell syntax (e.g., `"$VAR"`) in `run` steps or `${{ env.VAR }}` in `with` blocks. Define secrets at the step level to follow the Principle of Least Privilege.
