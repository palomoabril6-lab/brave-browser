## 2025-05-14 - Hardening GitHub Action Workflows
**Vulnerability:** Overly permissive workflow permissions and insecure secret exposure.
**Learning:** GitHub Actions should use explicit minimal permissions and secrets should be scoped to the specific step requiring them. Additionally, `yamllint`'s 80-character limit can be tricky for long regex patterns; using folded scalars (`>-`) can introduce unintended whitespace, so splitting the pattern into multiple environment variables and concatenating them in the shell script is a safer way to maintain regex integrity while passing linting.
**Prevention:** Always define job-level `timeout-minutes`, explicit `permissions`, and step-level `env` for sensitive tokens.
