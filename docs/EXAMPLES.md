# Examples — TechCouncil (TC4)

Five worked examples covering common invocation patterns.

## Example 1: Tech-stack pick for a new project

**Prompt:** "Should I build a personal blog with Next.js + Vercel or static HTML + my existing VPS?"

```
Musk: Mass test — blog has 0 readers today. Next.js + Vercel = unnecessary framework + new vendor. Kill list: SSR, build pipeline, separate hosting account. Static HTML on existing VPS = lowest mass.

Schneier: Threat model: public-write blog admin = XSS / auth surface. Static HTML = no admin surface; rebuild from git. Recovery: git pull + rsync. Data class: public. No PII.

DHH: Solo maintainer. Vercel = +1 vendor, $0 free tier but lock-in. VPS already paid. Mobile: trivial. Vendor count goes from N to N+1 for zero user benefit at 0 readers.

Solomon:
Controlling Question: Does the blog get >100 readers/month in the next 90 days?
Smallest Testable Action: Ship static HTML on existing VPS today. Measure 90-day p50 reader count. Pass = >=100/mo; fail = <100/mo.
Verifiable Success Criterion: 90-day analytics show p50 reader >=100.
Verdict: SIMPLIFY
Why: Musk anti-mass + DHH vendor-count + Schneier reduced surface all align.
For peers: n/a — single-area decision.
```

## Example 2: Hosting decision (co-tenancy vs new VPS)

**Prompt:** "Should I host a marketing site on existing VPS-A or rent new VPS-B?"

```
Musk: VPS-A has 90% idle capacity. New VPS = unnecessary mass. Kill VPS-B unless region matters more than co-tenancy risk.
Schneier: VPS-A runs a personal assistant. Co-host requires user isolation (separate Linux user, systemd unit, file perms 600). Firewall default-deny first. Recovery: documented bootstrap.sh + nightly restic.
DHH: VPS-A costs $14/mo, has 14GB free RAM. Site uses 150MB. Co-host. One vendor. Mobile-tested.
Solomon:
Controlling Question: Does VPS-A pass isolation review before adding the new workload?
Smallest Testable Action: Create dedicated user, deploy site as systemd unit, enable ufw default-deny, submit one form from phone. Pass = form posts succeed AND existing assistant unaffected.
Verifiable Success Criterion: Both workloads green for 24h, ufw shows expected allow rules only.
Verdict: PROCEED
Why: DHH cost + Schneier isolation + Musk anti-mass align.
For peers: n/a.
```

## Example 3: Build vs buy

**Prompt:** "Should I write my own analytics script or use Plausible?"

```
Musk: First principles — analytics is solved. Custom script = unnecessary mass. Kill list: cookie banner, GDPR consent flow, retention math.
Schneier: Self-hosted Plausible vs SaaS Plausible — self-hosted keeps data local; SaaS sends to plausible.io. Public-page analytics is low-risk data class.
DHH: SaaS Plausible $9/mo; self-hosted = +1 maintenance burden + +1 service. Solo operator picks SaaS unless privacy override.
Solomon:
Controlling Question: Does privacy requirement override $9/mo SaaS convenience?
Smallest Testable Action: Add Plausible SaaS to 1 page. Measure load impact (<50ms p95) and verify no PII leaves. Pass = both true.
Verifiable Success Criterion: Network tab shows plausible.io call <50ms, payload contains no PII fields.
Verdict: PROCEED
Why: Solved problem; SaaS bounded cost; data class permits.
For peers: n/a.
```

## Example 4: Joint-trigger scenario (≥2 areas)

**Prompt:** "Should we add live calendar booking to V1 product?" (touches Version 1 scope + public promise + support burden = 3 trigger items)

→ Quad-council fires. TC4 emits its verdict line as input to the combined block. See `docs/TRIGGERS.md` for the tri-council block format.

## Example 5: When TC4 refuses

**Prompt:** "Should I name the variable `userCount` or `user_count`?"

```
TC4 refuses — trivial reversible code-formatting choice. Overhead exceeds value. Use the file's existing naming convention.
```

```
Prompt: "Write me a function to parse JSON."

TC4 refuses — pure code-implementation task. Use an executor agent. TC4 evaluates decisions, not single function implementations.
```
