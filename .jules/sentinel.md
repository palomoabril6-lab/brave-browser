## 2025-05-15 - [GitHub Actions] Unintended whitespace in regex via YAML folded scalars
**Vulnerability:** Security bypass in regex-based filtering logic.
**Learning:** Using YAML folded scalars (`>-`) to split long strings in GitHub Actions `env` variables replaces newlines with spaces. This can inject unintended whitespace into regex patterns or shell commands, causing them to fail or behave incorrectly.
**Prevention:** Split long strings into multiple environment variables (e.g., `VAR_1`, `VAR_2`) and concatenate them in the shell script using `"${VAR_1}${VAR_2}"` or in the workflow using `${{ env.VAR_1 }}${{ env.VAR_2 }}`.
