---
name: test-driven-development
description: Deprecated compatibility shim redirecting to clavain:aleph-tdd — write a failing regression test first, plant a bug to verify the test fails, then implement the minimal fix.
---

# Test-Driven Development (Compatibility Shim)

> **Deprecated:** `intertest:test-driven-development` has been modernized and moved to **`clavain:aleph-tdd`**. Load and follow `clavain:aleph-tdd` instead. This shim emits a single non-blocking notice and stays in place until legacy callers migrate.

## Canonical Target

- **Primary skill:** `clavain:aleph-tdd`
- **Pairs with:** `clavain:aleph-verify`, `clavain:aleph-debug`

## Minimal Inline Fallback (Only If `clavain` Is Unavailable)

1. **Red:** Write one focused failing test demonstrating the required behavior and watch it fail for the expected reason.
2. **Green:** Write the minimal production change to make it pass.
3. **Plant a Bug:** If a test passed immediately or was written after the code, plant a bug in the production code, watch the test fail, then undo the planted bug and re-verify.
4. **Refactor & Verify:** Clean up duplication and run the full documented suite (`clavain:aleph-verify`). Local fallback references: [writing-good-tests.md](writing-good-tests.md) and [references/examples-and-troubleshooting.md](references/examples-and-troubleshooting.md).
