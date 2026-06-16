## 2025-05-22 - GitHub Workflow Hardening
**Vulnerability:** Job-level secret exposure and lack of timeouts in CI/CD workflows.
**Learning:** Jobs without timeouts can hang indefinitely, potentially consuming all runner minutes. Job-level environment variables expose secrets to every step in the job, violating the Principle of Least Privilege.
**Prevention:** Always set `timeout-minutes` at the job level. Use step-level `env` blocks to scope secrets and untrusted input only to the steps that require them.
