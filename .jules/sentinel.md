## 2025-06-14 - GitHub Actions Hardening
**Vulnerability:** Potential for command injection through untrusted GitHub context variables and excessive secret exposure via job-level environment variables.
**Learning:** GitHub Action `run` steps and `with` inputs are vulnerable to injection if they directly interpolate untrusted data like issue titles. Job-level `env` variables expose secrets to all steps in a job, increasing the blast radius of a compromised action.
**Prevention:**
- Map all untrusted data from the GitHub context to step-level environment variables and reference them using shell syntax (e.g., `"$VAR"`) or `${{ env.VAR }}` for action inputs.
- Define environment variables, especially those containing secrets, at the most granular level possible (step-level) following the principle of least privilege.
- Explicitly set `permissions` at the workflow or job level to minimize the default `GITHUB_TOKEN` scope.
- Use `timeout-minutes` to prevent hung jobs from consuming excessive resources.
