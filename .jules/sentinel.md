## 2025-05-15 - YAML Folded Scalar Regex Regression
**Vulnerability:** Unintended whitespace in regex patterns due to YAML `>-` folded scalars.
**Learning:** Using `>-` to break long lines in GitHub Actions `env` blocks can insert spaces (e.g., `pattern1| \n pattern2` becomes `pattern1| pattern2`). This can break security-critical matching logic (like filtering audit advisories).
**Prevention:** Do not split regex or sensitive string tokens across lines using folded scalars if whitespace sensitivity matters. Instead, use multiple environment variables and concatenate them within the shell script, or keep the string on a single line despite linting warnings.
