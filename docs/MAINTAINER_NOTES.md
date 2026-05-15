# Maintainer Notes — TechCouncil

## Design constraints (locked)

These constraints exist for a reason. Changing them requires a full quad-council review.

- **4 seats only.** Adding a 5th seat creates diffuse responsibility (Marketing Council failure mode that produced 12-seat sprawl).
- **500-word runtime output cap.** Exceeded budget = ceremony, not signal.
- **Scale-agnostic.** Same protocol from home router to frontier AGI. Don't fork by scale.
- **Single SKILL.md file.** No submodule split, no phase files, no templates directory.
- **Solomon is the only judge.** No co-judges. No advisory ring.

## Common contributor mistakes

- Adding a "regulated industry" seat. Schneier already owns regulated-industry veto via the scale-dial.
- Increasing word budget "for completeness." Completeness is not the goal; falsifiable signal is.
- Adding rotating wildcard seats. Rejected per design.
- Adding multi-stage protocols. Four turns is the protocol. No pre-rounds, no follow-up rounds.

## When to update sibling councils

If you change any of these in TC4 SKILL.md, you MUST mirror the change in the cross-council coordination section of every sibling SKILL.md:

- Seat list or codename
- Joint-Trigger Rule items
- Tri-Council Verdict Block format
- Liaison Block line spec

Sibling councils currently:
- Marketing_Council/SKILL.md
- Sales_Council/SKILL.md
- Operations_Council/SKILL.md
- DecisionCouncil/SKILL.md
- Customer_Experience_Council/SKILL.md (specialized — see its own cross-council section)

## Issue triage

- **`bug`** — protocol output deviates from spec; reproducible.
- **`feature`** — new use case; goes through quad-council review.
- **`documentation`** — README/docs/EXAMPLES updates; lowest friction.
- **`question`** — usage help; close after answer.
- **`scope-creep`** — proposes adding a 5th seat or new verdict mode; close politely with CONTRIBUTING.md reference.

## Release cadence

No fixed cadence. Release when:

- A documentation correction lands.
- A cross-council coordination change is needed.
- A confirmed protocol bug is fixed (rare).

Avoid releasing for:

- Cosmetic file edits.
- Speculative additions ("might be useful").

## Origin

TC4 was distilled from the Trio + Council of Twelve patterns. The 4-seat shape is the minimum viable. Anything smaller (3 seats) lost the security lens. Anything larger (5+) produced filler.
