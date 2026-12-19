---
name: systematic-debugging
description: Deprecated compatibility shim redirecting to clavain:aleph-debug — investigate root cause before proposing fixes.
---

# Systematic Debugging (Compatibility Shim)

> **Deprecated:** `intertest:systematic-debugging` has been modernized and moved to **`clavain:aleph-debug`**. Load and follow `clavain:aleph-debug` instead. This shim emits a single non-blocking notice and stays in place until legacy callers migrate.

## Canonical Target

- **Primary skill:** `clavain:aleph-debug`
- **Pairs with:** `clavain:aleph-tdd`, `clavain:aleph-verify`

## Minimal Inline Fallback (Only If `clavain` Is Unavailable)

1. **Iron Law:** No fixes without root-cause investigation first (reproduce, inspect evidence, trace data flow).
2. **Track hypotheses:** For multi-round or stubborn failures, record falsified hypotheses and rate before/after in [investigation-notebook.md](investigation-notebook.md).
3. **Clean up:** Mark temporary instrumentation with `DEBUG-TEMP:` and remove only the diagnostic lines (retaining the underlying operation) before finishing.
4. **3-fix stop:** After 3 failed fix attempts, stop patching and question the architecture.
