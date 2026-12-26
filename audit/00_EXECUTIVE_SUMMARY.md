# calculator-basic — Audit Executive Summary

**Audit date:** 26 December 2026 (Asia/Kolkata)
**Assessment status:** PARTIAL — portfolio triage, not a full repository audit.
**Portfolio score:** 26/100. See [portfolio ranking](https://github.com/PSP-YN/PSP-YN/blob/main/audit/PORTFOLIO_STARTUP_RANKING.md).

## Product thesis
OmniCalc scientific calculator across web/mobile with history, converters, programmer mode and demo AI/OCR features.

## Principal gaps and risks
README says currency uses demo rates and AI/OCR are demo mode; calculator category is crowded and correctness is the core requirement.

## Next verification work
Audit parser for arbitrary code execution, numeric edge cases and angle modes; add property-based math tests; remove demo claims from production; choose a specialist user group if productised.

## Evidence boundary
- This note reflects README and repository structure in the first-pass review; implementation claims not run remain UNVERIFIED.
- No automated tests were run. Local dirty state and local-only branches are not visible to GitHub API.
- No application code or production configuration was changed by this note.

## Audit completion verdict
**NOT COMPLETE.** Full file/module review, tests, dependency/licence analysis, security and privacy review, operational acceptance and the complete master-prompt documentation set remain outstanding.