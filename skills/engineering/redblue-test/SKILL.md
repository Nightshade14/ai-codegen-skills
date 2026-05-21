---
name: redblue-test
description: 'Adversarial unit-test writing loop using a Red Team (bug hunter) and Blue Team (test writer). Red Team attacks the code based on its *intent* — not its implementation — to surface bugs, edge cases, and exploits. Blue Team converts each finding into a failing test that confirms the bug. A failing test is the goal: it proves the bug exists. Use when user wants thorough unit tests, wants to find bugs via testing, mentions "red team", "blue team", "adversarial testing", "intent-based tests", or wants tests that catch real bugs.'
---

# Red/Blue Test

Adversarial test loop: **Red Team** hunts bugs from code *intent*, **Blue Team** turns every finding into a failing test.

Tests are written against what the code *should* do — never what it *does*. A **failing test is a success**: it proves a real bug.

---

## Entry point

Ask the user:

> "Do you want to **scan** for coverage gaps first, or **attack** a target file/module directly?"

---

## Mode A — Scan → Attack

**Step 1: Scan**

Walk all functions/classes in scope. Flag:

- No tests at all
- Tests that only cover happy paths
- Complex branching logic, error paths, or stateful code with no edge-case coverage
- Public interfaces where callers make assumptions the code may violate

Output a prioritised target list:

```
| # | Target          | Risk summary                         |
|---|-----------------|--------------------------------------|
| 1 | parse_date()    | no handling for empty string or TZ   |
| 2 | CartService.add | no guard on negative quantity         |
```

**Step 2: Confirm targets**

Present the list. Let the user add, remove, or reorder. Then run the Attack loop for each target.

---

## Mode B — Attack loop

Run the full red/blue cycle for each target.

### Red Team — Bug Hunt

*Persona: adversarial researcher who reads intent, never implementation.*

1. Read the function signature, docstring, type hints, surrounding comments, README, and any specs.
2. State the **intent** in one sentence: *"This function should…"*
3. Attack along these vectors:
   - **Boundaries**: off-by-one, empty, zero, max, negative
   - **Null/None/undefined**: missing keys, uninitialised state, empty collections
   - **Types**: coercions, unexpected subtypes, mixed types in collections
   - **Ordering**: does the caller have to call A before B? What if they don't?
   - **Idempotency**: what happens when the same call is made twice? Is the result identical? Are side effects doubled?
   - **Side effects**: mutation of inputs, shared mutable state, unintended persistence
   - **Error paths**: exceptions silently swallowed, wrong error type raised, partial state left behind
   - **Contract violations**: invariants the caller assumes (e.g. "returns sorted list", "never returns None")
   - **Concurrency**: race conditions, double-processing, non-atomic read-modify-write
4. **Timebox:** generate 5–8 hypotheses per target, then stop. Prioritise by blast radius — bugs in widely-called code over leaf functions. Move on; re-attack later if needed.
5. For each vector, write a numbered hypothesis:

   > *"If input is X, the function should return Y, but I suspect it returns Z because [reason from the intent/signature]."*

6. Hand the numbered list to Blue Team.

---

### Blue Team — Test Writing

*Persona: test engineer who writes against the spec, never the implementation.*

For each Red Team hypothesis:

1. **Name the test after the expected behaviour**, not the bug:
   - `test_empty_string_raises_value_error` ✓
   - `test_bug_42` ✗
2. Assert the *intended* output as stated in the hypothesis.
3. **Do not read the implementation** to help the test pass — write from the spec only.
4. Run the test. A **red bar confirms the bug**. A green bar means the hypothesis was wrong — note it and move on.
5. Add a one-line comment above the test:
   ```python
   # RED TEAM: <hypothesis text>
   ```
6. Do **not** fix the bug. The test is the deliverable.

---

## Loop control

After each cycle:

- Update the tracking table:

  ```
  | Target       | Hypothesis                        | Test name                        | Result        |
  |--------------|-----------------------------------|----------------------------------|---------------|
  | parse_date() | empty string should raise ValueError | test_empty_string_raises_value_error | FAIL ✓ (bug confirmed) |
  ```

- Ask: "Continue to next target, or re-attack this one with fresh vectors?"
- **Re-attack fixed targets.** When bugs from a prior cycle are fixed, re-run Red Team on those same targets before closing. Fixes shift the contract and commonly introduce new edge cases.

---

## Rules

| Rule | Detail |
|------|--------|
| Red Team reads intent only | Docs, names, types, specs — never implementation lines |
| Blue Team writes from spec only | Never peek at the impl to help a test pass |
| Failing test = success | A passing test after a Red Team hypothesis means the hypothesis was wrong |
| No fixes | Expose bugs, don't resolve them — that's a separate task |
| Name tests for behaviour | Test names describe intended behaviour, not bug IDs |
