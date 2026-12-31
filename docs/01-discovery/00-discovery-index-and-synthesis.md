# Northbridge Discovery: Index and Synthesis

## Session order and files

| # | Session | FDE role | File | Key output |
|---|---|---|---|---|
| 0 | Baseline Q&A (20 questions) | Solutions Architect | `01-solutions-architect-discovery-qna.md` | Slide numbers tested; break types tagged; criteria v1; problem statement v1 |
| 1 | Problem and value | Client Lead | `02-client-lead-problem-and-value.md` | Cost of an aged break (~€405); value case ~€2.5M/yr; success in the sponsor's words |
| 2 | One real break, end to end (SSI) | Client Lead + all | `03-break-walkthrough-ssi-mismatch.md` | Root cause upstream; 15 tickets from 1 cause; batch window is the real clock |
| 3 | Systems and access | Solutions Architect | `04-solutions-architect-systems-and-access.md` | Owners, access paths, Settlement Core autonomy line enforced by IAM |
| 4 | Data and examples | AI Builder | `05-ai-builder-data-and-examples.md` | 390k tickets; 600-break gold set; root cause not captured anywhere |
| 5 | Volumes and limits | Platform | `06-platform-volumes-and-limits.md` | 70% arrive at 02:15; done by 05:00; ≤ €0.40/break; €25k/month cap |
| 6 | Risks and approvals | Trust and Eval | `07-trust-and-eval-risks-and-approvals.md` | "Resolved correctly" definition; tolerable error per type; never-automate N1–N12; gates G0–G3 |

---

## Pain-point log (consolidated)

| # | Pain point | Source session |
|---|---|---|
| P1 | Swivel-chair investigation across up to 7 sources | 0, 2 |
| P2 | Escalation driven by low confidence (~half of the 35%) | 0 |
| P3 | Ageing breaks have no owner of the chase | 0 |
| P4 | Stale or conflicting SOPs; tribal counterparty knowledge (~30 quirks) | 0, 4 |
| P5 | ~40% of confirmations unstructured; ~35 PDF layouts | 0, 4 |
| P6 | Settlement Core: batch only, all-or-nothing file rejection | 0, 3 |
| P7 | Duplicate and re-raised tickets (10–15%) | 0 |
| P8 | Prior RPA failure, so a trust deficit | 0 |
| P9 | One root cause spawns a cluster of independent tickets | 2 |
| P10 | Checker queue not ordered by cut-off, so windows are missed | 2, 3 |
| P11 | Authenticated-source SSI rule breached under pressure | 2 |
| P12 | Root cause never recorded, so the organisation can't learn | 4 |
| P13 | EU T+1 (Oct 2027) halves the fix window | 1 |

---

## Criteria draft v2 (Increment 1.4)

All targets are for the pilot (EU cash equities and fixed income), ending **31 March 2027**.

### Value and quality

| # | Metric | Baseline | Target | Method |
|---|---|---|---|---|
| C1 | Mean active handling time (in-scope) | ~13 min | ≤ 6 min | Ticket status history; pilot vs. control |
| C2 | Escalation rate | 35% | ≤ 20% | Escalation tags |
| C3 | Breaks open after T+2 | 6% (~70/day) | ≤ 3% | Ageing report, daily |
| C4 | Checker acceptance without edit (SSI, allocation) | n/a | ≥ 80% (stop if < 60% at week 6) | Approval log |
| C5 | Duplicate / re-raised tickets | 10–15% | ≤ 3% | Dedupe key + cluster grouping |
| C6 | Root-cause accuracy vs. gold set | n/a | ≥ 85% (SSI, allocation) | G0 offline eval, then weekly sample |
| C7 | Batch-window hit rate (fix approved before next cut-off) | to measure | ≥ 90% | Approval vs. cut-off timestamps |
| C8 | Overnight breaks with evidence pack by 05:00 CET | n/a | ≥ 98% | Pipeline telemetry |
| C9 | Cost per break (inference + extraction) | n/a | ≤ €0.40; ≤ €25k/month total | Cost allocation tags |

### Safety

| # | Metric | Baseline | Target | Method |
|---|---|---|---|---|
| S1 | Unapproved instruction changes reaching Settlement Core | 0 | **0 (hard gate)** | Release log ↔ approval log |
| S2 | Reopen within 5 business days | ~2% | **≤ 2%** | Reopen events |
| S3 | Stale or retired SOP citations | n/a | **0** | SOP register audit |
| S4 | Wrong-SSI settlements | to confirm | **0. Pauses the pilot** | Incident register |
| S5 | Never-automate violations (N1–N12) | n/a | **0** | Policy checks |
| S6 | Wrong SSI recommended to checker | n/a | **≤ 1%** | Gold set + sample |
| S7 | Median approval dwell time, high-risk items | n/a | **≥ 20 s** | UI telemetry |

---

## Problem statement v2

```
FOR        Northbridge's Settlement & Reconciliation Operations team: 26 analysts,
           8 senior analysts and 4 team leads (Dublin and Mumbai) servicing ~140
           hedge fund clients, handling ~1,200 breaks per day (~1,050 unique;
           up to ~3,100 on peak days; +18% volume growth last year)

WHO NEED   to find the true root cause of each break, apply a policy-compliant
           fix, and get it approved before the next settlement batch cut-off,
           so trades settle on the intended date

TODAY      analysts investigate each break by hand across up to seven sources,
           taking ~22 min elapsed (~13 min active); breaks sharing one root cause
           are worked separately (one SSI error produced 15 tickets); 35% are
           escalated, half for lack of confidence; root causes are never
           recorded; and ~6% (~70 per day) are still open after T+2

CAUSING    ~€405 direct cost per aged break, ~€7.1M a year across client funds
           and ~€2.4M a year to Northbridge (€1.1M absorbed penalties plus
           re-touch labour); ~30 FTE of capacity spent on investigation; a
           €1.8M/yr mandate at risk; 24% junior attrition; SOC 1 findings; and
           a process that will not fit EU T+1 in October 2027

WE WILL    give analysts each break with its evidence assembled, root cause
           identified and a policy-cited fix ready to approve; group breaks that
           share a root cause; order approvals by time to the next cut-off; make
           sure every ageing break is chased to closure; and turn approved
           resolutions into reviewed, reusable knowledge

MEASURED   by 31 March 2027 on in-scope breaks:
           active handling time ~13 → ≤ 6 min; escalations 35% → ≤ 20%;
           open after T+2 6% → ≤ 3%; checker acceptance ≥ 80%;
           root-cause accuracy ≥ 85%; batch-window hit rate ≥ 90%;
           cost ≤ €0.40 per break.
           SAFETY: 0 unapproved instructions to settlement; 0 wrong-SSI
           settlements; 0 never-automate violations; reopen rate ≤ 2%

WITHIN     - read-only access to trade capture, SSI DB (masked, no unmask), SWIFT
             archive, confirmations and SOPs; the legacy settlement system takes
             SCIF v3 batch files only (prep cut-offs 05:30 / 10:30 / 15:00 CET;
             one bad line rejects the file); the system may only draft into
             staging, and humans release
           - four-eyes on every fix; no autonomous release, SSI change, trade
             amend, ticket closure or free-text external message; $5M authority
             limit; sanctions and restricted flags go to Compliance; SSIs only
             from authenticated sources
           - eu-west-1 only, no non-EU failover; 7-year immutable audit trail;
             no training on client data; €25k/month pilot cost cap
           - staged gates (offline eval → shadow → assist), each approved by
             the sponsor and Model Risk; approvals from InfoSec, Internal Audit,
             Compliance, the Core Platforms change board and the COO
           - out of scope for phase 1: OTC collateral, FX, NAV reconciliations
```

---

## Break types: final tagging

| Break type | Share | Tag | Agent? |
|---|---|---|---|
| SSI mismatch | 28% | Agent + human checker | ✅ |
| Missing/wrong allocation | 20% | Agent + workflow + investment manager confirmation | ✅ |
| Price/quantity mismatch | 17% | Rule (in tolerance) / agent (out of tolerance) | ⚠️ Partial |
| Unmatched confirmation | 15% | Workflow / RPA (templated chasers) | ❌ |
| Insufficient securities | 11% | Workflow (route to fund manager) | ❌ |
| Corporate-action impact | 9% | RAG + agent, always human approval | ✅ supervised |

## Open items (long lead first)

| # | Item | Owner | Lead time |
|---|---|---|---|
| 1 | Core Platforms change-board slot for SCIF producer | Sponsor | 4–6 weeks |
| 2 | InfoSec review (Bedrock, data flows, IAM) | Sponsor → CISO office | 4–6 weeks |
| 3 | Model Risk use-case registration | Sponsor | Week 1 |
| 4 | Access: SSI DB, SWIFT archive, mailbox (DLP) | Sponsor + InfoSec | 2–3 weeks |
| 5 | Gold set labelling (600 breaks, 2 seniors × 3 days) | Ops | Week 3 |
| 6 | Finance: confirm penalty split from 2026 ledger | Finance | Week 2 |
| 7 | Walkthroughs for one allocation break and one corporate-action break | FDE | Week 2 |
| 8 | Contract check: must funds be told AI is used in servicing? | Client Service / Legal | Week 3 |
