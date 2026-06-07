# Sentinel's Journal - Critical Security Learnings Only

This journal contains critical security learnings discovered during the protection of the Brave Browser repository.

## 2025-05-15 - Hardening GitHub Actions Workflows
**Vulnerability:** GitHub Actions workflows with job-level secrets and direct interpolation of untrusted input in shell scripts.
**Learning:** Job-level environment variables (especially secrets) are exposed to all steps in the job, violating the principle of least privilege. Direct interpolation of untrusted inputs like issue titles in shell scripts or action inputs can lead to command injection or other unexpected behavior.
**Prevention:** Define environment variables at the step level where they are needed. Map untrusted GitHub context data to environment variables at the step level and reference them using shell environment variable syntax (e.g., "$VAR") or the action's environment variable mechanism.
