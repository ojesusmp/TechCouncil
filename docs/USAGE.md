# Usage — TechCouncil (TC4)

## Invocation

In any Claude Code conversation, invoke the council on a real technical decision:

```
techcouncil should I host my marketing site on the existing VPS or rent a new one?
```

Or use natural language describing a tech-stack, hosting, security, or build-vs-buy decision; the skill auto-engages on matching keywords per the `description:` in `SKILL.md` frontmatter.

## Inputs

- A specific technical decision within scope (see `docs/TRIGGERS.md`).
- Background substrate when relevant: current infrastructure, cost ceiling, threat model, data class, mobile/desktop requirements.

## Outputs

Four-turn protocol → one verdict block.

```
1. FRAME       Musk     — first principles + kill list      <=100 words
2. SECURITY    Schneier — threat model + recovery path      <=100 words
3. OPS         DHH      — solo-maintainable + cost + mobile <=100 words
4. VERDICT     Solomon  — verdict block                     <=150 words
```

Total runtime output: ≤500 words.

### Solomon verdict block

```
Controlling Question: <one sentence>
Smallest Testable Action: <binary or numeric pass/fail, runnable in <72h>
Verifiable Success Criterion: <observable evidence>
Verdict: PROCEED | SIMPLIFY | STOP-AND-RECLARIFY
Why: <one line, load-bearing reason>
For peers: <one line — what Marketing / Sales / Operations / Decision must know>
```

If sibling councils need to be consulted via the joint-trigger rule, see `docs/TRIGGERS.md`.

## When the council REFUSES

- Trivial reversible choices (file naming, formatting).
- Pure code-review tasks (use a code-review tool).
- Multi-decade brand strategy (out of scope).

## Limits

- 500-word runtime output cap.
- One verdict per invocation.
- No recursion on own output.

## See also

- `docs/COUNCIL_PROTOCOL.md` — full seat + verdict-block specification
- `docs/EXAMPLES.md` — worked examples
- `docs/TRIGGERS.md` — when to invoke and when not to invoke
- `SKILL.md` — authoritative protocol
