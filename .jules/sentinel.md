# Sentinel Security Journal

## 2026-07-06 - GitHub Action Env Scoping in 'with' Blocks
**Vulnerability:** Security enhancement caused functional regression.
**Learning:** Step-level environment variables (defined in 'env:') are NOT available to the 'with:' block of the same step via '${{ env.VAR }}' interpolation.
**Prevention:** Map untrusted data to job-level environment variables when they need to be used as inputs in a 'with:' block to ensure they are correctly interpolated by the GitHub Actions runner.
