# Sentinel Security Journal - Critical Learnings

## 2025-05-14 - GitHub Actions Hardening Patterns
**Vulnerability:** Overly permissive secret exposure and unnecessary runner provisioning.
**Learning:** Jobs that trigger on `issues` or `pull_request` often contain logic to filter for specific actors or labels. Moving these checks to the job-level `if` prevents unauthorized actors from triggering runner allocation. Additionally, defining secrets (like `GH_TOKEN`) at the step level instead of the job level follows the Principle of Least Privilege.
**Prevention:** Always use job-level `if` for initial filtering and step-level `env` for secrets.

## 2025-05-14 - Untrusted Input Mapping in Actions
**Vulnerability:** Potential command injection or unexpected behavior from untrusted user input (e.g., issue titles).
**Learning:** Even when using `with` blocks in GitHub Actions, mapping untrusted data from the `github.event` context to environment variables first provides a layer of defense in depth and centralizes input handling.
**Prevention:** Map untrusted context values to environment variables before using them in `run` or `with` blocks.
