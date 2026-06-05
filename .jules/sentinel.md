## 2026-06-05 - GitHub Workflow Hardening
**Vulnerability:** Job-level vs. Step-level conditions and secret exposure.
**Learning:** In `ignore-some-audit-findings.yml`, the `if` condition was placed at the step level while sensitive secrets were defined in the job-level `env`. This means the runner is always provisioned and secrets are loaded into the environment even if the condition is not met, increasing the attack surface.
**Prevention:** Always use job-level `if` conditions for initial filtering to prevent unnecessary runner provisioning and unauthorized secret loading. Prefer step-level `env` blocks for secrets to minimize their exposure duration and scope within the workflow.
