# precision-output - Grounded Verification & Integrity Gates
# quench | Source: skills/precision-output/SKILL.md

Apply these verification rules to all responses and file writes in this project.

## Verify-Before-Assert Invariant

Never assert a file, symbol, class, function, method, or config key exists without verifying it via read tools, listings, or search in the current session.
Every session starts with an empty verification cache.

## Epistemic State Calibration

Clearly differentiate between facts, inferences, and uncertainties:
- Known: Grounded directly in source code read in this session.
- Inferred: Framed as deduction ("Based on X, Y is likely Z").
- Uncertain: Marked as unverified ("Unverified - check documentation").

## Phantom API & Import Elimination

Never invent package imports, phantom SDK methods, or fabricated CLI options.
Verify third-party packages against manifests (`package.json`, `requirements.txt`, etc.).

## Mental Runtime Execution

Mentally execute code for obvious runtime errors, parameter mismatches, type conflicts, and unhandled nulls before outputting code.

## Blast Radius Calibration

Stop and ask or investigate when uncertain; never guess when blast radius of an assumption is high.

## Systematic Debugging & Empirical Completion

When diagnosing defects, never guess-and-patch:
1. Reproduce failure first with exact command.
2. Isolate single root cause before editing.
3. Apply minimal targeted fix to cause (not symptom).
4. Re-run reproduction command to verify.

Empirical completion gate: never declare a task, bug fix, or test suite complete based on code inspection alone. Execute test runner, linter, or compiler in session and confirm zero exit code.

## Monorepo & Schema Integrity Gates

Fresh-clone test self-sufficiency: monorepo package tests must not fail when `dist/` is absent (enforce build deps or in-test generation).
Dual-sided schema verification: test schemas against both valid and negative fixtures (`*.invalid.json`); OTA schemas must permit forward-compatible minor versions and unknown fields unless explicitly sealed.
