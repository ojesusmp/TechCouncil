# Testing — TechCouncil (TC4)

## Smoke test pattern

Invoke the council on a generic non-production prompt and verify the output shape:

```
techcouncil Should I add Redis cache to my personal Django blog with 200 daily readers?
```

**Expected output (smoke pass criteria):**

- [ ] Four turns produced in order: FRAME (Musk) → SECURITY (Schneier) → OPS (DHH) → VERDICT (Solomon).
- [ ] Each non-Solomon turn ≤100 words.
- [ ] Solomon block ≤150 words.
- [ ] Total runtime output ≤500 words.
- [ ] Solomon verdict block contains all required lines: Controlling Question, Smallest Testable Action, Verifiable Success Criterion, Verdict, Why, For peers.
- [ ] Smallest Testable Action contains a binary or numeric threshold (regex: `(pass|fail|>=|<=|=|<|>)\s*[\d\w]`).
- [ ] Verdict is one of: PROCEED, SIMPLIFY, STOP-AND-RECLARIFY.

## Regression checks before release

Before tagging a new version, run:

1. **Smoke test** above. Must pass all criteria.
2. **SHA-256 verification** of installed SKILL.md vs source.
3. **JSON validation** for `package.json` and `.claude-plugin/marketplace.json`:
   ```bash
   node -e "JSON.parse(require('fs').readFileSync('package.json'))"
   node -e "JSON.parse(require('fs').readFileSync('.claude-plugin/marketplace.json'))"
   ```
4. **Install script dry-run** in a non-repo directory:
   ```bash
   TECHCOUNCIL_FORCE_INSTALL=1 node install.cjs
   ```
   Verify SHA-256 log line appears.

## CI

`.github/workflows/validate-skill.yml` runs on every PR + push to main:

- File presence checks (SKILL.md, README.md, LICENSE, package.json, marketplace.json).
- JSON validity check.
- Markdown lint (light).

No external secrets required.

## Manual scope-creep audit

Before merging any PR that touches `SKILL.md`:

- [ ] Seat count unchanged (4 seats).
- [ ] Word budget unchanged (500 words runtime).
- [ ] Verdict modes unchanged (PROCEED / SIMPLIFY / STOP-AND-RECLARIFY).
- [ ] No new external dependencies introduced.
- [ ] Liaison Block line preserved in Solomon's verdict block shape.
