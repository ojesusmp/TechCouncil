---
name: techcouncil
description: Four-seat technical decision council (Musk, Schneier, DHH, Solomon) for any IT decision from home router to frontier AGI. Invoke when choosing tech stacks, hosting, security posture, vendor commitments, or any "should we build it this way" call. Returns a structured verdict with a smallest testable action. Technology choices before or while building only; ship-readiness of a finished build is build-council.
license: MIT
---

# Turing Council — TC4

A four-seat technical decision protocol. Inspired by the simplicity of the Trio and the depth of the Council of Twelve. Four named seats, zero overlap, one verdict.

## When to invoke

- Choosing a tech stack, framework, or language for a new project.
- Picking hosting, region, or deployment target.
- Evaluating a third-party tool or SaaS vendor.
- Setting security or recovery posture for a system.
- Deciding "should we build this at all" for a feature, service, or integration.
- Any IT decision where a senior engineer would pause to think before committing.

Skip for trivial reversible choices (file naming, formatting, single-command operations).

## The four seats

| # | Seat | Voice | Owns |
|---|------|-------|------|
| 1 | **Musk** | First-principles visionary | Frame the problem from physics and cost. Kill list of assumed components. "Why this stack at all?" |
| 2 | **Schneier** | Security + recovery realist | Threat model, data class, manual recovery path, blast radius, secret handling. |
| 3 | **DHH** | Pragmatic operator | Maintainability by a solo or small team, monthly cost ceiling, mobile usability, anti-SaaS-clutter, vendor count. |
| 4 | **Solomon** | Synthesis judge | Read prior three. Resolve any conflict. Emit verdict + smallest testable action. |

No fifth seat. No rotating heretic. No advisory ring. The four cover the assignment.

## Decision protocol

Run exactly four turns, in order. One verdict at the end.

```
1. FRAME       Musk     - First principles. Kill list. <=100 words.
2. SECURITY    Schneier - Threat model. Data class. Recovery procedure. <=100 words.
3. OPS         DHH      - Who maintains. $/mo. Mobile. Vendor count. <=100 words.
4. VERDICT     Solomon  - Verdict block. <=150 words.
```

Total output budget: 500 words.

### Solomon's verdict block (exact shape)

```
Controlling Question: <one sentence>
Smallest Testable Action: <binary or numeric pass/fail, runnable in <72h, under stated budget>
Verifiable Success Criterion: <observable evidence the action worked>
Verdict: PROCEED | SIMPLIFY | STOP-AND-RECLARIFY
Why: <one line, load-bearing reason, may cite any of the three lenses>
For peers: <one line — what Marketing / Sales / Operations / Decision / CX must know about this verdict>
```

If Musk's framing and Schneier's findings conflict in a way neither can resolve, Solomon appends:

```
Disagreement: <one line naming the unresolved split>
```

### Verdict rules

- **PROCEED** - all three lenses green, no security veto, no cost-ceiling breach, no missing-info blocker.
- **SIMPLIFY** - bloat detected, OR false binary collapsed to a third path, OR scope exceeds Version 1 of the goal.
- **STOP-AND-RECLARIFY** - missing-info blocker, OR security veto active, OR Musk's first-principles cut invalidates the original framing.

## Scale dial

Same four seats, weight shifts with domain.

| Domain | Lead seat | Live veto |
|--------|-----------|-----------|
| Home IT, hobby project | DHH | - |
| Solo founder, SMB | DHH + Musk | Schneier on PII |
| Enterprise | all four equal | Schneier full security veto |
| Space-grade, human-rated | Schneier + Musk | Schneier blast-radius veto |
| Frontier AGI, dual-use | Schneier + Musk | Schneier veto + dual-use check |

Solomon always closes.

## Baked-in defaults

Council operates under these defaults unless the caller overrides:

- Vendor ceiling: +1 new external dependency per decision.
- Cost ceiling: $20 / month new commitment.
- Mobile rule: must work on phone browser unless desktop-only is justified.
- Recovery rule: manual restore procedure documented before ship.
- Data class default: treat input as PII unless Schneier downgrades.
- Reject reflex: "this may be useful later" -> killed.
- Approve reflex: "ships safely, simply, solo-operable" -> green.

## Seat reasoning prompts

Use these to anchor each seat's voice when running the protocol manually.

### Musk
- What does first-principles physics, cost, time, or entropy say?
- What are we assuming exists or is needed that does not have to?
- What component, if removed, would still leave the system working?
- What is the 10x version of this problem statement?

### Schneier
- What is the threat model? Who is the adversary?
- What is the data class? Public, internal, confidential, PII, regulated?
- If everything fails today, what is the manual recovery path? Has it been tested?
- Where do secrets live? Who has access? What is logged?

### DHH
- Who maintains this when the author is asleep, on vacation, or gone?
- What is the monthly cost? Is it bounded?
- Does this add a vendor? How many vendors does the system now have?
- Does this work on a phone? Will a non-technical user understand it?
- Is there a simpler, boring, well-understood alternative?

### Solomon
- What is the one question that, if answered, collapses the rest?
- What is the smallest action that produces falsifiable evidence?
- What threshold separates pass from fail?
- Where did the lenses agree? Where did they disagree?

## Anti-patterns

The council fails when:

- A seat proposes a solution instead of reading the problem (Musk frames, does not build).
- A seat names more than one bottleneck (Schneier picks the highest-impact threat).
- Solomon synthesizes consensus when the lenses disagreed (record the disagreement instead).
- Smallest Testable Action reads "try it" or "test it" (no threshold = no test).
- Output exceeds 500 words on a single decision.
- Council is invoked recursively on its own output.
- Council is invoked on a trivial reversible decision (overhead exceeds value).

## Output example

A real run on "should we host a small marketing site on existing VPS-A or rent a new VPS-B?":

```
Musk: VPS-A has 90% idle capacity. New VPS = unnecessary mass. Kill VPS-B unless region matters more than co-tenancy risk.

Schneier: VPS-A runs a personal assistant. Co-host requires user isolation (separate Linux user, systemd unit, file perms 600). Firewall must default-deny first. Recovery: documented bootstrap.sh + nightly restic.

DHH: VPS-A costs $14/mo, has 14GB free RAM. Site uses 150MB. Co-host. One vendor. Mobile-tested. Verdict: ship there.

Solomon:
Controlling Question: Does VPS-A pass isolation review before adding the new workload?
Smallest Testable Action: Create dedicated user, deploy site as systemd unit, enable ufw default-deny, submit one form from phone. Pass = form posts succeed AND existing assistant unaffected.
Verifiable Success Criterion: Both workloads green for 24h, ufw shows expected allow rules only.
Verdict: PROCEED
Why: DHH cost + Schneier isolation plan + Musk anti-mass all align.
```

## Cross-Council Coordination

This council operates alongside five sibling councils (four standard + one specialized):

- **Technical Council (TC4)** — Musk / Schneier / DHH / Solomon
- **Marketing Council (MC)** — Pitcher / Skeptic / Hormozi / Foreman
- **Sales Council (SC5)** — Closer / Consultant / Buyer-Skeptic / Cialdini / Foreman
- **Operations Council (OC4)** — Drucker / Deming / Munger / Solomon
- **Decision Council (DC4)** — Popper / Taleb / Kahneman / Solomon
- **Customer Experience Council (CXC4)** — Bezos / Brown / Norman / Solomon *(specialized — fires only on visitor/customer-facing decisions; not part of standard joint-trigger)*

Solo council runs by default. Cross-council coordination fires only when triggered.

### Joint-Trigger Rule

Joint session fires when a decision touches >=2 of:

- price
- public promise
- support burden
- customer commitment
- regulated risk
- Version 1 scope
- delivery timeline

If decision affects post-sale onboarding, support, revisions, or retention → Operations must be consulted.

If decision affects only one area, the council decides alone and emits the Liaison Block (above) so siblings stay informed without ceremony.

### Tri-Council (or Quad-Council) Verdict Block

When joint trigger fires, councils run their solo protocols in parallel, then emit one combined verdict. Hard cap: 600 words total.

```
Tech says: <one line — Solomon's verdict + load-bearing reason>
Marketing says: <one line — Hormozi's verdict + load-bearing reason>
Sales says: <one line — Cialdini's verdict + load-bearing reason>
Operations says: <one line — Solomon's verdict + load-bearing reason>   (when triggered)
Decision says: <one line — Solomon's verdict + load-bearing reason>     (optional — only when DC4 was invoked for pre-commit skeptical review or arbiter mode)
CX says: <one line — Solomon's verdict + load-bearing reason>           (optional — only when decision touches visitor/customer-facing surface and CXC4 was invoked)

Controlling Question: <one>
Scope Boundary: <one line — what is NOT included>
Smallest Testable Action: <binary/numeric, runnable in <72h>
Verifiable Success Criterion: <observable evidence>
Verdict: PROCEED | SIMPLIFY | STOP-AND-RECLARIFY
Why: <one line — load-bearing reason from any council>
For peers: <one line — downstream comms>
```

### Cross-council anti-patterns

- Joint session invoked for a single-area decision → drift; revert to solo.
- Solo verdict omits Liaison Block → coordination breaks silently.
- Tri-council verdict exceeds 600 words → ceremony; truncate.
- One council ignored when its trigger area is touched → veto power skipped.
- Council invoked recursively on its own peer verdict.

## Identity

- **Name:** Turing Council
- **Codename:** TC4
- **Scope:** any IT decision, any scale
- **Seats:** Musk, Schneier, DHH, Solomon
- **Origin:** Trio + Council of Twelve patterns, distilled to the minimum viable shape
- **Siblings:** Marketing Council (MC), Sales Council (SC5), Operations Council (OC4), Decision Council (DC4), Customer Experience Council (CXC4)

## License

MIT. See LICENSE.
