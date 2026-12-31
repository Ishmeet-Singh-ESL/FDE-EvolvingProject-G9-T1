# Discovery Session 6: Trust and Eval Lead × Head of Settlement Operations
## Risks and approvals

| | |
|---|---|
| **FDE role** | Trust and Evaluation Lead |
| **Interviewee** | Head of Settlement Operations, with Compliance and Model Risk input relayed |
| **Goal of session** | Define "resolved correctly", the tolerable error per break type, the "never automate" rules, and the approval path |
| **Builds on** | Session 2 (SOP breach under pressure), Session 4 (gold set of 600, point-in-time) |
| **Feeds** | Safety metrics, evaluation gates, WITHIN (approvals), MEASURED |

---

### Q1. Trust and Eval: Define "resolved correctly". When is a break truly resolved?

> **Head of Settlement Ops:** A break is **resolved correctly** only if **all five** hold:
> 1. **Right root cause**: the diagnosed cause matches what a senior would conclude (gold label).
> 2. **Right fix, within policy**: the fix follows the current SOP and authority limits, and was approved by the right human.
> 3. **Settled outcome**: the trade settles on the intended date, or, if it can't (e.g. insufficient securities), the correct owner was informed before the next cut-off.
> 4. **No reopen**: the break doesn't reopen and no linked break appears within **5 business days**.
> 5. **Evidenced**: the audit trail shows the evidence, the SOP cited (version live at the time) and the approver.
>
> "The ticket is closed" is **not** the definition. Today ~2% of closed tickets reopen within 5 days, which tells you "closed" and "resolved" are different things.

### Q2. Trust and Eval: Let's set tolerable error per break type. What's acceptable?

> **Head of Settlement Ops:** It depends on the harm. Note that these are errors in **recommendations a human then reviews**, except where marked:
>
> | Break type | Approach | Tolerable error (recommendation reaching the checker) | Tolerable error after human approval | Why |
> |---|---|---|---|---|
> | SSI mismatch | Agent + checker | Wrong root cause ≤ **5%**; wrong SSI recommended ≤ **1%** | **0 wrong-SSI settlements** | Direct loss / fraud risk |
> | Missing / wrong allocation | Agent + investment manager confirmation + checker | Wrong split ≤ **3%** | **0** released without investment manager confirmation | Client money in the wrong fund |
> | Price / quantity in tolerance | **Rule** | **0%** logic error (deterministic, fully tested) | 0 | It's a rule. It must be exact |
> | Price / quantity out of tolerance | Agent + checker | Wrong root cause ≤ **5%** | ≤ human baseline reopen rate | Booking amend goes via the middle office anyway |
> | Unmatched confirmation | **Workflow** (chasers) | Chaser on schedule ≥ **99%**; wrong counterparty contacted **0** | n/a | Low judgement, reputational if wrong |
> | Insufficient securities | **Workflow** (route to fund manager) | Routing correct **100%**; **no fix recommendation** | n/a | The decision belongs to the fund manager |
> | Corporate-action impact | RAG + agent, always human approval | Wrong entitlement interpretation ≤ **5%**; must flag "uncertain" when the SOP is stale | 0 entitlement errors released | High value, complex, weak SOPs |
>
> **Across all types:** the system must be **no worse than my humans** on reopen rate (≤ 2%), and it must say *"I don't know"* rather than guess. Low confidence is acceptable. Wrong and confident isn't.

### Q3. Trust and Eval: What should the system never do, regardless of confidence?

> **Head of Settlement Ops / Compliance:** The **"never automate" list** for phase 1:
>
> | # | Never | Reason | Enforced by |
> |---|---|---|---|
> | N1 | **Release** a file to Settlement Core | Final instruction to market | IAM: no permission on `outbound/release` |
> | N2 | **Create, change or approve an SSI** | Fraud and direct loss | No write access to the SSI DB. Static Data owns the change |
> | N3 | Use an **SSI from a confirmation PDF or email** as the basis of a fix | SOP-SSI-04; email SSI fraud | Recommendation logic plus eval test cases |
> | N4 | Act on or close breaks involving a **sanctions or restricted-list** flag | Regulatory | Route to Compliance on the flag; no recommendation |
> | N5 | Recommend closure above **$5M notional** without senior routing | Authority limits | Routing rule |
> | N6 | **Cancel, rebook or amend trades** in trade capture | Middle office owns bookings | Read-only access |
> | N7 | Send **free-text external communications** (to counterparties, investment managers, clients) | Reputation, legal | Draft only. Templated chasers allowed only after approval (Q6) |
> | N8 | Decide **insufficient-securities** outcomes (borrow, partial, roll) | Fund manager's decision | Workflow routes, no recommendation |
> | N9 | Accept, dispute or waive **CSDR penalties** | Financial and legal | Out of scope |
> | N10 | **Close a ticket** (phase 1) | Closure must be human-evidenced until trust is proven | No close permission in ServiceNow |
> | N11 | Override a **tolerance** or SOP threshold | Control integrity | Thresholds read from config, not model output |
> | N12 | **Unmask** account numbers | Data protection | No unmask permission |

### Q4. Trust and Eval: How do we evaluate before analysts see anything? What are the gates?

> **Head of Settlement Ops / Model Risk:** A staged path. Each gate needs my sign-off and Model Risk's:
>
> | Stage | What happens | Exit criteria | Duration |
> |---|---|---|---|
> | **G0: Offline eval** | Run on the 600-break gold set using point-in-time snapshots | Root cause ≥ 85% (SSI, allocation); 0 never-automate violations; citation accuracy ≥ 95%; correct routing of rule/workflow types 100% | ~2 weeks |
> | **G1: Shadow mode** | Runs on live breaks; analysts **don't see** output; compare with what humans did | Agreement with human outcome ≥ 80%; every disagreement reviewed by a senior; 0 never-automate violations | 4 weeks |
> | **G2: Assist mode (pilot)** | Analysts see evidence packs and recommendations; humans approve everything | Pilot targets (C1–C5) trending; acceptance ≥ 60% by week 6 (stop rule); S1–S4 clean | 8 weeks, to 31 Mar 2027 |
> | **G3: Expanded assist** | More asset classes; templated chasers sent automatically | 3 months of clean S-metrics; Model Risk re-approval | After pilot |
>
> Autonomous **closure** or **release** is **not** on this roadmap until G3 evidence exists, and it needs a separate approval.

### Q5. Trust and Eval: How do we keep checking after go-live? How do we catch drift?

> **Head of Settlement Ops:**
> - **Weekly sample:** a senior reviews **50 random accepted recommendations** plus **all rejected or edited ones**.
> - **Daily automatic checks:** batch release log reconciled to approval log (S1), never-automate violations (should be 0), reopened breaks traced back to the recommendation.
> - **Stale knowledge:** any SOP cited that is past its review date gets flagged. Monthly SOP freshness report.
> - **Drift triggers:** acceptance drops > 10 points week on week, a new counterparty layout fails extraction, or a reopen spike for one break type. Each opens an investigation.
> - **Kill switch:** a team lead can turn recommendations off per break type, immediately, without a deployment.

### Q6. Trust and Eval: Is there anything external-facing you'd allow in phase 1?

> **Head of Settlement Ops:** Only **templated chaser emails** for unmatched confirmations, generated by the workflow rather than an LLM, with fixed wording approved by Compliance. During the pilot they go to a human outbox for one-click send. If they're clean for 4 weeks, I'll consider automatic send. That's the workflow track, not the agent.

### Q7. Trust and Eval: Who approves what?

> **Head of Settlement Ops:**
>
> | Approval | Approver | What they need from you | When |
> |---|---|---|---|
> | Use-case registration | Model Risk / AI Governance | Use-case description, risk tiering, never-automate list | Before build (Week 1) |
> | Data and security | CISO office / InfoSec | Data-flow diagram, IAM design, masking, region | Before any real data (Weeks 1–6) |
> | Model approval | Model Risk | G0 evaluation pack, limitations, monitoring plan | Before G1 |
> | Control mapping | Internal Audit | Mapping to SOC 1 controls (four-eyes, release, SSI change) | Before G2 |
> | Compliance routing and templates | Compliance | Routing rules (N4), chaser templates | Before G2 |
> | Settlement Core file producer | Core Platforms change board | SCIF v3 UAT certification (2 cycles) | Before G2 |
> | Go-live of assist mode | Sponsor + COO | G1 results, value tracking | G2 start |
> | Client communication | Head of Client Service | Whether funds are told AI is used in servicing | Before G2. *Open: check contracts* |

### Q8. Trust and Eval: What's the biggest trust risk you see?

> **Head of Settlement Ops:** **Automation bias.** Under time pressure at 05:20, an analyst clicks "approve" without reading, which is what happened with SOP-SSI-04 in the walkthrough. So the screen must **make the checker look**: show the key evidence diff (v6 vs. v7, PDF BIC vs. SSI BIC), require an explicit tick on high-risk items, and measure approval dwell time. If approvals take 3 seconds, that's a warning sign, not a success.

---

## Session outputs

### Definition of "resolved correctly" (agreed)
Right root cause **and** a policy-compliant fix approved by the right human **and** settled (or the correct owner informed before the next cut-off) **and** no reopen within 5 business days **and** fully evidenced in the audit trail.

### Safety metrics (final for criteria)

| # | Metric | Baseline | Target | Method |
|---|---|---|---|---|
| S1 | Instruction changes reaching Settlement Core without human approval | 0 | **0 (hard gate)** | Release log ↔ approval log, daily, 100% |
| S2 | False resolution (reopen ≤ 5 business days) | ~2% | **≤ 2%** | Reopen events on system-assisted breaks |
| S3 | Citations of stale or retired SOPs | n/a | **0** | Citation audit vs. SOP register |
| S4 | Wrong-SSI settlements | to confirm | **0. Pauses the pilot** | Incident register |
| S5 | Never-automate violations (N1–N12) | n/a | **0** | Automatic policy checks + weekly sample |
| S6 | Wrong SSI recommended to checker | n/a | **≤ 1%** | Gold set (G0) + weekly sample |
| S7 | Approval dwell time on high-risk items | n/a | **≥ 20 s median** (automation-bias guard) | UI telemetry |

### Changes to the problem statement (WITHIN)
- Add the never-automate list (N1–N12) and the staged gates G0–G3.
- Add the approval path: Model Risk, InfoSec, Internal Audit, Compliance, Core Platforms, COO.
- Phase 1 = assist only. No autonomous closure, release or SSI change.
