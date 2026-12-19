---
name: verification-before-completion
description: Deprecated compatibility shim redirecting to clavain:aleph-verify — require fresh verification evidence before any completion claim.
---

# Verification Before Completion (Compatibility Shim)

> **Deprecated:** `intertest:verification-before-completion` has been modernized and moved to **`clavain:aleph-verify`**. Load and follow `clavain:aleph-verify` instead. This shim emits a single non-blocking notice and stays in place until legacy callers migrate.

## Canonical Target

- **Primary skill:** `clavain:aleph-verify`
- **Pairs with:** `clavain:aleph-tdd`, `clavain:aleph-debug`

## Minimal Inline Fallback (Only If `clavain` Is Unavailable)

1. **Iron Law:** No completion, pass, or fix claims without running fresh verification commands in this turn after your last edit and reading their full output.
2. **Gate:** Identify the proving command, run it fresh, read full output and exit code, verify it proves the claim, and report exact commands and counts.
3. **Never substitute** pre-edit runs, partial checks, or linter passes for the required test suite.
