# Sentinel Security Journal

## 2025-05-15 - Hardening GitHub Action inputs via environment variables
**Vulnerability:** Potential command injection or insecure data handling in GitHub Action workflows when untrusted event data (like issue titles or user logins) is directly interpolated into step inputs or shell commands.
**Learning:** Even if an action is a JavaScript action, directly interpolating `${{ github.event.issue.title }}` into the `with` block can be problematic if the action's implementation or future iterations of the workflow handle that input unsafely (e.g., passing it to a shell).
**Prevention:** Always map untrusted data from the GitHub event context to step-level environment variables first, then reference those environment variables within the step. This provides a layer of sanitization and is a recommended defensive programming pattern for GitHub Actions.
