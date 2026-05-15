# Triggers — TechCouncil (TC4)

## When to invoke TC4

- Choosing a tech stack, framework, or language for a new project.
- Picking hosting, region, or deployment target.
- Evaluating a third-party tool or SaaS vendor.
- Setting security or recovery posture for a system.
- Deciding "should we build this at all" for a feature, service, or integration.
- Any IT decision where a senior engineer would pause to think before committing.

## When NOT to invoke TC4

- Trivial reversible choices (file naming, code formatting, single-command operations).
- Pure code review (use a code-review tool).
- UI/UX critique (use CXC4 instead for visitor-experience concerns).
- Pricing model selection (SC5 + DC4 own).
- Pure marketing-asset critique (MC owns).

## Joint-Trigger Rule (standard sibling councils)

Joint session fires when a decision touches **≥2 of**:

- price
- public promise
- support burden
- customer commitment
- regulated risk
- Version 1 scope
- delivery timeline

If decision affects post-sale onboarding, support, revisions, or retention → Operations Council (OC4) must be consulted.

If the decision affects only one area, TC4 decides alone and emits a Liaison Block (`For peers:` line in Solomon's verdict) so siblings stay informed without ceremony.

## Specialized trigger (CXC4 — visitor-facing only)

Customer Experience Council fires independently of the standard joint-trigger when the decision affects:
- Visitor first impression
- Visitor expectation-setting language
- Refusal/escalation moment design
- Onboarding affordance
- Post-launch friction review

CXC4 does NOT join standard quad-council sessions. It runs in parallel and emits its own Liaison Block.

## Cross-cutting skeptic (DC4)

Decision Council fires when:
- Sibling councils produce conflicting verdicts (arbiter mode)
- Decision is a one-way door (irreversible commitment)
- Stakeholder feels uncertain and cannot name why

## Tri-Council (Quad-Council) Verdict Block

When joint trigger fires, councils run solo protocols in parallel, then emit one combined verdict. Hard cap: 600 words total.

```
Tech says:        <one line — Solomon's verdict + reason>
Marketing says:   <one line — Hormozi's verdict + reason>
Sales says:       <one line — Cialdini's verdict + reason>
Operations says:  <one line — Solomon's verdict + reason>   (when triggered)

Controlling Question: <one>
Scope Boundary: <one line — what is NOT included>
Smallest Testable Action: <binary/numeric, <72h>
Verifiable Success Criterion: <observable evidence>
Verdict: PROCEED | SIMPLIFY | STOP-AND-RECLARIFY
Why: <one line — load-bearing reason from any council>
For peers: <one line — downstream comms>
```

## Anti-patterns

- Joint session invoked for a single-area decision → drift; revert to solo.
- Solo verdict omits Liaison Block → coordination breaks silently.
- Tri-council verdict exceeds 600 words → ceremony; truncate.
- One council ignored when its trigger area is touched → veto power skipped.
