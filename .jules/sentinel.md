# Sentinel Security Journal

🛡️ This journal tracks critical security learnings from hardening this repository.

## 2025-05-14 - Initial Security Audit
**Vulnerability:** Weak security posture in GitHub Action workflows, including potential for command injection and excessive secret exposure.
**Learning:** GitHub Actions that use untrusted user input (like issue titles) in `run` steps or as action inputs without mapping to environment variables are vulnerable to injection attacks. Job-level environments can expose secrets to more steps than necessary.
**Prevention:** Always map untrusted data to environment variables. Use job-level `if` conditions to filter events early. Apply the Principle of Least Privilege for permissions and secrets. Set timeouts for all jobs.
